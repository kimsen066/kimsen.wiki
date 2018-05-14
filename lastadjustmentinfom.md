<?php
/**
 * LastAdjustmentInfo class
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
use Cake\Log\Log;
use App\Utils\BizAgentDBCommon;

/**
 * DBアクセス（前回精算情報）
 *
 */
class LastAdjustmentInfo extends BizAgentModel{
  /**
   * 前回精算情報取得
   * @param object DBコネクション
   * @return 前回確定通知を行った最後の取引ID
   */
  public function getLastAdjustByTerminalID($conn){

    $sql  = "SELECT transaction_id ";
    $sql .= "FROM last_adjustment_info ";
    $sql .= "WHERE terminal_code = :id ";

    $params = array(
        ':id' => $this->terminal_id
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * 前回精算情報登録
   * @param object DBコネクション
   * @param string 取引ID
   * @return 登録件数
   */
  public function insertLastAdjustmentByTerminalID($conn, $transaction_id){

  	$sql  = "INSERT INTO last_adjustment_info (";
  	$sql .= "terminal_code ";
  	$sql .= ",transaction_id ";
  	$sql .= ",created ";
  	$sql .= ",modified) ";
  	$sql .= "VALUES (";
  	$sql .= ":id ";
  	$sql .= ",:transaction_id ";
  	$sql .= ",now() ";
  	$sql .= ",now() )";

  	$params = array(
  			':id' => $this->terminal_id,
  			':transaction_id' => $transaction_id
  	);

  	// SQL実行
  	$result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

  	// 実行結果の成否を返す
  	return $result;
  }

  /**
   * 前回精算情報更新
   * @param object DBコネクション
   * @param string 取引ID
   * @return 更新件数
   */
  public function updateLastAdjustmentByTerminalID($conn, $transaction_id){

  	$sql  = "UPDATE last_adjustment_info ";
  	$sql .= "SET ";
  	$sql .= "transaction_id = :transaction_id, ";
  	$sql .= "modified = now() ";
   	$sql .= "WHERE terminal_code = :id ";

  	$params = array(
  			':id' => $this->terminal_id,
  			':transaction_id' => $transaction_id
  	);

  	// SQL実行
  	$result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

  	// 実行結果の成否を返す
  	return $result;
  }
}
