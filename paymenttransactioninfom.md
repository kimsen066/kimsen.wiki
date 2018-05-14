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

use Cake\Core\Configure;
use Cake\Datasource\ConnectionManager;
use Cake\Log\Log;
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentDateUtil;
use App\Utils\BatchDBCommon;

/**
 * DBアクセス（収納取引）
 *
 */
class PaymentTransactionInfo extends BizAgentModel{
  /**
   * 収納取引情報取得(by 取引ID)
   * @param object DBコネクション
   * @param string 取引ID
   * @return array 指定した注文管理IDの収納取引情報（失敗時はfalse）
   */
  public function getPaymentTransactionByTorihikiId($conn,$torihikiId){

    $sql  = "SELECT ";
    $sql .= "company_code, ";
    $sql .= "store_code, ";
    $sql .= "terminal_code, ";
    $sql .= "service_type, ";
    $sql .= "amount_include_tax, ";
    $sql .= "stamp_flg, ";
    $sql .= "unit_charge, ";
    $sql .= "payment_agency_code, ";
    $sql .= "order_serial, ";
    $sql .= "payment_no, ";
    $sql .= "confirmation_no, ";
    $sql .= "payment_status, ";
    $sql .= "payment_complete_date,";
    $sql .= "payment_complete_time ";
    $sql .= "FROM payment_transaction ";
    $sql .= "WHERE transaction_id  = :torihiki_id ";

    $params = array(
        ':torihiki_id' => $torihikiId
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * 取引状態を変更する。（収納取引テーブル更新）
   * @param object DBコネクション
   * @param array $data リクエストパラメータ
   * @param string $payment_status 設定するステータス
   * @return bool テーブル更新の成否
   */
  public function updatePaymentStatus($conn,$data,$payment_status){

    $sql  = "UPDATE payment_transaction ";
    $sql .= "SET ";
    $sql .= "payment_status = :payment_status, ";
    $sql .= "modified = now() ";
    $sql .= "WHERE transaction_id  = :torihiki_id ";

    $params = array(
        ':payment_status' => $payment_status,
        ':torihiki_id' => $data[BizAgentConst::DEF_IF_CL_TORIHIKI_ID]
    );

    // SQL実行
    $result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

    // 実行結果の成否を返す
    return $result;
  }

    /**
     * 取引状態を入金済に変更する。（収納取引テーブル更新）
     * 併せて入金済日付と入金済時刻を設定する。
     *
     * @param object DBコネクション
     * @param array $data リクエストパラメータ
     * @return bool テーブル更新の成否
     */
    public function updateReceiptStatusAndReceiptDatetime($conn,$data){

    	$sql  = "UPDATE payment_transaction ";
    	$sql .= "SET ";
    	$sql .= "payment_status = :payment_status, ";
    	$sql .= "payment_complete_date = :comp_date, ";
    	$sql .= "payment_complete_time = :comp_time, ";
    	$sql .= "modified = now() ";
    	$sql .= "WHERE transaction_id  = :torihiki_id ";

    	$curr =BizAgentDateUtil::getCurrentDateTime();

    	$params = array(
    			':comp_date' => substr($curr, 0, 8),
    			':comp_time' => substr($curr, 8, 6),
    			':payment_status' => BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT,
    			':torihiki_id' => $data[BizAgentConst::DEF_IF_CL_TORIHIKI_ID]
    	);

    // SQL実行
    $result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

    // 実行結果の成否を返す
    return $result;
  }

  /**
   * 収納取引登録
   * @param object DBコネクション
   * @param array 登録データ
   * @return true（成功） false（失敗）
   */
  public function insertPaymentTransaction($conn, $params){


    $sql  = "INSERT ";
    $sql .= "INTO payment_transaction(";
    $sql .= "transaction_id";
    $sql .= ", company_code ";
    $sql .= ", store_code ";
    $sql .= ", terminal_code ";
    $sql .= ", order_inquiry_date ";
    $sql .= ", order_inquiry_time ";
    $sql .= ", service_type ";
    $sql .= ", amount_include_tax ";
    $sql .= ", stamp_flg ";
    $sql .= ", unit_charge ";
    $sql .= ", payment_agency_code ";
    $sql .= ", order_serial ";
    $sql .= ", payment_no ";
    $sql .= ", confirmation_no ";
    $sql .= ", payment_status ";
    $sql .= ", created ";
    $sql .= ", modified ) ";
    $sql .= "VALUES ( ";
    $sql .= ":transaction_id ";
    $sql .= ", :company_code ";
    $sql .= ", :store_code ";
    $sql .= ", :terminal_code ";
    $sql .= ", :order_inquiry_date ";
    $sql .= ", :order_inquiry_time ";
    $sql .= ", :service_type ";
    $sql .= ", :amount_include_tax ";
    $sql .= ", :stamp_flg ";
    $sql .= ", :unit_charge ";
    $sql .= ", :payment_agency_code ";
    $sql .= ", :order_serial ";
    $sql .= ", :payment_no ";
    $sql .= ", :confirmation_no ";
    $sql .= ", :payment_status ";
    $sql .= ", now() ";
    $sql .= ", now() ";
    $sql .= ")";

    $result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }


  /**
   * 確定通知対象取得
   *
   * 条件：
   * 端末ID,入金済、入金日付（稼働日-定数）
   *
   * @param object DBコネクション
   * @param string 最終対象日付 YYYYMMDD
   * @return array 指定した取引状態の収納取引情報（失敗時はfalse）
   */
  public function getFixNotifyDataByStatusReceipt($conn, $before){

    $sql  = "SELECT ";
    $sql .= "transaction_id, ";
    $sql .= "company_code, ";
    $sql .= "store_code, ";
    $sql .= "service_type, ";
    $sql .= "amount_include_tax, ";
    $sql .= "stamp_flg, ";
    $sql .= "payment_agency_code, ";
    $sql .= "order_serial, ";
    $sql .= "unit_charge, ";
    $sql .= "payment_no, ";
    $sql .= "confirmation_no ";
    $sql .= "FROM payment_transaction ";
    $sql .= "WHERE terminal_code  = :terminal_id ";
    $sql .= "AND payment_status = :payment_status ";
   	$sql .= "AND payment_complete_date < :before ";
    $sql .= "ORDER BY payment_complete_date, payment_complete_time asc ";

    $params = array(
    		':terminal_id' => $this->terminal_id,
    		':payment_status' => BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT,
    		':before' => $before
    );

    $result = BizPayDBCommon::selectAllQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * 精算情報対象取得
   *
   * 条件：
   * 端末ID,入金済、前回取引ID以降
   *
   * @param object DBコネクション
   * @param string 対象開始日付 YYYYMMDD （空文字も有）
   * @param string 対象開始時刻 HHmmss   （空文字も有）
   * @param string 対象外の取引ID        （前回の取引IDが無い場合は空文字）
   * @return array 指定した取引状態の収納取引情報（失敗時はfalse）
   */
  /*
  public function getPayOffReportDataByStatusReceipt($conn, $startDate, $startTime, $transactionId){

  	$sql  = "SELECT ";
  	$sql .= "transaction_id, ";
  	$sql .= "company_code, ";
  	$sql .= "store_code, ";
  	$sql .= "service_type, ";
  	$sql .= "amount_include_tax, ";
  	$sql .= "stamp_flg, ";
  	$sql .= "payment_agency_code, ";
  	$sql .= "order_serial, ";
  	$sql .= "created ";
  	$sql .= "FROM payment_transaction ";
  	$sql .= "WHERE terminal_code  = :terminal_id ";
  	$sql .= "AND payment_status = :payment_status ";

  	if (empty($startDate)) {

  		$params = array(
  				':terminal_id' => $this->terminal_id,
  				':payment_status' => BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT
   		);
  	} else {
  		$sql .= "AND transaction_id <> :id ";
  		$sql .= "AND ((payment_complete_date = :startDate ";
  		$sql .= "AND payment_complete_time > :startTime) ";
  		$sql .= "OR ";
  		$sql .= " (payment_complete_date > :startDate)) ";

  		$params = array(
  				':id' => $transactionId,
  				':terminal_id' => $this->terminal_id,
  				':payment_status' => BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT,
   				':startDate' => $startDate,
  				':startTime' => $startTime
  		);
  	}

  	$sql .= "ORDER BY payment_complete_date, payment_complete_time asc ";

  	$result = BizPayDBCommon::selectAllQuery($conn, $sql, $params, $this->terminal_id);

  	return $result;
  }
  */

  /**
   * 精算情報対象取得
   *
   * 条件：
   * 端末ID,入金済、未精算
   *
   * @param object DBコネクション
   * @return array 指定した取引状態の収納取引情報（失敗時はfalse）
   */
  public function getPayOffReportDataByStatusReceipt($conn){

  	$sql  = "SELECT ";
  	$sql .= "transaction_id, ";
  	$sql .= "company_code, ";
  	$sql .= "store_code, ";
  	$sql .= "service_type, ";
  	$sql .= "amount_include_tax, ";
  	$sql .= "stamp_flg, ";
  	$sql .= "payment_agency_code, ";
  	$sql .= "order_serial, ";
  	$sql .= "created ";
  	$sql .= "FROM payment_transaction ";
  	$sql .= "WHERE terminal_code  = :terminal_id ";
  	$sql .= "AND payment_status = :payment_status ";
  	$sql .= "AND payoff_flg <> '1'";
  	$sql .= "ORDER BY payment_complete_date, payment_complete_time asc ";

  	$params = array(
  				':terminal_id' => $this->terminal_id,
  				':payment_status' => BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT
  			);

  	$result = BizPayDBCommon::selectAllQuery($conn, $sql, $params, $this->terminal_id);

  	return $result;
  }

  /**
   * 未精算を精算済に変更する。（収納取引テーブル更新）
   * @param object DBコネクション
   * @return bool テーブル更新の成否
   */
  public function updatePaymentForPayoffFlgOn($conn, $id){

  	$sql  = "UPDATE payment_transaction ";
  	$sql .= "SET ";
  	$sql .= "payoff_flg = '1', ";
  	$sql .= "modified = now() ";
  	$sql .= "WHERE transaction_id  = :torihiki_id ";

  	$params = array(
  			':torihiki_id' => $id
  	);

  	// SQL実行
  	$result = BatchDBCommon::executeQuery($conn, $sql, $params);

  	// 実行結果の成否を返す
  	return $result;
  }

  /**
   * 収納取引情報取得/レシート情報/用紙情報（外部結合）
   *  (by 現在の端末ID and 収納状態=入金済 and 登録日時=本日)
   *
   * @param object DBコネクション
   * @return array 取得情報（失敗時はfalse）
   */
  public function getReceiptReprint($conn) {

    $sql  = "SELECT ";
    $sql  .= "p.transaction_id as transactionid";
    $sql  .= ", p.service_type as servicetype";
    $sql  .= ", to_char(p.amount_include_tax, 'FM999,999,999') as amount ";
    $sql  .= ", p.payment_agency_code as agentCode";
    $sql  .= ", p.order_serial as orderserial";
    $sql  .= ", p.payment_no as paymentno";
    $sql  .= ", p.confirmation_no as confirmno";
    $sql  .= ", to_char(p.created, 'YYYY/MM/DD HH24/MI') as regdatetime ";
    $sql  .= ", r.tenant_name as tenantname";
    $sql  .= ", r.goods_name as goodsname";
    $sql  .= ", r.paper_count as papercount";
    $sql  .= ", r.receipt_print_times as receiptprinttimes";
    $sql  .= ", f.print_times as formprinttimes ";
    $sql  .= "FROM payment_transaction p ";
    $sql  .=             "left join receipts r on p.transaction_id = r.transaction_id ";
    $sql  .=             "left join forms f    on p.transaction_id = f.transaction_id ";
    $sql  .= "WHERE  terminal_code  = :terminal_id ";
    $sql  .= "AND payment_status = :payment_status ";
    $sql  .= "AND to_char(current_timestamp, 'yyyy/mm/dd') = to_char(p.created, 'yyyy/mm/dd') ";
    $sql  .= "AND p.service_type = '0' ";
    $sql  .= "order by p.created ";


    $params = array(
        ':terminal_id' => $this->terminal_id,
        ':payment_status' => BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT
    );

    $result = BizPayDBCommon::selectAllQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }
  /**
   * 取引状態を変更する。（収納取引テーブル更新）
   * @param object DBコネクション
   * @param array $data リクエストパラメータ
   * @param string $payment_status 設定するステータス
   * @return bool テーブル更新の成否
   */
  public function updatePaymentStatusBatch($conn,$id,$payment_status){

  	$sql  = "UPDATE payment_transaction ";
  	$sql .= "SET ";
  	$sql .= "payment_status = :payment_status, ";
  	$sql .= "modified = now() ";
  	$sql .= "WHERE transaction_id  = :torihiki_id ";

  	$params = array(
  			':payment_status' => $payment_status,
  			':torihiki_id' => $id
  	);

  	// SQL実行
  	$result = BatchDBCommon::executeQuery($conn, $sql, $params);

  	// 実行結果の成否を返す
  	return $result;
  }



  /**
   * 確定通知対象取得
   *
   * 条件：
   * 端末ID,入金済、入金日付（稼働日-定数）
   *
   * @param object DBコネクション
   * @param string タイプ 1:入金キャンセル   2:照会取消
   * @param string 前の日時(YYYYMMDDHHmmss)
   * @return array 検索結果   false 無
   */
  public function getDataByStatusBatch($conn, $type, $before) {

  	$beforeDate = substr($before, 0, 8);
  	$beforeTime = substr($before, 8, 6);

  	$sql  = "SELECT ";
  	$sql .= "transaction_id, ";
  	$sql .= "company_code, ";
  	$sql .= "store_code, ";
  	$sql .= "service_type, ";
  	$sql .= "terminal_code, ";
  	$sql .= "amount_include_tax, ";
  	$sql .= "stamp_flg, ";
  	$sql .= "payment_agency_code, ";
  	$sql .= "order_serial, ";
  	$sql .= "unit_charge, ";
  	$sql .= "payment_no, ";
  	$sql .= "confirmation_no ";
  	$sql .= "FROM payment_transaction ";
  	$sql .= "WHERE ";
  	if ($type == 1) {
  		$sql .= "payment_status IN ('2', '3') ";
  	} else {
  		$sql .= "payment_status = '1' ";
  	}
  	$sql .= "AND (order_inquiry_date < :beforeD ";
  	$sql .= "OR   (order_inquiry_date = :beforeD AND order_inquiry_time < :beforeT )) ";
  	$sql .= "ORDER BY order_inquiry_date, order_inquiry_time ";

  	$params = array(
  			':beforeD' => $beforeDate,
  			':beforeT' => $beforeTime
  	);

  	$result = BatchDBCommon::selectAllQuery($conn, $sql, $params);

  	return $result;
  }
}
