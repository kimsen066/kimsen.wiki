<?php
/**
 * BizAgentModel class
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

use Cake\Log\Log;
use Cake\Core\Configure;
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentXmlUtil;

/**
 * BizAgentモデル
 *
 */
class BizAgentModel {
  /**
   * 端末ID
   * @var string
   */
  public $terminal_id;

  /**
   * コンストラクタ
   *
   * リクエストパラメータから端末IDを取得する。
   * 端末IDが未設定の場合は空文字を設定する。
   * @param mixed $data リクエストパラメータ配列
   * @return なし
   */
  public function __construct($data = NULL) {
    if (isset($data[BizAgentConst::DEF_IF_CL_TERMINAL_ID])) {
      $this->terminal_id = $data[BizAgentConst::DEF_IF_CL_TERMINAL_ID];
    } else {
      $this->terminal_id = '';
    }
  }

  /**
   * 値存在チェック（DB返却配列）
   *
   * 値が設定されている場合は、その値を返却する。
   * 値が未設定の場合は空文字を返却する。
   *
   * @param
   *        	string 対象文字列（連想配列）
   * @param
   *        	string 連想配列のキー
   * @return string 確認後の文字列
   */
  protected function checkAndGetArray($arr, $key) {
  	if (isset ( $arr )) {
  		if ($arr !== false) {
  			$value = $arr [$key];
  			if (isset ( $value )) {
  				// 値を返却
  				return $value;
  			} else {
  				BizAgentLogUtil::logWarning(BizAgentStringUtil::AssociateArrayToString($arr) . " の " . $key . " に値が設定されていません。", $this->terminal_id);
  			}
  		}
  	}

  	return '';
  }

  /**
   * 値存在チェック（文字列）
   *
   * 値が設定されている場合は、その値を返却する。
   * 値が未設定の場合は空文字を返却する。
   *
   * @param
   *        	string 対象文字列
   * @return string 確認後の文字列
   */
  protected function checkAndGetValue($value) {
  	if (isset ( $value )) {
  		return $value;
  	} else {
  		return '';
  	}
  }

  /**
   * 値存在チェック（数字）
   *
   * 値が設定されている場合は、その値を返却する。
   * 値が未設定の場合は'0'を返却する。
   *
   * @param
   *        	string 対象文字列
   * @return string 確認後の文字列
   */
  protected function checkAndGetNumeric($value) {
  	if (isset ( $value )) {
  		return $value;
  	} else {
  		return '0';
  	}
  }

  protected function editSystemErrorResponse($sysmessage, $fatalError = false, $message = '') {

  	if ($fatalError) {
  		$notify = 1;
  	} else {
  		$notify = 0;
  	}

  	$ret = array (
  			BizAgentConst::DEF_IF_CL_RESPONSE => array (
  					BizAgentConst::DEF_INTERNAL_RET_CODE => BizAgentConst::DEF_INTERNAL_RET_CODE_NG,
					BizAgentConst::DEF_IF_CL_FATAL_ERROR => $notify,
  					BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
  					BizAgentConst::DEF_IF_CL_TOP_PAGE => Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE ),
					BizAgentConst::DEF_IF_CL_SYSTEM_ERROR => $sysmessage,
  					BizAgentConst::DEF_IF_CL_MESSAGE => $message
  			)
  	);

  	return $ret;
  }

  /**
   * エラー応答編集(XML)
   */
  protected function editSystemErrorResponseForAjax($sysmessage, $fatalError = false, $message = '') {

  	if ($fatalError) {
  		$notify = 1;
  	} else {
  		$notify = 0;
  	}

  	$rspArray = array (
  			BizAgentConst::DEF_IF_CL_RETCODE => BizAgentConst::DEF_IF_CL_RETCODE_NG,
  			BizAgentConst::DEF_IF_CL_FATAL_ERROR => $notify,
  			BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
  			BizAgentConst::DEF_IF_CL_TOP_PAGE => Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE ),
  			BizAgentConst::DEF_IF_CL_SYSTEM_ERROR => $sysmessage,
   			BizAgentConst::DEF_IF_CL_MESSAGE => $message
  	);

  	$xmlUtil = new BizAgentXmlUtil ();
  	$rsp = $xmlUtil->makeArrayToXml ( $rspArray, BizAgentConst::DEF_IF_CL_RESPONSE);

  	BizAgentLogUtil::logError ( "応答: " . $rsp, $this->terminal_id );

  	return $rsp;
  }

}
