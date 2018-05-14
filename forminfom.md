<?php
/**
 * PaymentTransactionInfo class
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
use App\Utils\BizAgentConst;
use App\Utils\BizAgentTableConst;

/**
 * DBアクセス（用紙情報）
 *
 */
class FormInfo extends BizAgentModel{

	/**
	 * 用紙存在確認
	 * @param object DBへの接続
	 * @param array 登録データ
	 * @return true（成功） false（失敗）
	 */
	public function getCountByTransactionId($conn, $transactionId){

		$sql  = "SELECT count(*) ";
		$sql .= "FROM forms ";
		$sql .= "WHERE transaction_id = :transactionId";

		$params = array(
				':transactionId' => $transactionId
		);

		$result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

		return $result;
	}

	/**
	 * 用紙検索
	 * @param object DBへの接続
	 * @param string 注文管理ID
	 * @return true（成功） false（失敗）
	 */
	public function getFormByTransactionId($conn, $transactionId){

		$sql  = "SELECT script_xml ";
		$sql .= ", print_datetime ";
		$sql .= ", print_status ";
		$sql .= ", print_times ";
		$sql .= "FROM forms ";
		$sql .= "WHERE transaction_id = :transactionId";

		$params = array(
				':transactionId' => $transactionId
		);

		$result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

		return $result;
	}

  /**
   * 用紙登録
   * @param object DBへの接続
   * @param array 登録データ
   * @return true（成功） false（失敗）
   */
  public function insertForm($conn, $params){


  	$sql  = "INSERT ";
  	$sql .= "INTO forms(";
  	$sql .= "transaction_id";
  	$sql .= ", script_xml";
  	$sql .= ", print_datetime ";
  	$sql .= ", print_status ";
  	$sql .= ", print_times ";
  	$sql .= ", created ";
  	$sql .= ", modified) ";
   	$sql .= "VALUES ( ";
   	$sql .= ":transaction_id ";
   	$sql .= ", :data ";
   	$sql .= ", :print_datetime ";
   	$sql .= ", :print_status ";
   	$sql .= ", :print_times ";
  	$sql .= ", now() ";
  	$sql .= ", now() ";
  	$sql .= ")";

  	$result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * 用紙更新
   * @param object DBへの接続
   * @param array 更新データ
   * @return true（成功） false（失敗）
   */
  public function updateForm($conn, $params){


  	$sql  = "UPDATE forms ";
  	$sql .= "SET  ";
  	$sql .= "script_xml = :data";
  	$sql .= ", print_datetime = :print_datetime ";
  	$sql .= ", print_status = :print_status ";
  	$sql .= ", print_times = :print_times ";
  	$sql .= ", modified  = now() ";
  	$sql .= "WHERE transaction_id = :transaction_id";

  	$result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

  	return $result;
  }

  /**
   * 用紙更新（印刷部分）
   * @param object DBへの接続
   * @param array 検索条件（注文管理ID）
   * @return true（成功） false（失敗）
   */
  public function updateFormForPrintStatus($conn, $transactionId){


  	$sql  = "UPDATE forms ";
  	$sql .= "SET  ";
  	$sql .= " print_datetime = now() ";
  	$sql .= ", print_status = " . BizAgentConst::DEF_PRINT_STATUS_ON;
  	$sql .= ", print_times = print_times + 1 ";
  	$sql .= ", modified  = now() ";
  	$sql .= "WHERE transaction_id = :transaction_id";

  	$params = array(
  			':transaction_id' => $transactionId
  	);

  	$result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

  	return $result;
  }


  /**
   * 用紙登録/更新
   *
   * 該当キー（注文管理ID）のデータが存在しない場合、登録を
   * 存在する場合は、更新を行う。
   *
   * @param object DBへの接続
   * @param array 登録/更新データ
   * @param string 注文管理ID
   * @return true（成功） false（失敗）
   */
  public function reflectionForm($conn, $params, $transactionId){

  	$ret = $this->getCountByTransactionId($conn, $transactionId);
  	if (($ret === false) || (count($ret) !== 1)) {
  		return false;
  	}

	if ($ret[BizAgentTableConst::DEF_COLUMN_COUNT] == 0) {
		$ret = $this->insertForm($conn, $params);
	} else {
		$ret = $this->updateForm($conn, $params);
	}

  }

}
