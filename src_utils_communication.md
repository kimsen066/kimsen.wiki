<?php
/**
 * Communication class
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
namespace App\Utils;

use Cake\Utility\Xml;
use Cake\Core\Exception\Exception;
use App\Utils\HttpUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use Cake\Utility\Exception\XmlException;
use Cake\Log\Log;
/**
 * 通信処理と応答XML解析処理
 *
*/
class Communication {

	private $xmlAr;
	private $xmlOrg;

	/**
	 * 通信と応答XML解析処理
	 *
	 * @param string $url
	 * @param array $params
	 * @return boolean
	 */
	public function	executeCommunication($url, $params) {

		Log::debug("start Communication.executeCommunication");
		Log::debug("url       : $url");
		Log::debug("parameter : " . BizAgentStringUtil::AssociateArrayToString($params));

		$return = false;

		// HTTP POST通信処理を行う。
		$httputil = new HttpUtil();
		$ret = $httputil->connectToURLByPost($url ,$params);
		// 戻り値
		// 配列[0] : 応答データ（XML形式）
		// 配列[1] : HTTPステータスコード

		Log::debug("response  : $ret[0]");
		Log::debug("HTTP status code : $ret[1]");


		// HTTPステータスコード=200 の場合は応答XMLを展開
		try {
			$this->xmlOrg = $ret[0];
			$this->xmlAr = '';
			$xml = '';
			if ($ret[1] == '200') {
				$xml = Xml::build($ret[0]);
				$this->xmlAr = Xml::toArray($xml);
				//debug($this->xmlAr);
				$return = true;
			} else {
				Log::error("通信エラー url=" . $url . " HTTPステータスコード=" . $ret[1]);
			}
		} catch (XmlException $ex) {
			Log::error("応答データエラー url=" . $url);
			Log::error($ex->getMessage());
			$return = false;
		}

		Log::debug("end   Communication.executeCommunication");

		return $return;
	}

	public function getXmlArray() {
		return $this->xmlAr;
	}
	public function getXmlOrg() {
		return $this->xmlOrg;
	}


}
