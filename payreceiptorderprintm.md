<?php

/**
 * BizPayReceiptOrderPrint class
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
use App\Model;
use App\Model\BizAgentModel;
use App\Model\BizPayPrintInfoForIssueReceipt;
use Cake\Log\Log;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentTableConst;
use App\Utils\BizAgentXmlUtil;
use App\Utils\BizAgentDateUtil;

/**
 * 再印刷処理（MODEL）
 */
class BizPayReceiptOrderPrint extends BizAgentModel {

	/* 汎用コードマスター */
	/* 帳票共通固定文言 */
	private $type500code1;
	/* レシート固定文言　タイトル */
	private $type502code10;
	/* レシート固定文言　項目名1 */
	private $type502code20;
	/* レシート固定文言　金額細く */
	private $type502code30;
	/* レシート固定文言　メッセージ */
	private $type502code40;
	/* */
	private $type102code0;

	/**
	 * 再印刷処理
	 *
	 * 指定された注文情報について領収書印刷データを取得し返却する。
	 *
	 * @param  	Array 連想配列の要求データ
	 * @return string XML形式データ
	 */
	public function receiptOrderPrint($requestData) {
		BizAgentLogUtil::logInfo ( 'start BizPayReceiptOrderPrint.receiptOrderPrint', $this->terminal_id );

		// 用紙のページ数
		$pageCount = 0;
		$this->serviceId = '';

		// バリデーションチェック(端末IDチェック)
		$validation = new BizPayValidation ( $requestData );
		$tid_error = $validation->chkRequire ( $requestData );
		// 注文管理番号、取引IDをチェック
		$main_error = $validation->chkRequireMainParams ( $requestData, false );
		// バリデーション結果をマージ
		$errors = array_merge ( $tid_error, $main_error );

		if (! empty ( $errors )) {
			// 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
			BizAgentLogUtil::logDebug ( 'Validation NG', $this->terminal_id );
			BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );

			//foreach ( $errors as $msg ) {
			//	$messages [] = implode ( '', $msg );
			//}
			//$ret_val = implode ( '', $messages );

			//$rsp = $this->editErrorResponse ( $requestData,	BizAgentConst::DEF_IF_CL_RETCODE_NG, $ret_val );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					true );
			return $rsp;
		}


		// DBコネクションを取得
		$conn = BizPayDBCommon::getConnection ($this->terminal_id);
		if ($conn === false) {
			// 接続エラー
			//$rsp = $this->editErrorResponse ( $requestData,	BizAgentConst::DEF_IF_CL_RETCODE_NG, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' ) );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
      				true );
			return $rsp;
		}

		$ret_trans = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
		if (!$ret_trans) {
			//$rsp = $this->editErrorResponse ( $requestData,	__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_START_TRANSACTION' ) );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					true );
			return $rsp;
		}

		$paymentTransaction = new PaymentTransactionInfo ( $requestData );

		// 取引IDで収納取引情報を取得する。
		try {
			$paymentTransactionData = $paymentTransaction->getPaymentTransactionByTorihikiId ( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
			if (! $paymentTransactionData) {
				BizAgentLogUtil::logError ( "収納取引情報無(getPaymentTransactionByTorihikiId) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

				$rsp = $this->editErrorResponse ( $requestData,	BizAgentConst::DEF_IF_CL_RETCODE_NG, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_PAYMENT_TRANSACTION' ) );
				BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
				return $rsp;
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "収納取引情報検索でエラー(getPaymentTransactionByTorihikiId) " . $pdoEx->getMessage (), $this->terminal_id );
			//$rsp = $this->editErrorResponse ( $requestData, BizAgentConst::DEF_IF_CL_RETCODE_NG, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_PAYMENT_TRANSACTION' ) );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					false );
			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		/* 対象の収納状態が入金済以外の場合はエラーとして、再度読み直しを行う。 */
		if ($paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_STATUS] != BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT) {
			BizAgentLogUtil::logWarning( "収納状態が変わっていました。印刷処理は中断します。", $this->terminal_id );
			$rsp = $this->editErrorResponse ( $requestData, BizAgentConst::DEF_IF_CL_RETCODE_STATUS, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_CHANGE_STATUS_PRINT' ) );
			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;

		}

		$bizPayPrintInfoForIssueReceipt = new BizPayPrintInfoForIssueReceipt($requestData);
		$bizPayPrintInfoForIssueReceipt->setPaymentTransactionData($paymentTransactionData);
		//
		$ret = $bizPayPrintInfoForIssueReceipt->getPrintInfoForReceipt($conn, $requestData, true);
		if (!$ret) {
			//$rsp = $this->editErrorResponse(null, null, null, $bizPayPrintInfoForIssueReceipt->getRspdata());
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
      		false );BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		$ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
		if (!$ret_trans) {
			//$rsp = $this->editErrorResponse ( $requestData,	BizAgentConst::DEF_IF_CL_RETCODE_NG, _d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					false );
			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		// 応答データを編集する。
		$rsp = $this->editNormalResponse (
						/* 印刷データ */
						$bizPayPrintInfoForIssueReceipt->getRspdata(),
						/* 用紙の件数 */
						intval ( $bizPayPrintInfoForIssueReceipt->getReceiptData() [BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAPER_COUNT] ),
						/* 用紙情報 */
						$bizPayPrintInfoForIssueReceipt->getFormData()
					);

		BizAgentLogUtil::logInfo ( 'end   BizPayReceiptOrderPrint.receiptOrderPrint', $this->terminal_id );

		// 成功時の応答を返す。
		print $rsp;
	}

	/**
	 * 正常応答編集
	 */
	private function editNormalResponse($printData, $pageCount, $formData) {

		// 用紙情報が存在すれば設定する
		$addData = null;
		if ($pageCount > 0) {
			$addData .= "<?xml version=\"1.0\" encoding=\"UTF-8\"?>";
			$addData .= "<" . BizAgentConst::DEF_IF_CL_ROOT . ">";
			$addData .=	$this->checkAndGetArray($formData, BizAgentTableConst::DEF_FORMS_COLUMN_SCRIPT_XML);
			$addData .= "</" . BizAgentConst::DEF_IF_CL_ROOT . ">";
		}

		// 応答のXMLを編集する。
		$formArray = null;
		$xmlUtil = new BizAgentXmlUtil ($this->terminal_id);
		// 用紙情報を連想配列に変換
		if (isset($addData)) {
			$ret = $xmlUtil->xmlAnalysis($addData);
			$tmpArray = $xmlUtil->getXmlArray();
			$formArray = $tmpArray[BizAgentConst::DEF_IF_CL_ROOT];
		}

		$rsp = $xmlUtil->makeArrayToXml ( $printData, BizAgentConst::DEF_IF_CL_ROOT, $formArray);

		BizAgentLogUtil::logInfo ( "応答: " . $rsp, $this->terminal_id );
		return $rsp;
	}
	/**
	 * エラー応答編集
	 */
	private function editErrorResponse($requestData, $errorCode, $message, $rspBaseData = null) {

		$rspArray = array();

		if (isset($requestData)) {
			$rspArray = array (
				BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
				BizAgentConst::DEF_IF_CL_REPLY_TIME => BizAgentDateUtil::getCurrentDateTime(),
				BizAgentConst::DEF_IF_CL_SERVICE_ID => $this->serviceId,
				BizAgentConst::DEF_IF_CL_RETCODE => $errorCode,
				BizAgentConst::DEF_IF_CL_MESSAGE => $message
				);
		} else {
			$rspArray = $rspBaseData;
		}

		// 応答のXMLを編集する。
		$xmlUtil = new BizAgentXmlUtil ($this->terminal_id);
		$rsp = $xmlUtil->makeArrayToXml ( $rspArray, BizAgentConst::DEF_IF_CL_ROOT );

		BizAgentLogUtil::logError ( "応答: " . $rsp, $this->terminal_id );

		return $rsp;
	}
}