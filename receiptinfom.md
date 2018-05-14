<?php
/**
 * ReceiptInfo class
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
use App\Utils\BizAgentTableConst;
use App\Utils\BizAgentConst;

/**
 * DBアクセス（レシート情報）
 *
 */
class ReceiptInfo extends BizAgentModel{

  /**
   * レシート存在確認
   * @param object DBへの接続
   * @param array 登録データ
   * @return true（成功） false（失敗）
   */
  public function getCountByTransactionId($conn, $transactionId){


    $sql  = "SELECT count(*) ";
    $sql .= "FROM receipts ";
    $sql .= "WHERE transaction_id = :transaction_id";

    $params = array(
        ':transaction_id' => $transactionId
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * レシート検索（by 注文管理ID）
   *
   * @param object DBへの接続
   * @param string 注文管理ID
   * @return true（成功） false（失敗）
   */
  public function getReceiptByTransactionId($conn, $transactionId){

    $sql  = "SELECT ";
    $sql .= " chain_name ";
    $sql .= ", store_name ";
    $sql .= ", store_tel ";
    $sql .= ", service_type_name ";
    $sql .= ", vertical_flg ";
    $sql .= ", tenant_customer ";
    $sql .= ", tenant_name ";
    $sql .= ", goods_name ";
    $sql .= ", total_amount ";
    $sql .= ", receipt_amount ";
    $sql .= ", request_datetime ";
    $sql .= ", limit_datetime ";
    $sql .= ", ticket_barcode ";
    $sql .= ", paper_count ";
    $sql .= ", payment_agency ";
    $sql .= ", title ";
    $sql .= ", script01 ";
    $sql .= ", script02 ";
    $sql .= ", script03 ";
    $sql .= ", script04 ";
    $sql .= ", script05 ";
    $sql .= ", script06 ";
    $sql .= ", script07 ";
    $sql .= ", script08 ";
    $sql .= ", script09 ";
    $sql .= ", script10 ";
    $sql .= ", script11 ";
    $sql .= ", script12 ";
    $sql .= ", script13 ";
    $sql .= ", script14 ";
    $sql .= ", script15 ";
    $sql .= ", script16 ";
    $sql .= ", script17 ";
    $sql .= ", script18 ";
    $sql .= ", script19 ";
    $sql .= ", script20 ";
    $sql .= ", script21 ";
    $sql .= ", script22 ";
    $sql .= ", script23 ";
    $sql .= ", script24 ";
    $sql .= ", script25 ";
    $sql .= ", script26 ";
    $sql .= ", script27 ";
    $sql .= ", script28 ";
    $sql .= ", script29 ";
    $sql .= ", ticket_print_datetime ";
    $sql .= ", ticket_print_status ";
    $sql .= ", ticket_print_times ";
    $sql .= ", receipt_print_datetime ";
    $sql .= ", receipt_print_status ";
    $sql .= ", receipt_print_times ";
    $sql .= "FROM receipts ";
    $sql .= "WHERE transaction_id = :transaction_id";

    $params = array(
        ':transaction_id' => $transactionId
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * レシート登録
   * @param object DBへの接続
   * @param array 登録データ
   * @return true（成功） false（失敗）
   */
  public function insertReceipt($conn, $params){


    $sql  = "INSERT ";
    $sql .= "INTO receipts(";
    $sql .= "transaction_id ";
    $sql .= ", chain_name ";
    $sql .= ", store_name ";
    $sql .= ", store_tel ";
    $sql .= ", service_type_name ";
    $sql .= ", vertical_flg ";
    $sql .= ", tenant_customer ";
    $sql .= ", tenant_name ";
    $sql .= ", goods_name ";
    $sql .= ", total_amount ";
    $sql .= ", receipt_amount ";
    $sql .= ", request_datetime ";
    $sql .= ", limit_datetime ";
    $sql .= ", ticket_barcode ";
    $sql .= ", paper_count ";
    $sql .= ", payment_agency ";
    $sql .= ", title ";
    $sql .= ", script01 ";
    $sql .= ", script02 ";
    $sql .= ", script03 ";
    $sql .= ", script04 ";
    $sql .= ", script05 ";
    $sql .= ", script06 ";
    $sql .= ", script07 ";
    $sql .= ", script08 ";
    $sql .= ", script09 ";
    $sql .= ", script10 ";
    $sql .= ", script11 ";
    $sql .= ", script12 ";
    $sql .= ", script13 ";
    $sql .= ", script14 ";
    $sql .= ", script15 ";
    $sql .= ", script16 ";
    $sql .= ", script17 ";
    $sql .= ", script18 ";
    $sql .= ", script19 ";
    $sql .= ", script20 ";
    $sql .= ", script21 ";
    $sql .= ", script22 ";
    $sql .= ", script23 ";
    $sql .= ", script24 ";
    $sql .= ", script25 ";
    $sql .= ", script26 ";
    $sql .= ", script27 ";
    $sql .= ", script28 ";
    $sql .= ", script29 ";
    $sql .= ", ticket_print_datetime ";
    $sql .= ", ticket_print_status ";
    $sql .= ", ticket_print_times ";
    $sql .= ", receipt_print_datetime ";
    $sql .= ", receipt_print_status ";
    $sql .= ", receipt_print_times ";
    $sql .= ", created ";
    $sql .= ", modified )";
    $sql .= "VALUES ( ";
    $sql .= ":transaction_id ";
    $sql .= ", :chain_name ";
    $sql .= ", :store_name ";
    $sql .= ", :store_tel ";
    $sql .= ", :service_type_name ";
    $sql .= ", :vertical_flg ";
    $sql .= ", :tenant_customer ";
    $sql .= ", :tenant_name ";
    $sql .= ", :goods_name ";
    $sql .= ", :total_amount ";
    $sql .= ", :receipt_amount ";
    $sql .= ", :request_datetime ";
    $sql .= ", :limit_datetime ";
    $sql .= ", :ticket_barcode ";
    $sql .= ", :paper_count ";
    $sql .= ", :payment_agency ";
    $sql .= ", :title ";
    $sql .= ", :script01 ";
    $sql .= ", :script02 ";
    $sql .= ", :script03 ";
    $sql .= ", :script04 ";
    $sql .= ", :script05 ";
    $sql .= ", :script06 ";
    $sql .= ", :script07 ";
    $sql .= ", :script08 ";
    $sql .= ", :script09 ";
    $sql .= ", :script10 ";
    $sql .= ", :script11 ";
    $sql .= ", :script12 ";
    $sql .= ", :script13 ";
    $sql .= ", :script14 ";
    $sql .= ", :script15 ";
    $sql .= ", :script16 ";
    $sql .= ", :script17 ";
    $sql .= ", :script18 ";
    $sql .= ", :script19 ";
    $sql .= ", :script20 ";
    $sql .= ", :script21 ";
    $sql .= ", :script22 ";
    $sql .= ", :script23 ";
    $sql .= ", :script24 ";
    $sql .= ", :script25 ";
    $sql .= ", :script26 ";
    $sql .= ", :script27 ";
    $sql .= ", :script28 ";
    $sql .= ", :script29 ";
    $sql .= ", null "; // ticket_print_datetime
    $sql .= ", '0'"; //ticket_print_status ";
    $sql .= ", 0"; //ticket_print_times ";
    $sql .= ", null "; //receipt_print_datetime ";
    $sql .= ", '0'"; //receipt_print_status ";
    $sql .= ", 0";     //receipt_print_times ";
    $sql .= ", now() ";
    $sql .= ", now() )";


    $result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * レシート更新（受付票印刷/領収書印刷 部分は更新無し）
   *
   * @param object DBへの接続
   * @param array 更新データ
   * @return true（成功） false（失敗）
   */
  public function updateReceipt($conn, $params){


    $sql  = "UPDATE receipts ";
    $sql .= "SET ";
    $sql .= " chain_name =  :chain_name ";
    $sql .= ", store_name =  :store_name ";
    $sql .= ", store_tel =  :store_tel ";
    $sql .= ", service_type_name =  :service_type_name ";
    $sql .= ", vertical_flg =  :vertical_flg ";
    $sql .= ", tenant_customer =  :tenant_customer ";
    $sql .= ", tenant_name =  :tenant_name ";
    $sql .= ", goods_name =  :goods_name ";
    $sql .= ", total_amount =  :total_amount ";
    $sql .= ", receipt_amount =  :receipt_amount ";
    $sql .= ", request_datetime =  :request_datetime ";
    $sql .= ", limit_datetime =  :limit_datetime ";
    $sql .= ", ticket_barcode =  :ticket_barcode ";
    $sql .= ", paper_count =  :paper_count ";
    $sql .= ", payment_agency =  :payment_agency ";
    $sql .= ", title =  :title ";
    $sql .= ", script01 = :script01 ";
    $sql .= ", script02 = :script02 ";
    $sql .= ", script03 = :script03 ";
    $sql .= ", script04 = :script04 ";
    $sql .= ", script05 = :script05 ";
    $sql .= ", script06 = :script06 ";
    $sql .= ", script07 = :script07 ";
    $sql .= ", script08 = :script08 ";
    $sql .= ", script09 = :script09 ";
    $sql .= ", script10 = :script10 ";
    $sql .= ", script11 = :script11 ";
    $sql .= ", script12 = :script12 ";
    $sql .= ", script13 = :script13 ";
    $sql .= ", script14 = :script14 ";
    $sql .= ", script15 = :script15 ";
    $sql .= ", script16 = :script16 ";
    $sql .= ", script17 = :script17 ";
    $sql .= ", script18 = :script18 ";
    $sql .= ", script19 = :script19 ";
    $sql .= ", script20 = :script20 ";
    $sql .= ", script21 = :script21 ";
    $sql .= ", script22 = :script22 ";
    $sql .= ", script23 = :script23 ";
    $sql .= ", script24 = :script24 ";
    $sql .= ", script25 = :script25 ";
    $sql .= ", script26 = :script26 ";
    $sql .= ", script27 = :script27 ";
    $sql .= ", script28 = :script28 ";
    $sql .= ", script29 = :script29 ";

    //$sql .= ", ticket_print_datetime ";
    //$sql .= ", ticket_print_status ";
    //$sql .= ", ticket_print_times ";
    //$sql .= ", receipt_print_datetime ";
    //$sql .= ", receipt_print_status ";
    //$sql .= ", receipt_print_times ";
    //$sql .= ", created ";

    $sql .= ", modified  =  now() ";
    $sql .= "WHERE transaction_id = :transaction_id";

    $result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * レシート更新（受付票印刷）
   *
   * @param object DBへの接続
   * @param array 更新データ
   * @return true（成功） false（失敗）
   */
  public function updateReceiptForTicketPrint($conn, $transactionId){


    $sql  = "UPDATE receipts ";
    $sql .= "SET ";
    $sql .= " ticket_print_datetime = now() ";
    $sql .= ", ticket_print_status = " . BizAgentConst::DEF_PRINT_STATUS_ON;
    $sql .= ", ticket_print_times = ticket_print_times + 1 ";
    $sql .= ", modified  =  now() ";
    $sql .= "WHERE transaction_id = :transaction_id";

    $params = array(
        ':transaction_id' => $transactionId
    );

    $result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * レシート更新（領収書印刷）
   *
   * @param object DBへの接続
   * @param array 更新データ
   * @return true（成功） false（失敗）
   */
  public function updateReceiptForReceiptPrint($conn, $transactionId){


    $sql  = "UPDATE receipts ";
    $sql .= "SET ";
    $sql .= " receipt_print_datetime = now() ";
    $sql .= ", receipt_print_status = " . BizAgentConst::DEF_PRINT_STATUS_ON;
    $sql .= ", receipt_print_times = receipt_print_times + 1 ";
    $sql .= ", modified  =  now() ";
    $sql .= "WHERE transaction_id = :transaction_id";

    $params = array(
        ':transaction_id' => $transactionId
    );

    $result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * レシート参照（印刷状態のみ）
   *
   * @param object DBへの接続
   * @param string 取引ID
   * @return true（成功） false（失敗）
   */
  public function getReceiptPrintStatus($conn, $transactionId){

  	$sql  = "SELECT receipt_print_status FROM receipts ";
  	$sql .= "WHERE transaction_id = :transaction_id";

  	$params = array(
  			':transaction_id' => $transactionId
  	);

  	$result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

  	return $result;
  }
  /**
   * レシート更新（印刷状態のみ）
   *
   * @param object DBへの接続
   * @param string 取引ID
   * @return true（成功） false（失敗）
   */
  public function updateReceiptPrintStatusOn($conn, $transactionId){

  	$sql  = "UPDATE receipts ";
  	$sql .= "SET ";
  	$sql .= " receipt_print_status = " . BizAgentConst::DEF_PRINT_STATUS_ON;
  	$sql .= ", modified  =  now() ";
  	$sql .= "WHERE transaction_id = :transaction_id";

  	$params = array(
  			':transaction_id' => $transactionId
  	);

  	$result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

  	return $result;
  }

  /**
   * レシート登録/更新
   *
   * 該当キー（注文管理ID）のデータが存在しない場合、登録を
   * 存在する場合は、更新を行う。
   *
   * @param object DBへの接続
   * @param array 登録/更新データ
   * @param string 注文管理ID
   * @return true（成功） false（失敗）
   */
  public function reflectionReceipt($conn, $params, $transactionId){

    $ret = $this->getCountByTransactionId($conn, $transactionId);
    if (($ret === false) || (count($ret) !== 1)) {
      return false;
    }

    if ($ret[BizAgentTableConst::DEF_COLUMN_COUNT] == 0) {
      $ret = $this->insertReceipt($conn, $params);
    } else {
      $ret = $this->updateReceipt($conn, $params);
    }

  }

}
