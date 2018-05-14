<?php
/**
 * BizShopInfoMapSelectInfo class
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
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizShopInfoMapSelectConst;

/**
 * DBアクセス（地図情報検索）
 *
 */
class BizShopInfoMapSelectInfo extends BizAgentModel{
  /**
   * 地図情報取得
   * @param object conn DBへの接続
   * @param area 都道府県コード
   * @return array 指定した都道府県に存在する店舗の地図情報
   */
  public function getBizShopInfo($conn,$data){

  	// 都道府県コードが取得できない場合は、空文字を渡す
  	if (isset($data[BizShopInfoMapSelectConst::DEF_IF_CL_AREA_NAME])) {
  		$area = $data[BizShopInfoMapSelectConst::DEF_IF_CL_AREA_NAME];
  	} else {
  		$area = "";
  	}

  	// 会社コードが取得できない場合は、会社コードは検索条件としない
  	if (isset($data[BizShopInfoMapSelectConst::DEF_IF_CL_COMPANY_ID])) {
  		$companyid = $data[BizShopInfoMapSelectConst::DEF_IF_CL_COMPANY_ID];
  	} else {
  		$companyid = "";
  	}

    $sql  = "SELECT ";
    $sql .= "chain_name, ";
    $sql .= "print_store_name, ";
    $sql .= "stores.address, ";
    $sql .= "stores.tel, ";
    $sql .= "business_hours, ";
    $sql .= "regular_closing_day, ";
    $sql .= "longitude, ";
    $sql .= "latitude, ";
    $sql .= "map_marker_file_name, ";
    $sql .= "map_remarks ";
    $sql .= "FROM stores ";
    $sql .= "INNER JOIN companies ON companies.id = stores.company_id ";
    $sql .= "WHERE prefecture_code = :area ";

    // 会社コードが指定されている場合、検索条件追加
    if ($companyid != "" ) {
    	$sql .= "AND company_id = '".$companyid."' ";
  	}

    $sql .= "AND stores.delete_flg = 'false' ";
    $sql .= "AND companies.delete_flg = 'false' ";
    // -----------------------------
    // インシデント No.5   2016/09/13
    $sql .= "AND longitude IS NOT NULL ";
    $sql .= "AND latitude  IS NOT NULL ";
    // -----------------------------
    $sql .= "ORDER BY chain_name,print_store_name ASC ";

    $params = array(
        ':area' => $area
    );

    BizAgentLogUtil::logDebug('BizShopInfoMapSelect');
    BizAgentLogUtil::logDebug($sql);
    $result = $conn->execute($sql,$params);
    return $result;
  }

}