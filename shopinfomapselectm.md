<?php
/**
 * BizShopInfoMapSelect class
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

use Cake\Core\Configure;
use Cake\Datasource\ConnectionManager;
use Cake\Log\Log;
use Cake\Utility\Xml;
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizShopInfoMapSelectConst;
use App\Utils\BizAgentConst;
use App\Model\BizShopInfoMapSelectInfo;

/**
 * 地図情報検索（MODEL）
 *
 */
class BizShopInfoMapSelect extends BizAgentModel {

	/**
	 * 地図情報検索
	 * @param string $area 都道府県コード
	 * @return $xmlString 地図リストXML
	 */
	public function mapSelect($data) {

		// 処理開始
		BizAgentLogUtil::logInfo("start BizShopInfoMapSelect.shopInfo",$this->terminal_id);
		BizAgentLogUtil::logDebug("Params :".BizAgentStringUtil::AssociateArrayToString($data), $this->terminal_id);

		// 取引情報を取得する。
		$bizShopInfoMapSelect = new BizShopInfoMapSelectInfo($data);

		$conn = BizPayDBCommon::getConnection();
		if ($conn === false){
			$xmlArray = ['response' => ['infocode' => BizShopInfoMapSelectConst::DEF_RESULT_NG]];
			$xmlObject = Xml::fromArray($xmlArray);

			$xmlString = $xmlObject->asXML();

			return $xmlString;
		}

		try {
			// 検索処理
			$shopInfo = $bizShopInfoMapSelect->getBizShopInfo($conn,$data);

			// 検索結果0件の場合、エラーを返す
			if ($shopInfo->rowCount() == 0 ) {
				$xmlArray = ['response' => ['infocode' => BizShopInfoMapSelectConst::DEF_RESULT_NG]];
				$xmlObject = Xml::fromArray($xmlArray);

				$xmlString = $xmlObject->asXML();
				BizAgentLogUtil::logDebug("検索結果0件", $this->terminal_id);
			} else {

				// XML作成
				$xmlArray = ['response' => ['infocode' => BizShopInfoMapSelectConst::DEF_RESULT_OK]];

				$xmlObject = Xml::fromArray($xmlArray);

				// 検索結果を全行XML化する
				while ($res = $shopInfo -> fetch('assoc')) {
					$maplist = $xmlObject->addChild('maplist', '');
					$maplist->addChild('chain-name', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_CHAIN]);
					$maplist->addChild('shop-name', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_SHOP]);
					$maplist->addChild('address', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_ADDRESS]);
					$maplist->addChild('tel', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_TEL]);
					$maplist->addChild('open-close', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_OPENCLOSE]);
					$maplist->addChild('regular-closing-day', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_CLOSINGDAY]);
					$maplist->addChild('Longitude', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_LONGITUDE]);
					$maplist->addChild('latitude', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_LATITUDE]);
					$maplist->addChild('maker-file-name', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_MAKERFILENAME]);
					$maplist->addChild('map-remarks', $res[BizShopInfoMapSelectConst::DEF_RESULT_DB_MAPREMARKS]);
				}

			}
		} catch (\PDOException $e){
			$xmlArray = ['response' => ['infocode' => BizShopInfoMapSelectConst::DEF_RESULT_NG]];
			$xmlObject = Xml::fromArray($xmlArray);

			$xmlString = $xmlObject->asXML();
			BizAgentLogUtil::logError($e->getMessage(), $this->terminal_id);

			return $xmlString;
		}


		// XML出力
		$xmlString = $xmlObject->asXML();

		BizAgentLogUtil::logDebug("resXML :".$xmlString, $this->terminal_id);
		return $xmlString;

	}
}