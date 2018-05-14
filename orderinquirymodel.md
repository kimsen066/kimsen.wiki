<?php

/**
 * BizPayOrderInquiry class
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
use App\Model;
use Cake\Log\Log;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\Communication;
use App\Utils\BizAgentTableConst;
use App\Utils\CheckDigit;
use App\Utils\BizAgentDateUtil;
use App\Utils\BizAgentTrainingMode;
use App\Utils\BizAgentGetURL;

/**
 * 支払番号問い合わせ（MODEL）
 */
class BizPayOrderInquiry extends BizAgentModel {

	/**
	 * 支払番号入力画面表示
	 *
	 * @param Array $requestData
	 *        	GETパラメータ
	 * @return boolean
	 */
	public function orderInquiry($requestData) {
		$ret_val = '';
		$pin = '';
		$pinOrg = '';
		$inputNo1 = '';
		$inputNo2 = '';
		// 番号１、２の生データ
		$rawInput1 = '';
		$rawInput2 = '';
		// 入力情報から識別した収納代行業者コード
		$agentCodeByInput = '';
		$messages = array ();

		// トレーニングモード
		$trainingMode = false;

		BizAgentLogUtil::logInfo ( 'start BizPayOrderInquiry.orderInquiry', $this->terminal_id );
		BizAgentLogUtil::logDebug ( BizAgentStringUtil::AssociateArrayToString ( $requestData ), $this->terminal_id );

		// バリデーションチェック(端末IDチェック)
		$validation = new BizPayValidation ( $requestData );
		$errors = $validation->chkRequire ( $requestData );

		if (! empty ( $errors )) {
			// 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
			BizAgentLogUtil::logDebug ( 'Validation NG', $this->terminal_id );
			BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );

			// foreach ( $errors as $msg ) {
			// $messages [] = implode ( '', $msg );
			// }
			// $ret_val = implode ( '<br>', $messages );

			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $ret_val );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ), true );
			return $rsp;
		}

		if (! isset ( $requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] )) {
			BizAgentLogUtil::logError ( __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_SERVICE_ID' ), $this->terminal_id );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ), true );
			return $rsp;
		}

		if ($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] === BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
			// バリデーションチェック(入力されたプリペイドID)
			// バリデーションチェック前にゼロサプレスを行う。
			$pinWk = $requestData [BizAgentConst::DEF_IF_CL_PIN_NO];
			if (isset ( $pinWk )) {
				$requestData [BizAgentConst::DEF_IF_CL_PIN_NO] = BizAgentStringUtil::zeroSuppress ( $pinWk );
			}

			// サイズチェック
			$pinLen = strlen ( $requestData [BizAgentConst::DEF_IF_CL_PIN_NO] );
			if ($pinLen != BizAgentConst::DEF_LENGTH_PIN_AUTO && $pinLen != BizAgentConst::DEF_LENGTH_PIN_INPUT) {
				$pin = $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_PIN_NO] );
				$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_PIN_NO_MAXLEN') . "（１１）";
				$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $ret_val );
				return $rsp;
			}

			$errors = $validation->chkPIDOrderInquire ( $requestData );
			if (! empty ( $errors )) {
				// 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
				BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );
				foreach ( $errors as $msg ) {
					$messages [] = implode ( '', $msg );
				}
				$ret_val = implode ( '<br>', $messages );
				$pin = $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_PIN_NO] );
				$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $ret_val );
				return $rsp;
			}

			// 5桁の場合（画面入力）の場合は、7桁にしてeconに通知する。
			$pinOrg = $requestData [BizAgentConst::DEF_IF_CL_PIN_NO];
			$pin = $pinOrg;
			if ($pinLen == 5) {
				$pinTmp = CheckDigit::mod10 ( '2' . $pinOrg );
				$pin = '2' . $pinOrg . $pinTmp;
			}

			$agentCodeByInput = BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON;

			// トレーニングモードを確認
			$chkPin = $this->checkAndChangePIN($pin);
			$trainingMode = BizAgentTrainingMode::isTrainingMode($chkPin, '');
		}

		// /////////////////////////////////////////////////
		// 収納代行の場合の処理
		//
		// /////////////////////////////////////////////////
		elseif ($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] === BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT) {
			// バリデーションチェック(入力された番号1,2)

			$errors = $validation->chkPPLInputNo1 ( $requestData );
			if (! empty ( $errors )) {
				// 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
				BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );
				foreach ( $errors as $msg ) {
					$messages [] = implode ( '', $msg );
				}
				$ret_val = implode ( '<br>', $messages );

				$inputNo1 = $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_INPUT_NO1] );
				$inputNo2 = '';

				$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $ret_val);
				return $rsp;
			}

			$errors = $validation->chkPPLInputNo2 ( $requestData );
			if (! empty ( $errors )) {
				// 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
				BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );
				foreach ( $errors as $msg ) {
					$messages [] = implode ( '', $msg );
				}
				$ret_val = implode ( '<br>', $messages );

				$inputNo1 = $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_INPUT_NO1] );
				$inputNo2 = $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_INPUT_NO2] );

				$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $ret_val . $this->editInputNumber ( $inputNo1, $inputNo2 ) );
				return $rsp;
			}

			// 番号１、２の生データを取る。
			$rawInput1 = $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_INPUT_NO1] );
			$rawInput2 = $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_INPUT_NO2] );

			// 決済等で使用する支払番号、確認番号、収納代行会社を取得する。
			$inputInfo = $this->getPPLReceiptValues ( $requestData [BizAgentConst::DEF_IF_CL_INPUT_NO1], $requestData [BizAgentConst::DEF_IF_CL_INPUT_NO2] );

			$inputNo1 = $inputInfo [BizAgentConst::DEF_IF_PPL_SIHARAI];
			$inputNo2 = $inputInfo [BizAgentConst::DEF_IF_PPL_KAKUNIN];
			$agentCodeByInput = $inputInfo [BizAgentConst::DEF_IF_PPL_AGENT_CODE];

			// 受付番号、確認番号の桁数チェック
			$is_validlength = $this->checkInputLength ( $inputNo1, $inputNo2 );
			if (! $is_validlength) {
				// 入力の入れ直し
				$rsp = $this->editErrorResponse ( $pin, $rawInput1, $rawInput2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_INPUT_LENGTH_INVALID' ) . "（１４）" );
				return $rsp;
			}

			// トレーニングモードを確認
			$trainingMode = BizAgentTrainingMode::isTrainingMode($inputNo1, $inputNo2);
		}

		// 取得した送信日時を日付と時間に分割
		$input_date = substr ( $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_SEND_TIME] ), 0, 8 );
		$input_time = substr ( $this->checkAndGetValue ( $requestData [BizAgentConst::DEF_IF_CL_SEND_TIME] ), 8, 6 );

		// DBコネクションを取得
		$conn = BizPayDBCommon::getConnection ( $this->terminal_id );
		if ($conn == false) {
			// 接続エラー
			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' ) );
			// return $rsp;
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ), true );
			return $rsp;
		}

		// 端末IDにもとづいて店舗情報および会社情報を取得する。
		try {
			$terminal_info = new TerminalInfo ( $requestData );
			$storeAndCompany = $terminal_info->getCompanyAndStoreByTerminalID ( $conn );
			if (! $storeAndCompany) {
				BizAgentLogUtil::logError ( "端末IDに関連した店舗と会社情報を取得できませんでした(getCompanyAndStoreByTerminalID) " . $this->terminal_id, $this->terminal_id );

				// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_STORE_AND_COMPANY' ) );
				$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_AVAILABLE_TERMINAL' ) . "（１５）");
				return $rsp;
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "端末IDに関連した店舗と会社情報を取得時にエラー(getCompanyAndStoreByTerminalID) " . $pdoEx->getMessage (), $this->terminal_id );
			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_STORE_AND_COMPANY' ) );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );
			return $rsp;
		}

		// 取得した会社コードから手数料を取得する。
		$unitCharge = $this->getUnitCharge ( $conn, $storeAndCompany, $requestData );
		if (! $unitCharge) {
			BizAgentLogUtil::logError ( "手数料が取得できませんでした(getUnitCharge) " . $this->terminal_id, $this->terminal_id );

			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_UNIT_CHARGE' ) );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );
			return $rsp;
		}


		// 汎用コードマスタから文言取得
		$generalCodeInfo = new GeneralCodeInfo ( $requestData );

		// 収納代行業者の情報を取得
		$type106 = array ();

		// 本番開始日時
		$start_datetime = '';
		$current_datetime = '';

		try {
			$type106 = $generalCodeInfo->getGeneralCodeByType ( $conn, '106' );
			if ($type106 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[106]', $this->terminal_id );
				BizAgentLogUtil::logError ( "注文照会時汎用コードマスター（106）が取得できませんでした(getGeneralCodeByType) ", $this->terminal_id );
				$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );

				return $rsp;
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "注文照会時汎用コードマスター検索でエラー(getGeneralCodeByType) " . $pdoEx->getMessage (), $this->terminal_id );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );

			return $rsp;
		}
		// 要求の収納代行業者に応じた、収納代行業者の本番開始日時を取得する。
		foreach ($type106 as $key => $val) {
			if ($agentCodeByInput == $val[BizAgentTableConst::DEF_GENERAL_CODE_ITEM3]) {
				$start_datetime = $this->checkAndGetValue($val[BizAgentTableConst::DEF_GENERAL_CODE_ITEM5]);
				break;
			}
		}

		// 開始日時が未設定の場合は、既に本番稼働のため、チェックは行わない。
		// 開始日時が設定されている場合は、入力番号が本番の場合、チェックを行い、本番稼働可のチェックを行う。
		// 開始日時の形式は YYYY/MM/DD HH:mm:ss
		if ($trainingMode == BizAgentConst::DEF_TRAINING_MODE_NONE) {
			if (! empty($start_datetime)) {

				$current_datetime = BizAgentDateUtil::getCurrentDateTime();

				$pattern = array("/", ":", " ");
				$result = str_replace($pattern, '', $start_datetime);
				if ($current_datetime < $result) {
					//$msg = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（２０）" );
					// 番号入力画面のカーソル位置を番号1にするため、入力された番号2は空にしている。
					$rsp = $this->editErrorResponse ( $pin, $inputNo1, '',  __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_AVAILABLE_TERMINAL' ) . "（１０）");
					return $rsp;
				}
			}
		}


		$url = "";

		// 取引ID
		$torihikiId = $this->makeTorihikiID ( $requestData, $storeAndCompany );
		// チェーンコード
		$chainCode = $storeAndCompany [BizAgentTableConst::DEF_TERMINAL_COMPANY_ID];
		// 店舗コード
		$tenpoCode = $storeAndCompany [BizAgentTableConst::DEF_TERMINAL_STORE_ID];
		// 端末コード
		$terminalCode = $this->terminal_id;
		// 処理区分
		$kubun = '';
		// 形式フラグ
		$sendTypeFlg = $storeAndCompany [BizAgentTableConst::DEF_TERMINAL_TYPE_FLAG];
		//$typeFlg = BizAgentConst::DEF_IF_PPL_TYPE_FLAG_TATE;

		if ($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] === BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
			// PPLサーバへの注文情報照会電文を編集する。(プリペイド)
			$pplPidRequest = array (
					BizAgentConst::DEF_IF_PPL_TORIHIKI_ID => $torihikiId,
					BizAgentConst::DEF_IF_PPL_CHAIN_CODE => $chainCode,
					BizAgentConst::DEF_IF_PPL_TENPO_CODE => $tenpoCode,
					BizAgentConst::DEF_IF_PPL_TERMINAL_CODE => $this->terminal_id,
					BizAgentConst::DEF_IF_PPL_SYORI_KBN => BizAgentConst::DEF_IF_PPL_SERVICE_ID_PREPAID,
					BizAgentConst::DEF_IF_PPL_INPUT_NO => $pin,
					BizAgentConst::DEF_IF_PPL_KSTN_TIME => $requestData [BizAgentConst::DEF_IF_CL_SEND_TIME],
					BizAgentConst::DEF_IF_PPL_TYPE_FLAG => $sendTypeFlg,
					BizAgentConst::DEF_IF_PPL_AGENT_CODE => $agentCodeByInput
			);

			$kubun = BizAgentConst::DEF_IF_PPL_SERVICE_ID_PREPAID;
			//$url = Configure::read ( BizAgentConst::DEF_URL_PPL_PID_GET_ORDER_INFO );
		} // ///////////////////////////////////////////////////////
		  // 収納代行の場合の処理
		  // ///////////////////////////////////////////////////////
		elseif ($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] === BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT) {
			$pplPidRequest = array (
					BizAgentConst::DEF_IF_PPL_TORIHIKI_ID => $torihikiId,
					BizAgentConst::DEF_IF_PPL_CHAIN_CODE => $chainCode,
					BizAgentConst::DEF_IF_PPL_TENPO_CODE => $tenpoCode,
					BizAgentConst::DEF_IF_PPL_TERMINAL_CODE => $this->terminal_id,
					BizAgentConst::DEF_IF_PPL_SYORI_KBN => BizAgentConst::DEF_IF_PPL_SERVICE_ID_RECEIVING_AGENT,
					BizAgentConst::DEF_IF_PPL_INPUT_NO => $inputNo1 . '@' . $inputNo2,
					BizAgentConst::DEF_IF_PPL_KSTN_TIME => $requestData [BizAgentConst::DEF_IF_CL_SEND_TIME],
					BizAgentConst::DEF_IF_PPL_TYPE_FLAG => $sendTypeFlg,
					BizAgentConst::DEF_IF_PPL_AGENT_CODE => $agentCodeByInput
			);
			$kubun = BizAgentConst::DEF_IF_PPL_SERVICE_ID_RECEIVING_AGENT;
			//$url = Configure::read ( BizAgentConst::DEF_URL_PPL_GET_ORDER_INFO );
		}

		// URL取得
		$url = BizAgentGetURL::getOrderInquiryURL($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID], $trainingMode);

		// PIN番号を元に戻す。
		$pin = $pinOrg;

		// PPLサーバに要求を送信し応答を受け取る。
		$communication = new Communication ( $requestData );

		$retComm = $communication->executeCommunication ( $url, $pplPidRequest );
		if (! $retComm) {
			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_PPL_COMMUNICATION_ERROR' ) );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（２０）" );
			return $rsp;
		}

		// 応答を配列で受け取る
		$rootArray = $communication->getXmlArray ();
		// 元のXML形式データを受け取る
		$responseXml = $communication->getXmlOrg ();

		// 応答の配列から処理で必要な値を取得する。
		$responseArray = $rootArray [BizAgentConst::DEF_IF_PPL_RESPONSE];
		$econArray = $responseArray [BizAgentConst::DEF_IF_PPL_ECON_RESPONSE];

		// 結果コード
		// PPL
		$infoCode_ppl = $this->checkAndGetValue ( $responseArray [BizAgentConst::DEF_IF_PPL_RET_CODE] );
		$infoCode_inq = '';
		$info_inq = '';

		$resultMessage = '';
		$fatalError = false;

		if ($infoCode_ppl != BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL && $infoCode_ppl != BizAgentConst::DEF_INFOCODE_ECON_ERROR) {
			// PPLの結果コードが異常
			BizAgentLogUtil::logWarning ( 'Response Error:' . ' PPL Response:' . $infoCode_ppl, $this->terminal_id );
			list ( $resultMessage, $fatalError ) = $this->chgPPLInfocodeToMessage ( $infoCode_ppl );
			if ($fatalError) {
				$rsp = $this->editSystemErrorResponse ( $resultMessage );
			} else {
				$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $resultMessage );
			}
			return $rsp;
		} else {
			// ECON
			$infoCode_inq = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_ECON_INFOCODE] );
			$info_inq = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_ECON_INFO] );

			if (($infoCode_inq != BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL) && ($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] === BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT) && ($agentCodeByInput == BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON)) {

				// PPLの結果コードは正常
				// ECONからの結果コードが異常
				// 収納代行

				if (strlen ( $inputNo1 ) == BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_ECON && strlen ( $inputNo2 ) == BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_ECON) {
					// 受付番号と確認番号が6桁の場合は、値を入れ替えて再試行
					$pplPidRequest [BizAgentConst::DEF_IF_PPL_INPUT_NO] = $inputNo2 . '@' . $inputNo1;
					$retComm = $communication->executeCommunication ( $url, $pplPidRequest );
					if (! $retComm) {
						// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_PPL_COMMUNICATION_ERROR' ) );
						$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );
						return $rsp;
					}
					// 応答を配列で受け取る
					$rootArray = $communication->getXmlArray ();
					// 元のXML形式データを受け取る
					$responseXml = $communication->getXmlOrg ();

					// 応答の配列から処理で必要な値を取得する。
					$responseArray = $rootArray [BizAgentConst::DEF_IF_PPL_RESPONSE];
					$econArray = $responseArray [BizAgentConst::DEF_IF_PPL_ECON_RESPONSE];

					// 結果コード
					// PPL
					$infoCode_ppl = $this->checkAndGetValue ( $responseArray [BizAgentConst::DEF_IF_PPL_RET_CODE] );
					// ECON
					$infoCode_inq = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_ECON_INFOCODE] );
					$info_inq = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_ECON_INFO] );

					// 再試行失敗時にエラー処理を行う。
					if ($infoCode_ppl != BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL) {
						// TBD. 戻り値により処理を変更する必要あり
						BizAgentLogUtil::logWarning ( 'Response Error:' . ' PPL Response:' . $infoCode_ppl, $this->terminal_id );
						list ( $resultMessage, $fatalError ) = $this->chgPPLInfocodeToMessage ( $infoCode_ppl );

						if ($fatalError) {
							$rsp = $this->editSystemErrorResponse ( $resultMessage );
						} else {
							$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $resultMessage );
						}
						return $rsp;
					}

					// 受付番号と確認番号を入れ替える。（値を入れ替えて再試行したため）
					$workInput = $inputNo1;
					$inputNo1 = $inputNo2;
					$inputNo2 = $workInput;
				} else {
					BizAgentLogUtil::logWarning ( 'Response Error:' . ' PPL Response:' . $infoCode_ppl, $this->terminal_id );
					BizAgentLogUtil::logWarning ( 'Response Error:' . ' Other Response:' . $infoCode_inq . ' ' . $info_inq, $this->terminal_id );

					list ( $resultMessage, $fatalError ) = $this->chgEconInfocodeToMessage ( $infoCode_inq );

					if ($fatalError) {
						$rsp = $this->editSystemErrorResponse ( $resultMessage );
					} else {
						$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $resultMessage );
					}
					return $rsp;
				}
			} else {
				if ($infoCode_inq == BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL && $infoCode_inq == BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL) {
				} else {

					BizAgentLogUtil::logWarning ( 'Response Error:' . ' PPL Response:' . $infoCode_ppl, $this->terminal_id );
					BizAgentLogUtil::logWarning ( 'Response Error:' . ' Other Response:' . $infoCode_inq . ' ' . $info_inq, $this->terminal_id );

					list ( $resultMessage, $fatalError ) = $this->chgEconInfocodeToMessage ( $infoCode_inq );

					if ($fatalError) {
						$rsp = $this->editSystemErrorResponse ( $resultMessage );
					} else {
						$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, $resultMessage );
					}
					return $rsp;
				}
			}
		}

		// 注文管理ID
		$orderSerial = $this->checkAndGetValue ( $responseArray [BizAgentConst::DEF_IF_PPL_ORDER_SERIAL_INQ] );
		// お客様氏名
		$customerName = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_CUSTOM_NAME] );
		// サイト名称
		$siteName = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_SITE_NAME] );
		// 商品名
		$syohinName = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_SYOHIN_NAME] );
		// 商品代金（合計）
		$syohinKingaku = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_SYOHIN_KINGAKU] );
		// 申込日時
		$requestTime = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_REQUEST_TIME] );
		// 受領ボタン押下期限
		$limitTime = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_LIMIT_TIME] );
		// 収入印紙添付フラグ
		$inshiFlg = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_INSHI_FLG] );
		// 用紙枚数
		$yoshiNum = intval ( $this->checkAndGetNumeric ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_YOSHI_NUM] ) );
		// タイプフラグ（用紙の縦横）
		$typeFlg = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_TYPE_FLAG] );

		// レシート情報
		$receiptTitle = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_TITLE] );
		$receiptNaiyou1 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU1] );
		$receiptNaiyou2 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU2] );
		$receiptNaiyou3 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU3] );
		$receiptNaiyou4 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU4] );
		$receiptNaiyou5 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU5] );
		$receiptNaiyou6 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU6] );
		$receiptNaiyou7 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU7] );
		$receiptNaiyou8 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU8] );
		$receiptNaiyou9 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU9] );
		$receiptNaiyou10 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU10] );
		$receiptNaiyou11 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU11] );
		$receiptNaiyou12 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU12] );
		$receiptNaiyou13 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU13] );
		$receiptNaiyou14 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU14] );
		$receiptNaiyou15 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU15] );
		$receiptNaiyou16 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU16] );
		$receiptNaiyou17 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU17] );
		$receiptNaiyou18 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU18] );
		$receiptNaiyou19 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU19] );
		$receiptNaiyou20 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU20] );
		$receiptNaiyou21 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU21] );
		$receiptNaiyou22 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU22] );
		$receiptNaiyou23 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU23] );
		$receiptNaiyou24 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU24] );
		$receiptNaiyou25 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU25] );
		$receiptNaiyou26 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU26] );
		$receiptNaiyou27 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU27] );
		$receiptNaiyou28 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU28] );
		$receiptNaiyou29 = $this->checkAndGetValue ( $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_RECEIPT_NAIYOU29] );

		$yoshiInfo = '';

		if ($yoshiNum > 0) {
			// 枚数が指定されている場合は、用紙情報を取得する。
			$startPos = strpos ( $responseXml, '<' . BizAgentConst::DEF_IF_PPL_YOSHI1_TITLE . '>' );
			if ($startPos === false) {
				$startPos = strpos ( $responseXml, '<' . BizAgentConst::DEF_IF_PPL_YOSHI1_TITLE . '/>' );
				if ($startPos === false) {
					// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2,
					// __d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_ERROR_RSP_ORDER_INQUIRY' ) );
					BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_YOSHI' ) . "開始タグ無", $this->terminal_id );

					$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );
					return $rsp;
				}
			}

			$work = BizAgentConst::DEF_INTERNAL_PPL_YOSHI . strval ( $yoshiNum ) . BizAgentConst::DEF_INTERNAL_PPL_BARCODE;
			$searchString = '</' . $work . '>';
			$endPos = strrpos ( $responseXml, $searchString, - 1 );
			if ($endPos === false) {

				$searchString = '<' . $work . '/>';
				$endPos = strrpos ( $responseXml, $searchString, - 1 );
				if ($endPos === false) {
					// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2,
					// __d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_ERROR_RSP_ORDER_INQUIRY' ) );
					BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_YOSHI' ) . "終了タグ無", $this->terminal_id );

					$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );
					return $rsp;
				}
			}

			// 用紙部分の開始から終了のXMLを取得
			$yoshiInfo = substr ( $responseXml, $startPos, $endPos + strlen ( $searchString ) - $startPos );
		}

		$ret_tran = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
		if (! $ret_tran) {
			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2,
			// __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_START_TRANSACTION' ) );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );
			return $rsp;
		}

		// 汎用コードマスタから文言取得
		//$generalCodeInfo = new GeneralCodeInfo ( $requestData );

		// 汎用コードマスタデータ格納領域
		$type500code1 = array ();
		$type501code10 = array ();
		$type501code20 = array ();
		$type501code30 = array ();
		$type502code10 = array ();
		$type502code20 = array ();
		$type502code21 = array ();
		$type502code40 = array ();
		$type102code1 = array ();
		$type102code0 = array ();
		$type106code01 = array ();
		$type106code02 = array ();

		try {
			$type500code1 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '500', '1' );
			if ($type500code1 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[500][1]', $this->terminal_id );
			}
			$type501code10 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '501', '10' );
			if ($type501code10 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[501][10]', $this->terminal_id );
			}
			$type501code20 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '501', '20' );
			if ($type501code20 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[501][20]', $this->terminal_id );
			}
			$type501code30 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '501', '30' );
			if ($type501code30 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[501][30]', $this->terminal_id );
			}
			$type502code10 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '10' );
			if ($type502code10 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][10]', $this->terminal_id );
			}
			$type502code20 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '20' );
			if ($type502code20 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][20]', $this->terminal_id );
			}
			$type502code21 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '21' );
			if ($type502code21 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][21]', $this->terminal_id );
			}
			$type502code40 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '40' );
			if ($type502code40 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][40]', $this->terminal_id );
			}
			$type102code0 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '102', '0' );
			if ($type102code0 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[102][0]', $this->terminal_id );
			}
			$type102code1 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '102', '1' );
			if ($type102code1 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[102][1]', $this->terminal_id );
			}
			$type106code01 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '106', '01' );
			if ($type106code01 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[106][01]', $this->terminal_id );
			}
			$type106code02 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '106', '02' );
			if ($type106code02 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[001][02]', $this->terminal_id );
			}
			$type107code01 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '107', '01' );
			if ($type107code01 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[107][01]', $this->terminal_id );
			}
			$type001 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '001', $inshiFlg );
			if ($type001 === false) {
				BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[106][$inshiFlg]', $this->terminal_id );
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "注文照会時汎用コードマスター検索でエラー(getGeneralCodeByTypeAndCode) " . $pdoEx->getMessage (), $this->terminal_id );
			// $rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_GENERALCODE' ) );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );

			return $rsp;
		}

		// DBアクセス用のクラス生成

		// 収納取引
		$paymentTransactionInfo = new PaymentTransactionInfo ( $requestData );

		// レシート
		$receiptInfo = new ReceiptInfo ( $requestData );

		// 用紙
		$formInfo = new FormInfo ( $requestData );

		// 収納取引テーブルに登録する。
		// パラメータを編集する。
		$paramsPayment = array (
				':transaction_id' => $torihikiId,
				':company_code' => $chainCode,
				':store_code' => $tenpoCode,
				':terminal_code' => $terminalCode,
				':order_inquiry_date' => $input_date,
				':order_inquiry_time' => $input_time,
				':service_type' => $kubun,
				':amount_include_tax' => $syohinKingaku,
				':stamp_flg' => $inshiFlg,
				':unit_charge' => $unitCharge,
				':payment_agency_code' => $agentCodeByInput,
				':order_serial' => $orderSerial,
				':payment_no' => $this->checkAndChangePIN($pin),
				':confirmation_no' => null,
				':payment_status' => BizAgentConst::DEF_PAYMENT_STATUS_INQUIRY
		);
		if ($kubun == BizAgentConst::DEF_IF_PPL_SERVICE_ID_RECEIVING_AGENT) {
			$paramsPayment [':payment_no'] = $inputNo1;
			$paramsPayment [':confirmation_no'] = $inputNo2;
		}
		try {
			$ret = $paymentTransactionInfo->insertPaymentTransaction ( $conn, $paramsPayment );
			if ($ret === false) {
				BizAgentLogUtil::logError ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_INSERT_ERROR_PAYMENT_TRANSACTION' ) );
				// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_INSERT_ERROR_PAYMENT_TRANSACTION' ) );
				$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（１７）");

				BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
				return $rsp;
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "収納取引登録でエラー(insertPaymentTransaction) " . $pdoEx->getMessage (), $this->terminal_id );
			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_INSERT_ERROR_PAYMENT_TRANSACTION' ) );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（１６）");

			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		// レシートテーブルに登録または更新を行う。既に存在する場合は更新する。
		// パラメータを編集する。
		$paramsReceipt = array (
				':transaction_id' => $torihikiId,
				':chain_name' => $storeAndCompany [BizAgentTableConst::DEF_TERMINAL_STORE_CAHIN_NAME],
				':store_name' => $storeAndCompany [BizAgentTableConst::DEF_TERMINAL_PRINT_STORE_NAME],
				':store_tel' => $storeAndCompany [BizAgentTableConst::DEF_TERMINAL_STORE_TEL],
				':service_type_name' => $this->checkAndGetArray ( $type102code1, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ),
				':vertical_flg' => $typeFlg,
				':tenant_customer' => $customerName,
				':tenant_name' => $siteName,
				':goods_name' => $syohinName,
				':total_amount' => BizAgentStringUtil::receiptFormat ( $this->checkAndGetArray ( $type501code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM5 ), BizAgentStringUtil::chgNumberFormat ( $syohinKingaku ), $this->checkAndGetArray ( $type500code1, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 ) . $this->checkAndGetArray ( $type501code30, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ) ),
				':receipt_amount' => BizAgentStringUtil::receiptFormat ( $this->checkAndGetArray ( $type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 ), BizAgentStringUtil::chgNumberFormat ( $syohinKingaku ), $this->checkAndGetArray ( $type500code1, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 ) ),
				':request_datetime' => BizAgentDateUtil::chgDateTime ( $requestTime ),
				':limit_datetime' => BizAgentDateUtil::chgDateTime ( $limitTime ),
				':ticket_barcode' => $this->editBarcode ( $storeAndCompany [BizAgentTableConst::DEF_TERMINAL_INSTORE_PRINT_FLAG]
						, $storeAndCompany [BizAgentTableConst::DEF_TERMINAL_INSTORE_CODE], $syohinKingaku ),
				':paper_count' => $econArray [BizAgentConst::DEF_IF_PPL_SELECT_INFO_OUTPUT] [BizAgentConst::DEF_IF_PPL_YOSHI_NUM],
				':payment_agency' => $this->checkAndGetArray ( $type106code02, BizAgentTableConst::DEF_GENERAL_CODE_NAME ),
				':title' => $receiptTitle,
				':script01' => $receiptNaiyou1,
				':script02' => $receiptNaiyou2,
				':script03' => $receiptNaiyou3,
				':script04' => $receiptNaiyou4,
				':script05' => $receiptNaiyou5,
				':script06' => $receiptNaiyou6,
				':script07' => $receiptNaiyou7,
				':script08' => $receiptNaiyou8,
				':script09' => $receiptNaiyou9,
				':script10' => $receiptNaiyou10,
				':script11' => $receiptNaiyou11,
				':script12' => $receiptNaiyou12,
				':script13' => $receiptNaiyou13,
				':script14' => $receiptNaiyou14,
				':script15' => $receiptNaiyou15,
				':script16' => $receiptNaiyou16,
				':script17' => $receiptNaiyou17,
				':script18' => $receiptNaiyou18,
				':script19' => $receiptNaiyou19,
				':script20' => $receiptNaiyou20,
				':script21' => $receiptNaiyou21,
				':script22' => $receiptNaiyou22,
				':script23' => $receiptNaiyou23,
				':script24' => $receiptNaiyou24,
				':script25' => $receiptNaiyou25,
				':script26' => $receiptNaiyou26,
				':script27' => $receiptNaiyou27,
				':script28' => $receiptNaiyou28,
				':script29' => $receiptNaiyou29
		);
		if ($kubun == BizAgentConst::DEF_IF_PPL_SERVICE_ID_RECEIVING_AGENT) {
			$paramsReceipt [':service_type_name'] = $this->checkAndGetArray ( $type102code0, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 );
			$paramsReceipt [':payment_agency'] = $this->checkAndGetArray ( $type106code02, BizAgentTableConst::DEF_GENERAL_CODE_NAME );

			if ($agentCodeByInput == BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK) {
				$paramsReceipt [':goods_name'] = $this->checkAndGetArray ( $type107code01, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 );
				$paramsReceipt [':payment_agency'] = $this->checkAndGetArray ( $type106code01, BizAgentTableConst::DEF_GENERAL_CODE_NAME );
				$paramsReceipt [':title'] = $this->checkAndGetArray ( $type502code10, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 );
				$paramsReceipt [':script01'] = '　';
				$paramsReceipt [':script02'] = $this->checkAndGetArray ( $type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ) . '　' . $inputNo1;
				$paramsReceipt [':script03'] = '　';
				$paramsReceipt [':script04'] = $this->checkAndGetArray ( $type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2 ) . '　' . $customerName . $this->checkAndGetArray ( $type500code1, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2 );
				$paramsReceipt [':script05'] = '　';
				$paramsReceipt [':script06'] = $this->checkAndGetArray ( $type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM3 );
				$paramsReceipt [':script07'] = BizAgentStringUtil::receiptFormat ( $this->checkAndGetArray ( $type107code01, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ), BizAgentStringUtil::chgNumberFormat ( $syohinKingaku ), $this->checkAndGetArray ( $type500code1, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 ) );
				$paramsReceipt [':script08'] = '　';
				$paramsReceipt [':script09'] = '　';
				$paramsReceipt [':script10'] = $this->checkAndGetArray ( $type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM10 );
				$paramsReceipt [':script11'] = BizAgentStringUtil::receiptFormat ( $this->checkAndGetArray ( $type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 ), BizAgentStringUtil::chgNumberFormat ( $syohinKingaku ), $this->checkAndGetArray ( $type500code1, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 ) );
				$paramsReceipt [':script12'] = '　';
				$paramsReceipt [':script13'] = '　';
				$paramsReceipt [':script14'] = $this->checkAndGetArray ( $type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM6 );
				$paramsReceipt [':script15'] = '　';
				$paramsReceipt [':script16'] = $this->checkAndGetArray ( $type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM7 );
				$paramsReceipt [':script18'] = $this->checkAndGetArray ( $type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM8 ) . $receiptNaiyou18;
				$paramsReceipt [':script20'] = '　';
				$paramsReceipt [':script21'] = $this->checkAndGetArray ( $type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM10 );
				$paramsReceipt [':script24'] = '　';
			}
		}

		try {
			$ret = $receiptInfo->reflectionReceipt ( $conn, $paramsReceipt, $torihikiId );
			if ($ret === false) {
				BizAgentLogUtil::logError ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_INSERT_ERROR_RECEIPT' ) );
				// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_INSERT_ERROR_RECEIPT' ) );
				$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（１９）");

				BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
				return $rsp;
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "レシート登録／更新でエラー(reflectionReceipt) " . $pdoEx->getMessage (), $this->terminal_id );
			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_INSERT_ERROR_RECEIPT' ) );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（１９）");

			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		// 用紙テーブルに登録する。既に存在する場合は更新する。
		// パラメータを編集する。
		// 用紙情報が存在する場合のみ行う。
		if ($yoshiNum > 0) {
			$paramsForm = array (
					':transaction_id' => $torihikiId,
					':data' => $yoshiInfo,
					':print_datetime' => null,
					':print_status' => BizAgentConst::DEF_PRINT_STATUS_OFF,
					':print_times' => 0
			);
			try {
				$ret = $formInfo->reflectionForm ( $conn, $paramsForm, $torihikiId );
				if ($ret === false) {
					BizAgentLogUtil::logError ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_INSERT_ERROR_FORM' ) );
					// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_INSERT_ERROR_FORM' ) );
					$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（１８）");

					BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
					return $rsp;
				}
			} catch ( \PDOException $pdoEx ) {
				BizAgentLogUtil::logError ( "用紙登録／更新でエラー(reflectionForm) " . $pdoEx->getMessage (), $this->terminal_id );
				// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_INSERT_ERROR_FORM' ) );
				$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（１８）");

				BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
				return $rsp;
			}
		}

		$ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
		if (! $ret_tran) {
			// $rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
			$rsp = $this->editSystemErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) );

			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		// 応答データを編集する。
		if ($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] == BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
			$rsp = $this->editNormalResponse ( $requestData, $pin, $inputNo1, $inputNo2, $siteName, $this->checkAndGetArray ( $type106code02, BizAgentTableConst::DEF_GENERAL_CODE_NAME ), $syohinKingaku, $syohinName, $this->checkAndGetArray ( $type001, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ), $orderSerial, $torihikiId );
		} elseif ($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] == BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT) {
			$agentDispName = array (
					BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK => $this->checkAndGetArray ( $type106code01, BizAgentTableConst::DEF_GENERAL_CODE_NAME ),
					BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON => $this->checkAndGetArray ( $type106code02, BizAgentTableConst::DEF_GENERAL_CODE_NAME )
			);
			$rsp = $this->editNormalResponse ( $requestData, $pin, $inputNo1, $inputNo2, $siteName, $this->checkAndGetArray ( $agentDispName, $agentCodeByInput ), $syohinKingaku, $syohinName, $this->checkAndGetArray ( $type001, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ), $orderSerial, $torihikiId );
		}

		BizAgentLogUtil::logInfo ( 'end   BizPayOrderInquiry.orderInquiry', $this->terminal_id );

		// 成功時の応答を返す。
		return $rsp;
	}

	/**
	 * 取引ID編集
	 *
	 * チェーンコード（会社コード）+店舗コード+端末コード+注文照会日時で組み立てる。
	 *
	 * @param
	 *        	array リクエスト
	 * @param
	 *        	array 店舗/会社情報
	 */
	private function makeTorihikiID($requestData, $terminal) {
		return $terminal [BizAgentTableConst::DEF_TERMINAL_COMPANY_ID] . $terminal [BizAgentTableConst::DEF_TERMINAL_STORE_ID] . $this->terminal_id . $requestData [BizAgentConst::DEF_IF_CL_SEND_TIME];
	}

	/**
	 * 正常応答編集
	 */
	private function editNormalResponse($request, $pinno, $inputNo1, $inputNo2, $siteName, $payAgent, $amount, $shohinMei, $stamp, $orderSerial, $torihikiId) {

		// 戻り値準備
		$rsp = array (
				BizAgentConst::DEF_IF_CL_RESPONSE => array (
						BizAgentConst::DEF_INTERNAL_RET_CODE => BizAgentConst::DEF_INTERNAL_RET_CODE_OK,
						BizAgentConst::DEF_IF_CL_FATAL_ERROR => 0,
						BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
						BizAgentConst::DEF_IF_CL_REPLY_TIME => $request [BizAgentConst::DEF_IF_CL_SEND_TIME],
						BizAgentConst::DEF_IF_CL_INPUT_NO1 => $inputNo1,
						BizAgentConst::DEF_IF_CL_INPUT_NO2 => $inputNo2,
						BizAgentConst::DEF_IF_CL_PIN_NO => $this->checkAndChangePIN($pinno),
						BizAgentConst::DEF_IF_CL_KIGYO_CODE => $siteName,
						BizAgentConst::DEF_IF_CL_RECEIPT_NO => $payAgent,
						BizAgentConst::DEF_IF_CL_AMOUNT => BizAgentStringUtil::chgNumberFormat ( $amount ),
						BizAgentConst::DEF_IF_CL_SHOHIN_MEI => $shohinMei,
						BizAgentConst::DEF_IF_CL_STAMP => $stamp,
						BizAgentConst::DEF_IF_CL_ORDER_SERIAL => $orderSerial,
						BizAgentConst::DEF_IF_CL_TORIHIKI_ID => $torihikiId,
						BizAgentConst::DEF_IF_CL_TOP_PAGE => Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE ),
						BizAgentConst::DEF_IF_CL_MESSAGE => ''
				)
		);

		BizAgentLogUtil::logInfo ( "応答: " . BizAgentStringUtil::AssociateArrayToString ( $rsp [BizAgentConst::DEF_IF_CL_RESPONSE] ), $this->terminal_id );

		return $rsp;
	}
	/**
	 * エラー応答編集
	 */
	private function editErrorResponse($pinno, $inputNo1, $inputNo2, $message) {

		// 戻り値準備
		$rsp = array (
				BizAgentConst::DEF_IF_CL_RESPONSE => array (
						BizAgentConst::DEF_INTERNAL_RET_CODE => BizAgentConst::DEF_INTERNAL_RET_CODE_NG,
						BizAgentConst::DEF_IF_CL_FATAL_ERROR => 0,
						BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
						BizAgentConst::DEF_IF_CL_INPUT_NO1 => $inputNo1,
						BizAgentConst::DEF_IF_CL_INPUT_NO2 => $inputNo2,
						BizAgentConst::DEF_IF_CL_PIN_NO => $this->checkAndChangePIN($pinno),
						BizAgentConst::DEF_IF_CL_TOP_PAGE => Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE ),
						BizAgentConst::DEF_IF_CL_MESSAGE => $message
				)
		);

		BizAgentLogUtil::logError ( "応答: " . BizAgentStringUtil::AssociateArrayToString ( $rsp [BizAgentConst::DEF_IF_CL_RESPONSE] ), $this->terminal_id );

		return $rsp;
	}

	/**
	 * チェックデジット計算（モジュラス10）
	 *
	 * デフォルトはウェイト3で算出
	 *
	 * @param string 印紙フラグ
	 * @param string インストアコード
	 * @param string 金額
	 * @return string チェックデジットを含む文字列
	 */
	private function editBarcode($flg, $instoreCode, $kingaku) {

		if (empty($flg) || $flg != '1') {
			return '';
		}

		$kingaku6 = sprintf ( "%06d", intval ( $kingaku ) );

		$cd = CheckDigit::mod10 ( $instoreCode . $kingaku6 );

		return $instoreCode . $kingaku6 . $cd;
	}

	/**
	 * プリペイドID変換
	 *
	 * 7桁の場合、前後を削除し5桁とする。
	 *
	 * @param string プリペイドID
	 * @return string 変換後のプリペイドID
	 */
	private function checkAndChangePIN($pinno) {

		if (empty($pinno)) {
			return '';
		}

		$wkPin = '';

		if (strlen($pinno) == BizAgentConst::DEF_LENGTH_PIN_AUTO) {
			$wkPin = substr($pinno, 1, BizAgentConst::DEF_LENGTH_PIN_INPUT);
		} else {
			$wkPin = $pinno;
		}

		return $wkPin;
	}

	/**
	 * ペーパーレス決済用支払情報取得
	 *
	 * 番号１と番号２の値から、収納代行者コードと
	 * 受付番号、確認番号（認証番号）を取得する。
	 *
	 * @param string $input_no1
	 *        	画面の番号1の値
	 * @param string $input_no2
	 *        	画面の番号2の値
	 * @return array （DEF_IF_PPL_SIHARAI=>受付番号,DEF_IF_PPL_KAKUNIN=>確認番号または認証番号, DEF_IF_PPL_AGENT_CODE=>収納代行コード)
	 */
	private function getPPLReceiptValues($input_no1, $input_no2) {

		// 最大文字数
		$max_length = 13;

		// バーコードの先頭文字
		$barcode_prefix_code = BizAgentConst::DEF_BARCODE_UKETSUKE_PREFIX_ECON;

		// 収納代行者コード
		$agent_code = '';

		// 取得した番号の配列
		$input_numbers = array (
				$input_no1,
				$input_no2
		);

		// 取得した番号の桁数の配列
		$input_numbers_length = array_map ( function ($v) {
			return strlen ( $v );
		}, $input_numbers );

		// 受付番号
		$payment_no = '';
		// 確認番号または認証番号
		$confirmation_no = '';

		// 応答用配列
		$return_array = array ();

		// バーコードかどうか
		$is_barcode = false;

		// DSKの桁数の組み合わせ
		$input_length_dsk = array (
				BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_DSK,
				BizAgentConst::DEF_BARCODE_KAKUNIN_LENGTH_DSK
		);

		// /////////////////////////////////
		// バーコード入力かどうかの確認
		// /////////////////////////////////

		if ($input_numbers_length [0] == $max_length && $input_numbers_length [1] == $max_length) {
			// 両方とも13文字の場合はバーコードとみなす。
			$is_barcode = true;
		}

		// /////////////////////////////////
		// 収納代行会社の取得
		// /////////////////////////////////

		if ($is_barcode) {
			// ///////////////////////////
			// バーコードの場合の処理
			//
			// ///////////////////////////
			// バーコードの場合は、先頭文字が２であればecon、そうでなければDSK
			$agent_code = BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK;

			foreach ( $input_numbers as $value ) {
				if (substr ( $value, 0, 1 ) == $barcode_prefix_code) {
					$agent_code = BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON;
					break;
				}
			}
			// バーコードから必要な情報を取得する。
			$return_array = $this->getValuesByBarcode ( $input_numbers, $agent_code );
		} else {
			// ///////////////////////////
			// テンキー入力の場合の処理
			//
			// ///////////////////////////

			// 入力文字列を文字列の長さ順でソートする。
			$input_numbers = $this->sortByLength ( $input_numbers );

			// 8桁、9桁の組み合わせであれば、DSK、そうでなければecon
			if (strlen ( $input_numbers [0] ) == $input_length_dsk [0] && strlen ( $input_numbers [1] ) == $input_length_dsk [1]) {
				$agent_code = BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK;
				// DSKの場合、8桁が受付番号、9桁が確認番号
				$payment_no = $input_numbers [0];
				$confirmation_no = $input_numbers [1];
			} else {
				$agent_code = BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON;
				// econの場合、6桁が受付番号、そうでないものが確認番号
				if (strlen ( $input_numbers [0] ) == 6) {
					$payment_no = $input_numbers [0];
					$confirmation_no = $input_numbers [1];
				} elseif (strlen ( $input_numbers [1] ) == 6) {
					$payment_no = $input_numbers [1];
					$confirmation_no = $input_numbers [0];
				}
			}

			$return_array = array (
					BizAgentConst::DEF_IF_PPL_SIHARAI => $payment_no,
					BizAgentConst::DEF_IF_PPL_KAKUNIN => $confirmation_no,
					BizAgentConst::DEF_IF_PPL_AGENT_CODE => $agent_code
			);
		}
		BizAgentLogUtil::logDebug ( 'input info: ' . BizAgentStringUtil::AssociateArrayToString ( $return_array ), $this->terminal_id );
		return $return_array;
	}

	/**
	 * テキスト配列を文字数順に昇順でソートする。
	 *
	 * @param array $array
	 *        	ソートする配列
	 * @return array ソート済み配列
	 */
	private function sortByLength($array) {
		// 入力文字列を文字列の長さ順でソートする。
		usort ( $array, function ($a, $b) {
			$length_a = strlen ( $a );
			$length_b = strlen ( $b );
			if ($length_a == $length_b) {
				return 0;
			}

			if ($length_a > $length_b) {
				return 1;
			} else {
				return - 1;
			}
		} );

		return $array;
	}

	/**
	 * バーコードから情報を取得する。
	 *
	 * @param unknown $input_numbers
	 *        	入力されたバーコード情報
	 * @param string $agent_code
	 *        	収納代行業者コード（DSKかeconか）
	 */
	private function getValuesByBarcode($input_numbers, $agent_code) {
		// 受付番号
		$payment_no = '';
		// 受付番号バーコード
		$payment_barcode = '';

		// 確認番号
		$confirmation_no = '';
		// 確認番号バーコード
		$confirmation_barcode = '';

		// /////////////////////////////////////////
		// econの場合の処理
		// ////////////////////////////////////////
		if ($agent_code == BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON) {
			foreach ( $input_numbers as $barcode ) {
				// 2で始まるものは受付番号情報、そうでないものは確認番号情報とする。
				if (substr ( $barcode, 0, 1 ) == BizAgentConst::DEF_BARCODE_UKETSUKE_PREFIX_ECON) {
					$payment_barcode = $barcode;
				} else {
					$confirmation_barcode = $barcode;
				}
			}

			// 受付番号抽出
			// 受付番号バーコードから認証番号桁数抽出
			$confirmation_length = intval ( substr ( $payment_barcode, 10, 2 ) );
			// 先頭の「2」と続く0を削除し、CDと桁数２ケタを削除
			$payment_no = BizAgentStringUtil::zeroSuppress ( substr ( $payment_barcode, 1, - 3 ) );

			// 確認番号抽出
			// 後ろCDを削除し、桁数分を残して先頭削除
			$confirmation_no = substr ( $confirmation_barcode, 13 - $confirmation_length - 1, - 1 );
		} // /////////////////////////////////////////
		  // DSKの場合の処理
		  // ////////////////////////////////////////
		elseif ($agent_code == BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK) {
			foreach ( $input_numbers as $barcode ) {
				// バーコードからの文字列をゼロサプレスする。
				$barcode_val = BizAgentStringUtil::zeroSuppress ( $barcode );
				// ゼロサプレスして9桁のものが受付番号、10桁のものが確認番号
				//   どちらとも、最後の1桁（チェックデジット）を削除する
				if (strlen ( $barcode_val ) == BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_READER_DSK) {
					$payment_no = substr($barcode_val, 0, -1);
				} elseif (strlen ( $barcode_val ) == BizAgentConst::DEF_BARCODE_KAKUNIN_LENGTH_READER_DSK) {
					$confirmation_no = substr($barcode_val, 0, -1);
				}
				//if (strlen ( $barcode_val ) == BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_DSK) {
				//	$payment_no = $barcode_val;
				//} elseif (strlen ( $barcode_val ) == BizAgentConst::DEF_BARCODE_KAKUNIN_LENGTH_DSK) {
				//	$confirmation_no = $barcode_val;
				//}
			}
		}

		return array (
				BizAgentConst::DEF_IF_PPL_SIHARAI => $payment_no,
				BizAgentConst::DEF_IF_PPL_KAKUNIN => $confirmation_no,
				BizAgentConst::DEF_IF_PPL_AGENT_CODE => $agent_code
		);
	}

	/**
	 * 収納代行での受付番号、確認番号の桁数をチェックする
	 *
	 * @param string $inputNo1
	 *        	受付番号
	 * @param string $inputNo2
	 *        	確認番号
	 * @return bool 正しければtrue、間違っていればfalseを返す。
	 */
	private function checkInputLength($inputNo1, $inputNo2) {
		$input_length1 = strlen ( $inputNo1 );
		$input_length2 = strlen ( $inputNo2 );

		if ($input_length1 == BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_DSK && $input_length2 == BizAgentConst::DEF_BARCODE_KAKUNIN_LENGTH_DSK || $input_length1 == BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_ECON) {
			return true;
		} else {
			return false;
		}
	}

	/**
	 * 画面から入力された番号1/番号2 を編集して文字列で返却
	 *
	 * @param
	 *        	string 入力した番号1
	 * @param
	 *        	string 入力した番号2
	 * @return string 編集後文字列
	 */
	private function editInputNumber($inputNo1, $inputNo2) {
		return "(入力  番号1: " . $inputNo1 . ", 番号2: " . $inputNo2 . ")";
	}

	/**
	 * 手数料単価を取得
	 *
	 * @param object $conn
	 *        	データベースへの接続
	 * @param array $params
	 *        	店舗情報および会社情報
	 * @param array $requestData
	 *        	リクエストパラメータ
	 * @return 成功時は手数料単価、失敗時はfalseを返す。
	 */
	private function getUnitCharge($conn, $params, $requestData) {
		$unitCharge = array ();

		// DBに手数料単価を問合せ
		try {
			$unitChargeSchedule = new UnitChargeSchedules ( $requestData );
			$unitCharge = $unitChargeSchedule->getUnitChargeByCompanyId ( $conn, $params ['company_id'] );
			if (! $unitCharge) {
				BizAgentLogUtil::logError ( "手数料単価を取得できませんでした。", $this->terminal_id );
				return false;
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "手数料単価を取得時にエラー(getUnitChargeByCompanyId) " . $pdoEx->getMessage (), $this->terminal_id );
			return false;
		}
		// 手数料単価を返す
		$ret_val = $this->checkAndGetValue ( $unitCharge [BizAgentTableConst::DEF_UNIT_CHARGE_SCHEDULES_UNIT_CHARGE] );
		return $ret_val;
	}

	/**
	 * PPL応答コード変換
	 *
	 * PPLからの注文照会要求の応答コードを解析し画面表示文言に変換する。
	 *
	 * @param
	 *        	string PPLからの応答コード
	 * @return array 文言とシステム障害有無
	 */
	private function chgPPLInfocodeToMessage($infocode) {
		$message = '';
		$fatalError = false;

		switch ($infocode) {

			// infocode : 該当注文データ無し
			case BizAgentConst::DEF_INFOCODE_NOT_EXISTS_ERROR : // "1003";
				{
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_EXIST_ORDER_FROM_PPL' ) . "（２５）";
					break;
				}

			// infocode : 注文の支払期日の超過
			case BizAgentConst::DEF_INFOCODE_OVER_LIMITDATE_ERROR : // "1004";
				{
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_AVAILABLE_ORDER_FROM_PPL' ) . "（２６）";
					break;
				}
			// infocode : 注文が入金済みである
			case BizAgentConst::DEF_INFOCODE_ORDER_PAYMENTED_ERROR : // "1005";
				{
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_ALREADY_PAYMENT_ORDER_FROM_PPL' ) . "（２７）";
					break;
				}
			// infocode : 注文がロックされている
			case BizAgentConst::DEF_INFOCODE_ORDER_LOCKED_ERROR : // "1006";
			                                                      // infocode : ローソンGW 注文ロック中
			case BizAgentConst::DEF_INFOCODE_LOWSONGW_ORDER_LOCKED_ERROR : // "3001";
				{
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_ALREADY_PAYMENT_ORDER_OTHER_FROM_PPL' ) . "（２８）";
					break;
				}

			// infocode : 注文が入金キャンセルされている
			case BizAgentConst::DEF_INFOCODE_CANCEL_PAYMENT_ERROR : // "1008";
				{
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_ALREADY_CANCEL_ORDER_OTHER_FROM_PPL' );
					break;
				}

				// infocode : DBエラー
			case BizAgentConst::DEF_INFOCODE_DB_ERROR: // "1000";
				{
					$fatalError = true;
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（２２）";
					break;
				}
				// infocode : アクセスエラー
			case BizAgentConst::DEF_INFOCODE_ACCESS_ERROR: // "1001";
				{
					$fatalError = true;
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（２３）";
					break;
				}
				// infocode : パラメータエラー
			case BizAgentConst::DEF_INFOCODE_PARAM_ERROR: // "1002";
				{
					$fatalError = true;
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（２４）";
					break;
				}
				// infocode : PPL-econ間回線障害
			case BizAgentConst::DEF_INFOCODE_ECON_NETWORK_ERROR: // "2000";
				{
					$fatalError = true;
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（３０）";
					break;
				}
			case '':
					{
						$fatalError = true;
						$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（２１）";
						break;
					}
			default :
				{
					$fatalError = true;
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' );
				}
		}

		return array (
				$message,
				$fatalError
		);
	}

	/**
	 * econ応答コード変換
	 *
	 * econからの注文照会要求の応答コードを解析し画面表示文言に変換する。
	 *
	 * @param
	 *        	string econからの応答コード
	 * @return array 文言とシステム障害有無
	 */
	private function chgEconInfocodeToMessage($infocode) {
		$message = '';
		$fatalError = false;

		switch ($infocode) {

			// infocode : E001 入力パラメータが正しくありません。
			// infocode : E002 システムに接続できません。
			// infocode : E003 エラーが発生しました。
			case 'E001' :
			case 'E002' :
			case 'E003' :
				{
					$fatalError = true;
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（３１）";
					break;
				}
			// infocode : 既に収納されています。現在お取扱できません。
			case 'E011' : // "E011";
				{
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_ALREADY_CANCEL_ORDER_OTHER_FROM_PPL' ) . "（３２）";
					break;
				}

			// infocode : 支払期限を超過しています。現在お取扱できません。
			case 'E012' : // "E012";
				{
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_ALREADY_CANCEL_ORDER_OTHER_FROM_PPL' ) . "（３３）";
					break;
				}
				// infocode : 取引IDを重複して使用することはできません。
			case 'E013' :
					{
						$fatalError = true;
						$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（３４）";
						break;
					}
			// infocode : 収納代行の照会処理中エラーが発生しました。
			// infocode : コンテンツの照会処理中エラーが発生しました。
			case 'E014' :
			case 'E015' :
						{
							$fatalError = true;
							$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（３５）";
							break;
						}
			// infocode : 商品の在庫がありません。
			case 'E016' :
					{
						$fatalError = true;
						$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_OUT_OF_STOCK_ORDER_FROM_PPL' ) . "（６９）";
						break;
					}
			// infocode : 上記以外
			default :
				{
					$fatalError = true;
					$message = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "（" . $infocode . "）";
				}
		}

		return array (
				$message,
				$fatalError
		);
	}
}