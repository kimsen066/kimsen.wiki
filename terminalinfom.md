<?php
/**
 * TerminalInfo class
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
class TerminalInfo extends BizAgentModel{
  /**
   * 端末情報取得
   * @param object DBへの接続
   * @return 指定した端末IDの端末情報
   */
  public function getTerminalByTerminalID($conn){

    $sql  = "SELECT terminal_type, ";
    $sql .= "terminal_serial_no, ";
    $sql .= "reader_type, ";
    $sql .= "reader_serial_no, ";
    $sql .= "ip_address, ";
    $sql .= "subnet_mask, ";
    $sql .= "default_gateway, ";
    $sql .= "priority_dns_server, ";
    $sql .= "substitute_dns_server, ";
    $sql .= "proxy_address, ";
    $sql .= "port, ";
    $sql .= "store_id, ";
    $sql .= "setting_date, ";
    $sql .= "remarks ";
    $sql .= "FROM terminals ";
    $sql .= "WHERE id = :id ";
    $sql .= "AND delete_flg = false ";

    $params = array(
        ':id' => $this->terminal_id
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * 端末IDに関連した店舗と会社情報を取得
   * @param object DBコネクション
   * @return 取得情報
   */
  public function getCompanyAndStoreByTerminalID($conn){

    $sql  = "SELECT S.id as store_id, ";
    $sql .= "       S.print_store_name as print_store_name, ";
    $sql .= "       S.tel as store_tel, ";
    $sql .= "       (T.instore_code_country || T.instore_code_department) as instore_code, ";
    $sql .= "       T.instore_code_print_flg as instore_code_print_flg, ";
    $sql .= "       T.instore_code_country as instore_code_country, ";
    $sql .= "       T.instore_code_department as instore_code_department, ";
    // 端末タイプにより、用紙の縦横のディフォルト値を設定する。(0:横 1:縦)
    $sql .= "       T.terminal_type, ";
    $sql .= "       CASE WHEN T.terminal_type = 'MP-80' THEN '0' ";
    $sql .= "            ELSE '1' ";
    $sql .= "		END as type_flag,";
    $sql .= "       S.chain_name as store_chain_name,";
    $sql .= "       C.id as company_id, ";
    $sql .= "       C.name as company_name ";
    $sql .= "FROM terminals T, stores S, companies C ";
    $sql .= "WHERE T.id = :code ";
    $sql .= "AND T.store_id = S.id ";
    $sql .= "AND S.company_id = C.id ";

    $params = array(
        ':code' => $this->terminal_id
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

  /**
   * 機能情報取得
   * @param object DBへの接続
   * @return 指定した端末IDの端末情報
   */
  public function getServiceInfo($conn){

    $sql  = "SELECT T.store_id, ";
    $sql .= "T.slip_payment_flg, ";
    $sql .= "T.slip_payment_start_date, ";
    $sql .= "T.slip_payment_end_date, ";
    $sql .= "T.number_payment_flg, ";
    $sql .= "T.number_payment_start_date, ";
    $sql .= "T.number_payment_end_date, ";
    $sql .= "T.prepaid_id_sales_flg, ";
    $sql .= "T.prepaid_id_sales_start_date, ";
    $sql .= "T.prepaid_id_sales_end_date, ";
    $sql .= "(T.slip_payment_flg = true and T.slip_payment_start_date <= current_date and (T.slip_payment_end_date IS NULL or current_date <= T.slip_payment_end_date)) as slip_type, ";
    $sql .= "(T.number_payment_flg = true and T.number_payment_start_date <= current_date and (T.number_payment_end_date IS NULL or current_date <= T.number_payment_end_date)) as num_type, ";
    $sql .= "(T.prepaid_id_sales_flg = true and T.prepaid_id_sales_start_date <= current_date and  (T.prepaid_id_sales_end_date IS NULL or current_date <= T.prepaid_id_sales_end_date)) as prepaid_type ";
    $sql .= "FROM terminals T INNER JOIN stores S ON T.store_id = S.id ";
    $sql .= "                 INNER JOIN companies C ON S.company_id = C.id ";
    $sql .= "WHERE T.id = :id ";
    $sql .= "AND T.delete_flg = false ";
    $sql .= "AND S.delete_flg = false ";
    $sql .= "AND C.delete_flg = false ";

    $params = array(
        ':id' => $this->terminal_id
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }


}
