<?php

/**
 * BizPayReceiptReprintList class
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
use Cake\Log\Log;
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;

/**
 * 再印刷対象取得（MODEL）
 */
class BizPayReceiptReprintList extends BizAgentModel {

	/**
	 * 再印刷対象リスト取得
	 *
	 * @param Array GETパラメータ
	 * @return boolean
	 */
	public function getReceiptReprintList($data) {

		$ret_val = '';
		$messages = array ();

		BizAgentLogUtil::logInfo ( 'start BizPayReceiptReprintList.getReceiptReprintList', $this->terminal_id );

		$validation = new BizPayValidation ( $data );
		$errors = $validation->chkRequire ( $data );

		if (!empty ( $errors )) {
			BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );

			//foreach ( $errors as $msg ) {
			//	$messages [] = implode ( '', $msg );
			//}
			//$ret_val = implode ( '<br>', $messages );

			//$ret = $this->editErrorResponse($ret_val);
			$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					true );
			return $ret;
		}

		$conn = BizPayDBCommon::getConnection ( $this->terminal_id );
		if ($conn === false) {
			// 接続エラー
			$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' );
			$ret = $this->editErrorResponse($ret_val);
			return $ret;
		}

		try {
			// 端末情報を取得する。
			$terminal = new TerminalInfo ( $data );

			// 端末の稼働チェックを行う。
			$terminal_enable_check = $terminal->getServiceInfo($conn);
			if ($terminal_enable_check === false) {
				$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'TERMINAL_INFO_NULL' );
				BizAgentLogUtil::logError ( $ret_val, $this->terminal_id );

				$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_AVAILABLE_TERMINAL') . "（１０）",
						false);
				return $ret;
			}
		} catch ( \PDOException $pdoEx ) {
			$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'TERMINAL_INFO_NULL' );
			BizAgentLogUtil::logError ( "端末情報取得時にエラー(getServiceInfo) " . $pdoEx->getMessage (), $this->terminal_id );

			$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					false);
			return $ret;
		}

		try {
			// 収納取引情報を取得する。
			$payment_transaction_info = new PaymentTransactionInfo( $data );

			$payment_transaction = $payment_transaction_info->getReceiptReprint( $conn );

		} catch ( \PDOException $pdoEx ) {
			$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'TERMINAL_INFO_NULL' );
			BizAgentLogUtil::logError ( "収納取引情報取得時（再印刷）にエラー(getReceiptReprint) " . $pdoEx->getMessage (), $this->terminal_id );
			//$ret = $this->editErrorResponse($ret_val);
			$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					false );
			return $ret;
		}

		$rsp = $this->editNormalResponse($payment_transaction);

		BizAgentLogUtil::logInfo ( 'end   BizPayReceiptReprintList.getReceiptReprintList', $this->terminal_id );

		// 成功時の応答を返す。
		return $rsp;
	}

	/**
	 * 正常応答編集
	 */
	private function editNormalResponse($data) {

		$rsp = array();

		// 戻り値準備
		if (count($data) == 0 || $data === false) {
			// 対象データ無しの場合
			$rsp = array(
					BizAgentConst::DEF_IF_CL_RESPONSE => array (
						BizAgentConst::DEF_IF_CL_RSP_DETAIL => array (
							BizAgentConst::DEF_IF_CL_TOP_PAGE => Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE ),
							BizAgentConst::DEF_IF_CL_MESSAGE => __d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_REPRINT'),
							BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id
						)
					)
			);
		} else {
			$rsp[BizAgentConst::DEF_IF_CL_RESPONSE] = $data;
			$rsp[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_IF_CL_RSP_DETAIL][BizAgentConst::DEF_IF_CL_TERMINAL_ID] = $this->terminal_id;
			$rsp[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_IF_CL_RSP_DETAIL][BizAgentConst::DEF_IF_CL_TOP_PAGE] = Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE );
			$rsp[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_IF_CL_RSP_DETAIL][BizAgentConst::DEF_IF_CL_MESSAGE] = '';
		}

		return $rsp;
	}

	/**
	 * エラー応答編集
	 */
	private function editErrorResponse($message) {

		// 戻り値準備
		$rsp = array (
				BizAgentConst::DEF_IF_CL_RESPONSE => array (
						BizAgentConst::DEF_IF_CL_RSP_DETAIL => array (
							BizAgentConst::DEF_IF_CL_TOP_PAGE => Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE ),
							BizAgentConst::DEF_IF_CL_MESSAGE => $message,
							BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id
						)
				)
		);

		return $rsp;
	}



}