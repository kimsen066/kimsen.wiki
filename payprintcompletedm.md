<?php

/**
 * BizPayPrintCompleted class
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
use Cake\Core\Configure;
use App\Model;
use App\Model\BizAgentModel;
use Cake\Log\Log;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentTableConst;
use App\Utils\BizAgentDateUtil;
use App\Utils\BizAgentXmlUtil;

/**
 * 印刷完了処理（MODEL）
 */
class BizPayPrintCompleted extends BizAgentModel {

	/**
	 * 印刷完了
	 *
	 * 該当の収納取引情報の収納ステータスを入金済に変更する。
	 *
	 * @param	Array 連想配列の要求データ
	 * @return string XML形式データ
	 */
	public function printCompleted($requestData) {
		BizAgentLogUtil::logInfo ( 'start BizPayPrintCompleted.printCompleted', $this->terminal_id );

		// バリデーションチェック(端末IDチェック)
		$validation = new BizPayValidation ( $requestData );
		$tid_error = $validation->chkRequire ( $requestData );
		// サービス識別、注文管理番号、取引IDをチェック
		$main_error = $validation->chkRequireMainParams ( $requestData, false );
		// バリデーション結果をマージ
		$errors = array_merge ( $tid_error, $main_error );

		if (! empty ( $errors )) {
			// 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
			BizAgentLogUtil::logDebug ( 'Validation NG', $this->terminal_id );
			BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );
			foreach ( $errors as $msg ) {
				$messages [] = implode ( '', $msg );
			}
			$ret_val = implode ( '', $messages );

			//$rsp = $this->editErrorResponse ( $requestData, $ret_val );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					true );
			return $rsp;
		}

		// DBコネクションを取得
		$conn = BizPayDBCommon::getConnection ($this->terminal_id);
		if ($conn === false) {
			// 接続エラー
			//$rsp = $this->editErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' ) );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					false );
			return $rsp;
		}

		$ret_trans = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
		if (!$ret_trans) {
			//$rsp = $this->editErrorResponse ( $requestData,	__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_START_TRANSACTION' ) );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					false );
			return $rsp;
		}

		$paymentTransaction = new PaymentTransactionInfo ( $requestData );

		// 収納取引テーブルの収納状態を入金済に、入金日時を現在日時で設定
		try {
			$resultUpdate = $paymentTransaction->updateReceiptStatusAndReceiptDatetime ( $conn, $requestData);
			if (! $resultUpdate) {
				BizAgentLogUtil::logError ( "収納取引情報無(updatePaymentStatus) " , $this->terminal_id );

				//$rsp = $this->editErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_PAYMENT_UPDATE_ERROR' ) );
				$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
						false );
				BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
				return $rsp;
			}
		} catch ( \PDOException $pdoEx ) {
			BizAgentLogUtil::logError ( "収納取引情報更新(印刷中-入金済)でエラー(updatePaymentStatus) " . $pdoEx->getMessage (), $this->terminal_id );
			//$rsp = $this->editErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_PAYMENT_UPDATE_ERROR' ) );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					false );
			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		$ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
		if (!$ret_trans) {
			//$rsp = $this->editErrorResponse ( $requestData,	__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
			$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					false );
			BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
			return $rsp;
		}

		// 応答データを編集する。
		$rsp = $this->editNormalResponse ($requestData);

		BizAgentLogUtil::logInfo ( 'end   BizPayPrintCompleted.printCompleted', $this->terminal_id );

		// 成功時の応答を返す。
		print $rsp;
	}

	/**
	 * 正常応答編集
	 */
	private function editNormalResponse($requestData) {

		$requestData[BizAgentConst::DEF_IF_CL_RETCODE] = BizAgentConst::DEF_IF_CL_RETCODE_OK;
		$requestData[BizAgentConst::DEF_IF_CL_MESSAGE] = '';

		// 応答のXMLを編集する。
		$xmlUtil = new BizAgentXmlUtil ($this->terminal_id);

		$rsp = $xmlUtil->makeArrayToXml ( $requestData, BizAgentConst::DEF_IF_CL_ROOT);

		BizAgentLogUtil::logInfo ( "応答: " . $rsp, $this->terminal_id );
		return $rsp;
	}
	/**
	 * エラー応答編集
	 */
	private function editErrorResponse($requestData, $message, $rspBaseData = null) {

		$rspArray = array();

		if (isset($requestData)) {
			$rspArray = array (
				BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
				BizAgentConst::DEF_IF_CL_REPLY_TIME => BizAgentDateUtil::getCurrentDateTime(),
				BizAgentConst::DEF_IF_CL_SERVICE_ID => $this->serviceId,
				BizAgentConst::DEF_IF_CL_RETCODE => BizAgentConst::DEF_IF_CL_RETCODE_NG,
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