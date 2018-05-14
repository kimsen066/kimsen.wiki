<?php

/**
 * BizPayInitDisplay class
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
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;

/**
 * 支払番号入力画面表示（MODEL）
 */
class BizPayInitDisplay extends BizAgentModel {

	/**
	 * 支払番号入力画面表示
	 *
	 * @param Array $data
	 *        	GETパラメータ
	 * @return boolean
	 */
	public function initDisplay($data, $service) {

		// ////////////////////////////////////////////////
		// 応答用配列初期化
		//
		// ///////////////////////////////////////////////
		$return_array = array (
				BizAgentConst::DEF_IF_CL_RESPONSE => array (
						BizAgentConst::DEF_IF_CL_TERMINAL_ID => '',
						BizAgentConst::DEF_IF_CL_INPUT_NO1 => '',
						BizAgentConst::DEF_IF_CL_INPUT_NO2 => '',
						BizAgentConst::DEF_IF_CL_PIN_NO => '',
						BizAgentConst::DEF_IF_CL_TOP_PAGE => Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE ),
						BizAgentConst::DEF_IF_CL_MESSAGE => __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_READ_BARCORD_OR_TENKEY' )
				)
		);

		$ret_val = '';
		$messages = array ();

		if (isset($data[BizAgentConst::DEF_IF_CL_MESSAGE])) {
			$return_array[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_IF_CL_MESSAGE] = $data[BizAgentConst::DEF_IF_CL_MESSAGE];
		}

		BizAgentLogUtil::logInfo ( 'start BizPayInitDisplay.initDisplay', $this->terminal_id );
		// /////////////////////////////////////////////
		//
		// バリデーションチェック
		//
		// /////////////////////////////////////////////

		BizAgentLogUtil::logDebug ( 'start CHECK Validation', $this->terminal_id );
		$validation = new BizPayValidation ( $data );
		$errors = $validation->chkRequire ( $data );

		if (empty ( $errors )) {
			// エラーがなかったことをログに出力して結果をtrue（成功）とする。
			BizAgentLogUtil::logDebug ( 'Validation OK', $this->terminal_id );
		} else {
			// 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
			BizAgentLogUtil::logDebug ( 'Validation NG', $this->terminal_id );
			BizAgentLogUtil::logWarning ( print_r ( $errors, true ), $this->terminal_id );

			//foreach ( $errors as $msg ) {
			//	$messages [] = implode ( '', $msg );
			//}
			//$ret_val = implode ( '<br>', $messages );

			//$return_array [BizAgentConst::DEF_IF_CL_RESPONSE] [BizAgentConst::DEF_IF_CL_MESSAGE] = $ret_val;
			//return $return_array;
			$rsp = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
					true );
			return $rsp;
		}
		BizAgentLogUtil::logDebug ( 'end CHECK Validation', $this->terminal_id );

		// 戻り値に端末IDをセット
		$return_array [BizAgentConst::DEF_IF_CL_RESPONSE] [BizAgentConst::DEF_IF_CL_TERMINAL_ID] = $data [BizAgentConst::DEF_IF_CL_TERMINAL_ID];

		$this->terminal_id = $data [BizAgentConst::DEF_IF_CL_TERMINAL_ID];

		BizAgentLogUtil::logInfo ( 'start CHECK Terminal Operation', $this->terminal_id );

		$conn = BizPayDBCommon::getConnection ( $this->terminal_id );
		if ($conn == false) {
			// 接続エラー
			//$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' );
			//$return_array [BizAgentConst::DEF_IF_CL_RESPONSE] [BizAgentConst::DEF_IF_CL_MESSAGE] = $ret_val;
			//return $return_array;

			$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
													true,
													__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_READ_BARCORD_OR_TENKEY') );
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
				//$return_array [BizAgentConst::DEF_IF_CL_RESPONSE] [BizAgentConst::DEF_IF_CL_MESSAGE] = $ret_val;
				//return $return_array;

				$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_AVAILABLE_TERMINAL') . "（１０）",
						true,
						__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_READ_BARCORD_OR_TENKEY') );
				return $ret;
			}

			if (($service == BizAgentConst::DEF_IF_SYORI_KBN_PREPAID && $terminal_enable_check['prepaid_type'] !== true)
			                                     ||
			    ($service == BizAgentConst::DEF_IF_SYORI_KBN_RECEIVING_AGENT && $terminal_enable_check['num_type'] !== true))
            {
				$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'TERMINAL_INFO_NULL' );
				BizAgentLogUtil::logError ( $ret_val, $this->terminal_id );
				//$return_array [BizAgentConst::DEF_IF_CL_RESPONSE] [BizAgentConst::DEF_IF_CL_MESSAGE] = $ret_val;
				//return $return_array;

				$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_AVAILABLE_TERMINAL') . "（１０）",
						true,
						__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_READ_BARCORD_OR_TENKEY') );
				return $ret;
			}


			$terminal_info = $terminal->getTerminalByTerminalID ( $conn );
			// 結果をログに出力する。

			// 端末情報が存在しない場合はエラーメッセージを返す。
			if ($terminal_info === false) {
				$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'TERMINAL_INFO_NULL' );
				BizAgentLogUtil::logError ( $ret_val, $this->terminal_id );
				//$return_array [BizAgentConst::DEF_IF_CL_RESPONSE] [BizAgentConst::DEF_IF_CL_MESSAGE] = $ret_val;
				//return $return_array;

				$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_AVAILABLE_TERMINAL') . "（１０）"  ,
						true,
						__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_READ_BARCORD_OR_TENKEY') );
				return $ret;
			}
		} catch ( \PDOException $pdoEx ) {
			$ret_val = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'TERMINAL_INFO_NULL' );
			BizAgentLogUtil::logError ( "端末情報取得時にエラー(getTerminalByTerminalID) " . $pdoEx->getMessage (), $this->terminal_id );
			//$return_array [BizAgentConst::DEF_IF_CL_RESPONSE] [BizAgentConst::DEF_IF_CL_MESSAGE] = $ret_val;
			//return $return_array;

			$ret = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
												true,
												__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_READ_BARCORD_OR_TENKEY') );
			return $ret;
		}

		BizAgentLogUtil::logDebug ( BizAgentStringUtil::AssociateArrayToString ( $terminal_info ), $this->terminal_id );

		// 成功時の応答を返す。
		return $return_array;
	}
}