<?php

/**
 * BizPayRequestXml class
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
use App\Utils\BizAgentConst;
use App\Utils\BizAgentXmlUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentStringUtil;

/**
 * XMLリクエスト処理クラス
 *
 * XML形式の要求を連想配列に変換する。
 */
class BizPayRequestXml {

	/**
	 * 要求取得
	 *
	 * XML形式データを確認し連想配列に変換し返却する。
	 *
	 * @param string XML形式データ
	 * @return 正常：連想配列 , 異常：false
	 */
	public function getRequestData($request) {

		if (!isset($request)) {
			$request = '';
		}

		BizAgentLogUtil::logDebug("BizPayRequestXml req=" . $request);

		// 要求を連想配列に変換する。
		$xmlRequest = array ();
		$requestData = array ();
		$xmlUtil = new BizAgentXmlUtil ();

		// XML確認と変換
		$retXml = $xmlUtil->xmlAnalysis ( $request );
		if ($retXml) {
			// 連想配列で取得
			$xmlRequest = $xmlUtil->getXmlArray ();
			$requestData = $xmlRequest[BizAgentConst::DEF_IF_CL_REQUEST];
		} else {
			return false;
		}

		BizAgentLogUtil::logDebug("BizPayRequestXml req=" . BizAgentStringUtil::AssociateArrayToString($requestData));

		return $requestData;
	}
}