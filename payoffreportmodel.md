<?php

/**
 * BizPayPayOffReport class
 *
 * CakePHP(tm) : Rapid Development Framework (http://cakephp.org)
 * Copyright (c) Cake Software Foundation, Inc. (http://cakefoundation.org)
 *
 * Licensed under The MIT License
 * For full copyright and license information, please see the LICENSE.txt
 * Redistributions of files must retain the above copyright notice.
 *
 * @copyright     Copyright (c) Cake Software Foundation, Inc. (http://cakefoundation.org)
 * @link          http://cakephp.org CakePHP(tm) Project
 * @since         0.10.5
 * @license       http://www.opensource.org/licenses/mit-license.php MIT License
 */
namespace App\Model;

use Cake\Datasource\ConnectionManager;
use Cake\I18n\I18n;
use Cake\Core\Configure;
use Cake\Utility\Xml;
use Cake\Log\Log;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentTableConst;
use App\Utils\BizAgentDateUtil;
use App\Utils\BizAgentXmlUtil;
use App\Utils\Communication;
use App\Utils\BizAgentTrainingMode;


/**
 * 精算情報出力（MODEL）
 *
 * 1.PPLに確定指示を通知し結果を反映する。
 * 入金日よりある一定の日が過ぎた入金済データを対象として取得する。
 *
 * 2.端末に前回精算処理日時以降の入金済データを取得し返却する。
 */
class BizPayPayOffReport extends BizAgentModel {

	/**
	 * バリデーションチェック処理
	 *
	 * @param array $requestData
	 *        	リクエストデータ
	 * @return true:正常 false:異常
	 */
	public function initCheck($requestData) {

		// バリデーションチェック
		BizAgentLogUtil::logDebug ( 'Params From TERMINAL: ' . BizAgentStringUtil::AssociateArrayToString ( $requestData ), $this->terminal_id );
		// バリデーションチェック(端末IDチェック)
		$validation = new BizPayValidation ( $requestData );
		$errors = $validation->chkRequire ( $requestData );

		if (! empty ( $errors )) {
			// 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
			BizAgentLogUtil::logDebug ( 'Validation NG', $this->terminal_id );
			BizAgentLogUtil::logWarning ( 'BizPayPayOffReport.makeReport Validation error' . print_r ( $errors, true ), $this->terminal_id );
			// foreach ( $errors as $msg ) {
			// $messages [] = implode ( '', $msg );
			// }
			// $ret_val = implode ( '<br>', $messages );

			return false;
		}

		return true;
	}

	/**
	 * 確定通知処理
	 *
	 * 入金済データをPPLに通知し確定に変更する
	 * MP80へのレポート作成があるため、コントローラーには制御のみ返す。
	 *
	 * @param array $requestData
	 *        	リクエストデータ
	 * @return none
	 */
	public function fixNotifyToPPL($requestData) {
		$error_start_transaction_id = '';
		$paidedInfo = array ();

		// MP-80端末から送信された端末IDを取得する
		$terminal_id = $this->terminal_id;

		// DBとの接続
		$conn = BizPayDBCommon::getConnection ( $terminal_id );
		if ($conn === false) {
			// 接続エラー
			return false;
		}

		// 対象の過去日を求める
		// 指定日前の日付をYYYYMMDD形式で取得
		$before = BizAgentDateUtil::getBeforeDate ( BizAgentConst::DEF_PAY_OFF_REPOST_INTERVAL_DAY );

		// 収納取引テーブルから、入金未確定分の取引情報を検索する。
		// また、入金日が一定の日より前という条件を追加する。（日数は定数）
		// 収納取引テーブルからPPLへの問合せ用データを取得する。
		try {
			$paymentTransaction = new PaymentTransactionInfo ( $requestData );

			$paidedInfo = $paymentTransaction->getFixNotifyDataByStatusReceipt ( $conn, $before );
		} catch ( \PDOException $pdoEx ) {
			// 取得エラー処理
			BizAgentLogUtil::logError ( "収納取引情報検索でエラー(getPaymentTransactionByTerminalIdPaymentStatus) " . $pdoEx->getMessage (), $this->terminal_id );
			return false;
		}

		// トレーニングモード
		$trainingMode = false;

		// MP80に返すデータを準備する。
		$printData = array ();

		// PPLと接続し、XMLデータを取得（１件ずつ）
		foreach ( $paidedInfo as $pplParams ) {
			BizAgentLogUtil::logDebug ( 'paid Info: ' . BizAgentStringUtil::AssociateArrayToString ( $pplParams ), $this->terminal_id );

			// トレーニングモードの収納取引データの場合は処理を行わない。
			$trainingMode = BizAgentTrainingMode::isTrainingMode($pplParams[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO], $pplParams[BizAgentTableConst::DEF_PAY_TRAN_CONFIRMATION_NO]);
			if ($trainingMode) {
				BizAgentLogUtil::logInfo ( 'トレーニングデータのため対象外      : ' . BizAgentStringUtil::AssociateArrayToString ( $pplParams ), $this->terminal_id );
				continue;
			}

			$return_flg = false;
			$pplRequest = array (
					BizAgentConst::DEF_IF_PPL_TORIHIKI_ID => $pplParams [BizAgentTableConst::DEF_PAY_TRAN_TRANSACTION_ID],
					BizAgentConst::DEF_IF_PPL_CHAIN_CODE => $pplParams [BizAgentTableConst::DEF_PAY_TRAN_COMPANY_CODE],
					BizAgentConst::DEF_IF_PPL_TENPO_CODE => $pplParams [BizAgentTableConst::DEF_PAY_TRAN_STORE_CODE],
					BizAgentConst::DEF_IF_PPL_TERMINAL_CODE => $this->terminal_id,
					BizAgentConst::DEF_IF_PPL_SYORI_KBN => $pplParams [BizAgentTableConst::DEF_PAY_TRAN_SERVICE_TYPE],
					BizAgentConst::DEF_IF_PPL_KSTN_TIME => $requestData [BizAgentConst::DEF_IF_CL_SEND_TIME],
					BizAgentConst::DEF_IF_PPL_ORDER_SERIAL => $pplParams [BizAgentTableConst::DEF_PAY_TRAN_ORDER_SERIAL],
					BizAgentConst::DEF_IF_PPL_AGENT_CODE => $pplParams [BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE],
					BizAgentConst::DEF_IF_PPL_CASH_STATUS => BizAgentConst::DEF_IF_PPL_REQUEST_STATUS_FIX,
					BizAgentConst::DEF_IF_PPL_UNIT_CHARGE => $pplParams [BizAgentTableConst::DEF_PAY_TRAN_UNIT_CHARGE]
			);
			BizAgentLogUtil::logDebug ( 'Send Params to PPL:' . BizAgentStringUtil::AssociateArrayToString ( $pplRequest ), $this->terminal_id );

			// PPLサーバに要求（入金確定指示）を送信し応答を受け取る。
			$url = Configure::read ( BizAgentConst::DEF_URL_PPL_CASH_REGIST );
			$communication = new Communication ( $requestData );
			$retComm = $communication->executeCommunication ( $url, $pplRequest );
			if (! $retComm) {
				return false;
			}

			// 応答を配列で受け取る
			$responseArray = $communication->getXmlArray ();
			// 元のXML形式データを受け取る
			$responseXml = $communication->getXmlOrg ();

			// 応答の配列から処理で必要な値を取得する。
			BizAgentLogUtil::logDebug ( 'Response From PPL: ' . $responseXml, $this->terminal_id );
			// 結果コード
			$infoCode_ppl = $this->checkAndGetValue ( $responseArray [BizAgentConst::DEF_IF_PPL_RESPONSE] [BizAgentConst::DEF_IF_PPL_RET_CODE] );

			// PPLの応答コードが正常、キャンセル済、確定済の場合は、
			// 該当情報の収納状態を「確定」（正常時/確定済）、「入金キャンセル」（キャンセル済み）にする。
			if ($infoCode_ppl === BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL || $infoCode_ppl === BizAgentConst::DEF_INFOCODE_CANCEL_PAYMENT_ERROR || $infoCode_ppl === BizAgentConst::DEF_INFOCODE_FIX_PAYMENT_ERROR) {

				// トランザクション開始（1件づつ反映する）
				$ret_trans = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
				if (! $ret_trans) {
					return false;
				}

				try {
					$result = '';
					$upd_data = array (
							BizAgentConst::DEF_IF_CL_TORIHIKI_ID => $pplParams [BizAgentTableConst::DEF_PAY_TRAN_TRANSACTION_ID]
					);

					// 収納状態を確定（正常/確定済）にする。
					if ($infoCode_ppl === BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL || $infoCode_ppl === BizAgentConst::DEF_INFOCODE_FIX_PAYMENT_ERROR) {

						if ($infoCode_ppl === BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL) {
							BizAgentLogUtil::logInfo ( '確定に変更             : ' . BizAgentStringUtil::AssociateArrayToString ( $pplRequest ), $this->terminal_id );
						} else {
							BizAgentLogUtil::logInfo ( '確定に変更(PPLで確定済): ' . BizAgentStringUtil::AssociateArrayToString ( $pplRequest ), $this->terminal_id );
						}
						$result = $paymentTransaction->updatePaymentStatus ( $conn, $upd_data, BizAgentConst::DEF_PAYMENT_STATUS_FIX );
					} else {
						// 収納状態を入金キャンセル（キャンセル応答時）にする。
						BizAgentLogUtil::logInfo ( '入金キャンセルに変更   : ' . BizAgentStringUtil::AssociateArrayToString ( $pplRequest ), $this->terminal_id );
						$result = $paymentTransaction->updatePaymentStatus ( $conn, $upd_data, BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT_CANCEL );
					}
					if ($result->rowCount()  == 0) {
						BizAgentLogUtil::logInfo ( '更新に失敗しました。: ' . BizAgentStringUtil::AssociateArrayToString ( $pplRequest ), $this->terminal_id );
						BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
						return false;
					}
				} catch ( \PDOException $pdoEx ) {
					BizAgentLogUtil::logError ( "取引状態更新でエラー(updatePaymentStatus) " . $pdoEx->getMessage (), $this->terminal_id );
					BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
					return false;
				}

				// トランザクションを終了する
				$ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
				if (! $ret_trans) {
					$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
					BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
					return false;
				}
			}
		}
		return true;
	}

	/**
	 * レポート作成
	 *
	 * 未精算の収納取引を対象とする
	 *
	 * @param array $requestData
	 *        	リクエストデータ
	 *
	 */
	public function makeReport($requestData) {
		$paidedInfo = array ();

		// DBとの接続
		$conn = BizPayDBCommon::getConnection ( $this->terminal_id );
		if ($conn === false) {
			// 接続エラー
			$rsp = $this->editErrorResponse ();
			return $rsp;
		}

		$generalCodeInfo = new GeneralCodeInfo ( $requestData );

		$type106code01;
		$type106code02;
		try {
			$type106code01 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '106', '01' );
			if ($type106code01 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[106][01]', $this->terminal_id );
			}
			$type106code02 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '106', '02' );
			if ($type106code02 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[106][02]', $this->terminal_id );
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "注文照会時汎用コードマスター検索でエラー(getGeneralCodeByTypeAndCode) " . $pdoEx->getMessage (), $this->terminal_id );
			$rsp = $this->editErrorResponse ();
			return $rsp;
		}

		// 前回精算情報から最後に処理した取引IDを取得する。
		//try {
		//	$lastAdjustInfo = new LastAdjustmentInfo ( $requestData );
		//	$lastTransactionId = $lastAdjustInfo->getLastAdjustByTerminalID ( $conn );
		//} catch ( \PDOException $pdoEx ) {
		//	// 取得エラー処理
		//	BizAgentLogUtil::logError ( "前回精算情報検索でエラー(getLastAdjustByTerminalID) " . $pdoEx->getMessage (), $this->terminal_id );
		//	$rsp = $this->editErrorResponse ();
		//	return $rsp;
		//}

		// 収納取引テーブルから、入金未確定分の取引情報を検索する。
		// --------前回精算情報から取得した最後に処理した取引ID以降を対象とする。
		// 未精算の収納取引を対象とする。
		// 収納取引テーブルからPPLへの問合せ用データを取得する。
		try {
			$paymentTransaction = new PaymentTransactionInfo ( $requestData );


			$paidedInfo = $paymentTransaction->getPayOffReportDataByStatusReceipt ( $conn );
		} catch ( \PDOException $pdoEx ) {
				// 取得エラー処理
			BizAgentLogUtil::logError ( "収納取引情報検索でエラー(getPaymentTransactionByTerminalIdPaymentStatus) " . $pdoEx->getMessage (), $this->terminal_id );
			$rsp = $this->editErrorResponse ();
			return $rsp;
		}



		//try {
		//	$paymentTransaction = new PaymentTransactionInfo ( $requestData );
        //
			// 指定されたトランザクションIDの収納取引の入金済日時を取得する。
			//$startDate = '';
			//$startTime = '';
			//if ($lastTransactionId === false) {
			//	// 初回処理の場合は日時は空文字
			//} else {
			//	$receiptData = $paymentTransaction->getPaymentTransactionByTorihikiId ( $conn, $lastTransactionId [BizAgentTableConst::DEF_PAY_TRAN_TRANSACTION_ID] );
			//	if ($receiptData === false) {
			//		BizAgentLogUtil::logError ( "収納取引情報検索でエラー(getPaymentTransactionByTorihikiId) 前回精算情報の取引ID不正", $this->terminal_id );
			//		$rsp = $this->editErrorResponse ();
			//		return $rsp;
			//	}
            //
			//	$startDate = $receiptData [BizAgentTableConst::DEF_PAY_TRAN_COMP_DATE];
			//	$startTime = $receiptData [BizAgentTableConst::DEF_PAY_TRAN_COMP_TIME];
			//}
			//
		//	$paidedInfo = $paymentTransaction->getPayOffReportDataByStatusReceipt ( $conn, $startDate, $startTime, $lastTransactionId [BizAgentTableConst::DEF_PAY_TRAN_TRANSACTION_ID] );
		//} catch ( \PDOException $pdoEx ) {
		//	// 取得エラー処理
		//	BizAgentLogUtil::logError ( "収納取引情報検索でエラー(getPaymentTransactionByTerminalIdPaymentStatus) " . $pdoEx->getMessage (), $this->terminal_id );
		//	$rsp = $this->editErrorResponse ();
		//	return $rsp;
		//}

		// MP80に返すデータを準備する。
		$printData = array ();

		$ret_trans = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
		if (! $ret_trans) {
			$rsp = $this->editErrorResponse ();
			return $rsp;
		}


		// PPLと接続し、XMLデータを取得（１件ずつ）
		foreach ( $paidedInfo as $pplParams ) {
			// BizAgentLogUtil::logDebug ( 'paid Info: ' . BizAgentStringUtil::AssociateArrayToString ( $pplParams ), $this->terminal_id );

			$setData = array (
					BizAgentConst::DEF_IF_CL_SERVICE_ID => $this->checkAndGetArray ( $pplParams, BizAgentTableConst::DEF_PAY_TRAN_SERVICE_TYPE ),
					BizAgentConst::DEF_IF_CL_UKETSUKE_DATE => date ( "YmdHis", strtotime ( $this->checkAndGetArray ( $pplParams, BizAgentTableConst::DEF_PAY_TRAN_CREATED ) ) ),
					BizAgentConst::DEF_IF_CL_ORDER_SERIAL => $this->checkAndGetArray ( $pplParams, BizAgentTableConst::DEF_PAY_TRAN_ORDER_SERIAL ),
					BizAgentConst::DEF_IF_CL_GYOSHA_CODE => $this->checkAndGetArray ( $pplParams, BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE ),
					BizAgentConst::DEF_IF_CL_GYOSHA_NAME => '',
					BizAgentConst::DEF_IF_CL_AMOUNT => $this->checkAndGetArray ( $pplParams, BizAgentTableConst::DEF_PAY_TRAN_AMOUNT_INCLUDE_TAX ),
					BizAgentConst::DEF_IF_CL_STAMP => BizAgentConst::DEF_IF_CL_NO_STAMP_FEE
			);

			if ($setData [BizAgentConst::DEF_IF_CL_GYOSHA_CODE] == BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK) {
				$setData [BizAgentConst::DEF_IF_CL_GYOSHA_NAME] = $this->checkAndGetArray ( $type106code01, BizAgentTableConst::DEF_GENERAL_CODE_NAME );
			} elseif ($setData [BizAgentConst::DEF_IF_CL_GYOSHA_CODE] == BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON) {
				$setData [BizAgentConst::DEF_IF_CL_GYOSHA_NAME] = $this->checkAndGetArray ( $type106code02, BizAgentTableConst::DEF_GENERAL_CODE_NAME );
			}

			$stamp_flg = $this->checkAndGetArray ( $pplParams, BizAgentTableConst::DEF_PAY_TRAN_STAMP_FLG );
			if ($stamp_flg == BizAgentConst::DEF_STAMP_FLAG_ON) {
				$setData [BizAgentConst::DEF_IF_CL_STAMP] = BizAgentConst::DEF_IF_CL_STAMP_FEE;
			}

			// XML出力用のデータを格納
			$printData [] = $setData;

			// 精算済に収納取引を更新する。
			try {
				$retUpdate = $paymentTransaction->updatePaymentForPayoffFlgOn( $conn, $pplParams [BizAgentTableConst::DEF_PAY_TRAN_TRANSACTION_ID]  );
			} catch ( \PDOException $pdoEx ) {
				// 取得エラー処理
				BizAgentLogUtil::logError ( "収納取引情報更新でエラー(updatePaymentForPayoffFlgOn) " . $pdoEx->getMessage (), $this->terminal_id );
				$rsp = $this->editErrorResponse ();
				return $rsp;
			}
		}

		// トランザクションを終了する
		$ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
		if (! $ret_trans) {
			$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		// MP-80端末への応答電文を、取得されたレコード数分、編集する。
		// 応答電文はXML形式とする。
		$xml = $this->editNormalResponse ( $printData );

		// 前回精算情報を更新する。
		//$count = count ( $paidedInfo );
		//if ($count > 0) {
		//	$regTransactionId = $paidedInfo [$count - 1] [BizAgentTableConst::DEF_PAY_TRAN_TRANSACTION_ID];
		//	try {
		//		if ($lastTransactionId === false) {
		//			$ret = $lastAdjustInfo->insertLastAdjustmentByTerminalID ( $conn, $regTransactionId );
		//			if ($ret->rowCount() == 0) {
		//				$rsp = $this->editErrorResponse ();
		//				BizAgentLogUtil::logError ( "前回精算情報の登録ができませんでした。（登録件数=0） ", $this->terminal_id );
		//				return $rsp;
		//			}
		//		} else {
		//			$ret = $lastAdjustInfo->updateLastAdjustmentByTerminalID ( $conn, $regTransactionId );
		//			if ($ret->rowCount() == 0) {
		//				$rsp = $this->editErrorResponse ();
		//				BizAgentLogUtil::logError ( "前回精算情報の更新ができませんでした。（更新件数=0） ", $this->terminal_id );
		//				return $rsp;
		//			}
		//		}
		//	} catch ( \PDOException $pdo ) {
		//		BizAgentLogUtil::logError ( "前回精算情報更新でエラー " . $pdo->getMessage (), $this->terminal_id );
		//		$rsp = $this->editErrorResponse ();
		//		return $rsp;
		//	}
		//}

		return $xml;
	}

	/**
	 * MP-80端末への応答電文を作成する
	 *
	 * @param array $printData
	 *        	MP-80へ送信するデータ
	 * @return string 実際にMP-80に渡すXML文字列
	 */
	private function editNormalResponse($printData) {

		$count = count($printData);
		$xmlStr = "<?xml version=\"1.0\" encoding=\"UTF-8\"?>";
		$xmlStr .= "<" . BizAgentConst::DEF_IF_CL_XML_RETURN . ">";
		if ($count < 1) {
			//$xmlStr .= "<res/>";
		}
		$xmlStr .= "</" . BizAgentConst::DEF_IF_CL_XML_RETURN . ">";

		$xml = Xml::build ( $xmlStr );

		foreach ( $printData as $xmlData ) {
			$ret = $xml->addChild ( BizAgentConst::DEF_IF_CL_XML_RES );
			foreach ( $xmlData as $key => $val ) {
				$ret->addChild ( $key, $val );
			}
		}

		$xmlText = $xml->asXML ();

		BizAgentLogUtil::logDebug ( "response normal: " . $xmlText, $this->terminal_id );
		return $xmlText;
	}

	/**
	 * エラー応答編集
	 *
	 * データ無で応答を返却する。
	 *
	 * @param string $message
	 *        	ログに出力するメッセージ
	 * @return null
	 */
	private function editErrorResponse() {

		// 対象データ 0 件で応答を返却
		$xmlStr = "<?xml version=\"1.0\" encoding=\"UTF-8\"?>";
		$xmlStr .= "<" . BizAgentConst::DEF_IF_CL_XML_RETURN . ">";
		//$xmlStr .= "<res/>";
		$xmlStr .= "</" . BizAgentConst::DEF_IF_CL_XML_RETURN . ">";

		$xml = Xml::build ( $xmlStr );

		$xmlText = $xml->asXML ();

		BizAgentLogUtil::logError ( "response(error or 0): " . $xmlText, $this->terminal_id );
		return $xmlText;
	}
}