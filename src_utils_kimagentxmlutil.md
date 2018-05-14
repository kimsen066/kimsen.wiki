<?php

/**
 * BizAgentXmlUtil class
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
use App\Utils\BizAgentLogUtil;
use Cake\Utility\Exception\XmlException;
use Cake\Log\Log;

/**
 * XMLユーティリティ
 */
class BizAgentXmlUtil {

	// 端末ID
	public $terminalId;
	// XML形式データを連想配列に変換したデータ
	public $xmlAr;
	// エラー発生時のメッセージ
	public $errorMessage;

	/**
	 * コンストラクタ
	 *
	 * @param
	 *        	string 端末ID
	 */
	public function __construct($tid = NULL) {
		if (isset ( $tid )) {
			$this->terminal_id = $tid;
		} else {
			$this->terminal_id = '';
		}

		$this->xmlArray = array ();
		$this->errorMessage = '';
	}

	/**
	 * XML展開処理
	 *
	 * @param
	 *        	string XML形式データ
	 * @return true : 正常終了 false: 異常終了
	 */
	public function xmlAnalysis($data) {
		$return = true;

		BizAgentLogUtil::logDebug ( "start BizAgentXmlUtil.xmlAnalysis", $this->terminalId );

		try {
			$xml = '';
			// 引数のXML形式データを取込み連想配列に変換
			$xml = Xml::build ( $data );
			$this->xmlAr = Xml::toArray ( $xml );
		} catch ( XmlException $ex ) {
			BizAgentLogUtil::logDebug ( "XML形式エラー" , $this->terminalId );
			BizAgentLogUtil::logDebug ( $ex->getMessage () );
			$this->errorMessage = $ex->getMessage ();
			$return = false;
		} catch ( \DOMException $dom ) {
			BizAgentLogUtil::logDebug ( "XML形式エラー" , $this->terminalId );
			BizAgentLogUtil::logDebug ( $dom->getMessage () );
			$this->errorMessage = $dom->getMessage ();
			$return = false;
		}

		BizAgentLogUtil::logDebug ( "end   BizAgentXmlUtil.xmlAnalysis result=" . $return, $this->terminalId );

		return $return;
	}

	/**
	 * データ取得
	 *
	 * @return array 連想配列
	 */
	public function getXmlArray() {
		return $this->xmlAr;
	}

	/**
	 * エラーメッセージ取得
	 *
	 * @return string エラーメッセージ
	 */
	public function getErrorMessage() {
		return $this->errorMessage;
	}

	/**
	 * XML編集（配列から）
	 *
	 * @param array XMLに設定するとキーと値の組み合わせ
	 * @param string ルートタグ名
	 * @param array 追加するキーと値の組み合わせ
	 * @param
	 * @return XML形式データ
	 */
	public function makeArrayToXml($arrs, $root, $addArrs = NULL) {

		$xmlStr = "<?xml version=\"1.0\" encoding=\"UTF-8\"?>";
		$xmlStr .= "<" . $root . ">";
		$xmlStr .= "</" . $root . ">";

		$xml = Xml::build($xmlStr);
		foreach ( (array)$arrs as $key => $value ) {
			$xml->addChild ( $key, $value );
		}

		if (isset($addArrs)) {
			foreach ( (array)$addArrs as $key => $value ) {
				$xml->addChild ( $key, $value );
			}
		}

		return $xml->asXML ();
	}

}