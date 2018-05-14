<?php
/**
 * GeneralCodeInfo class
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
use App\Utils\BizAgentConst;

/**
 * DBアクセス（端末情報）
 *
 */
class GeneralCodeInfo extends BizAgentModel{
  /**
   * 汎用コード取得
   * @param object DBへの接続
   * @param type 汎用コード種別
   * @param code 汎用コード
   * @return 汎用コード情報
   */
  public function getGeneralCodeByTypeAndCode($conn, $type, $code){

    $sql  = "SELECT name ";
    $sql  .= ", character_item1 ";
    $sql  .= ", character_item2 ";
    $sql  .= ", character_item3 ";
    $sql  .= ", character_item4 ";
    $sql  .= ", character_item5 ";
    $sql  .= ", character_item6 ";
    $sql  .= ", character_item7 ";
    $sql  .= ", character_item8 ";
    $sql  .= ", character_item9 ";
    $sql  .= ", character_item10 ";
    $sql  .= "FROM general_codes ";
    $sql  .= "WHERE general_code_type = :type ";
    $sql  .= "AND general_code = :code ";

    $params = array(
    	':type' => $type,
        ':code' => $code
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * 汎用コード取得(タイプ)
   * @param object DBへの接続
   * @param type 汎用コード種別
   * @return 汎用コード情報
   */
  public function getGeneralCodeByType($conn, $type){

  	$sql  = "SELECT name ";
  	$sql  .= ", character_item1 ";
  	$sql  .= ", character_item2 ";
  	$sql  .= ", character_item3 ";
  	$sql  .= ", character_item4 ";
  	$sql  .= ", character_item5 ";
  	$sql  .= ", character_item6 ";
  	$sql  .= ", character_item7 ";
  	$sql  .= ", character_item8 ";
  	$sql  .= ", character_item9 ";
  	$sql  .= ", character_item10 ";
  	$sql  .= "FROM general_codes ";
  	$sql  .= "WHERE general_code_type = :type ";
  	$sql  .= "ORDER BY general_code";

  	$params = array(
  			':type' => $type
  	);

  	$result = BizPayDBCommon::selectAllQuery($conn, $sql, $params, $this->terminal_id);

  	return $result;
  }

}
