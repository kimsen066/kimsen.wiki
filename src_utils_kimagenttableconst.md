<?php
/**
 * BizAgentTableConst class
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

/**
 * 定数定義
 *
 * 使用方法:
 *      宣言: use App\Utils\BizAgentTableConst
 *
 *      使用: BizAgentTableConst::DEF_IF_CL_TERMINAL_ID
 */
class BizAgentTableConst {

  /**
   * 共通
   */
  const DEF_COLUMN_ORDER_SERIAL = "order_serial";
  const DEF_COLUMN_COUNT = "count";

  /**
   * レシート（receipts）テーブル
   */
  const DEF_RECEIPTS_COLUMN_CHAIN_NAME = "chain_name";
  const DEF_RECEIPTS_COLUMN_STORE_NAME = "store_name";
  const DEF_RECEIPTS_COLUMN_STORE_TEL = "store_tel";
  const DEF_RECEIPTS_COLUMN_SERVICE_TYPE_NAME = "service_type_name";
  const DEF_RECEIPTS_COLUMN_VERTICAL_FLG = "vertical_flg";
  const DEF_RECEIPTS_COLUMN_TENANT_CUSTOMER = "tenant_customer";
  const DEF_RECEIPTS_COLUMN_TENANT_NAME = "tenant_name";
  const DEF_RECEIPTS_COLUMN_GOODS_NAME = "goods_name";
  const DEF_RECEIPTS_COLUMN_TOTAL_AMOUNT = "total_amount";
  const DEF_RECEIPTS_COLUMN_RECEIPT_AMOUNT = "receipt_amount";
  const DEF_RECEIPTS_COLUMN_REQUEST_DATETIME = "request_datetime";
  const DEF_RECEIPTS_COLUMN_LIMIT_DATETIME = "limit_datetime";
  const DEF_RECEIPTS_COLUMN_TICKET_BARCODE = "ticket_barcode";
  const DEF_RECEIPTS_COLUMN_PAPER_COUNT = "paper_count";
  const DEF_RECEIPTS_COLUMN_PAYMENT_AGENCY = "payment_agency";
  const DEF_RECEIPTS_COLUMN_TITLE = "title";
  const DEF_RECEIPTS_COLUMN_SCRIPT01 = "script01";
  const DEF_RECEIPTS_COLUMN_SCRIPT02 = "script02";
  const DEF_RECEIPTS_COLUMN_SCRIPT03 = "script03";
  const DEF_RECEIPTS_COLUMN_SCRIPT04 = "script04";
  const DEF_RECEIPTS_COLUMN_SCRIPT05 = "script05";
  const DEF_RECEIPTS_COLUMN_SCRIPT06 = "script06";
  const DEF_RECEIPTS_COLUMN_SCRIPT07 = "script07";
  const DEF_RECEIPTS_COLUMN_SCRIPT08 = "script08";
  const DEF_RECEIPTS_COLUMN_SCRIPT09 = "script09";
  const DEF_RECEIPTS_COLUMN_SCRIPT10 = "script10";
  const DEF_RECEIPTS_COLUMN_SCRIPT11 = "script11";
  const DEF_RECEIPTS_COLUMN_SCRIPT12 = "script12";
  const DEF_RECEIPTS_COLUMN_SCRIPT13 = "script13";
  const DEF_RECEIPTS_COLUMN_SCRIPT14 = "script14";
  const DEF_RECEIPTS_COLUMN_SCRIPT15 = "script15";
  const DEF_RECEIPTS_COLUMN_SCRIPT16 = "script16";
  const DEF_RECEIPTS_COLUMN_SCRIPT17 = "script17";
  const DEF_RECEIPTS_COLUMN_SCRIPT18 = "script18";
  const DEF_RECEIPTS_COLUMN_SCRIPT19 = "script19";
  const DEF_RECEIPTS_COLUMN_SCRIPT20 = "script20";
  const DEF_RECEIPTS_COLUMN_SCRIPT21 = "script21";
  const DEF_RECEIPTS_COLUMN_SCRIPT22 = "script22";
  const DEF_RECEIPTS_COLUMN_SCRIPT23 = "script23";
  const DEF_RECEIPTS_COLUMN_SCRIPT24 = "script24";
  const DEF_RECEIPTS_COLUMN_SCRIPT25 = "script25";
  const DEF_RECEIPTS_COLUMN_SCRIPT26 = "script26";
  const DEF_RECEIPTS_COLUMN_SCRIPT27 = "script27";
  const DEF_RECEIPTS_COLUMN_SCRIPT28 = "script28";
  const DEF_RECEIPTS_COLUMN_SCRIPT29 = "script29";
  const DEF_RECEIPTS_COLUMN_TICKET_PRINT_DATETIME = "ticket_print_datetime";
  const DEF_RECEIPTS_COLUMN_TICKET_PRINT_STATUS = "ticket_print_status";
  const DEF_RECEIPTS_COLUMN_TICKET_PRINT_TIMES = "ticket_print_times";
  const DEF_RECEIPTS_COLUMN_RECEIPT_PRINT_DATETIME = "receipt_print_datetime";
  const DEF_RECEIPTS_COLUMN_RECEIPT_PRINT_STATUS = "receipt_print_status";
  const DEF_RECEIPTS_COLUMN_RECEIPT_PRINT_TIMES = "receipt_print_times";

  /**
   * 用紙（forms）テーブル
   */
  const DEF_FORMS_COLUMN_SCRIPT_XML = "script_xml";
  const DEF_FORMS_COLUMN_PRINT_DATETIME = "print_datetime";
  const DEF_FORMS_COLUMN_PRINT_STATUS = "print_status";
  const DEF_FORMS_COLUMN_PRINT_TIMES = "print_times";

  /**
   * 収納取引（payment_transaction）テーブル
   */
  const DEF_PAY_TRAN_TRANSACTION_ID = "transaction_id";
  const DEF_PAY_TRAN_COMPANY_CODE = "company_code";
  const DEF_PAY_TRAN_STORE_CODE = "store_code";
  const DEF_PAY_TRAN_TERMINAL_CODE = "terminal_code";
  const DEF_PAY_TRAN_SERVICE_TYPE = "service_type";
  const DEF_PAY_TRAN_AMOUNT_INCLUDE_TAX = "amount_include_tax";
  const DEF_PAY_TRAN_STAMP_FLG = "stamp_flg";
  const DEF_PAY_TRAN_PAYMENT_AGENCY_CODE = "payment_agency_code";
  const DEF_PAY_TRAN_ORDER_SERIAL = "order_serial";
  const DEF_PAY_TRAN_PAYMENT_NO = "payment_no";
  const DEF_PAY_TRAN_CONFIRMATION_NO = "confirmation_no";
  const DEF_PAY_TRAN_PAYMENT_STATUS = "payment_status";
  const DEF_PAY_TRAN_CREATED = "created";
  const DEF_PAY_TRAN_UNIT_CHARGE = "unit_charge";
  const DEF_PAY_TRAN_COMP_DATE = 'payment_complete_date';
  const DEF_PAY_TRAN_COMP_TIME = 'payment_complete_time';

  /**
   * 会社/店舗情報用
   *
   * TerminalInfo.getCompanyAndStoreByTerminalID()のカラム名で使用
   *
   * @param unknown $conn
   */
  const DEF_TERMINAL_STORE_ID = "store_id";
  const DEF_TERMINAL_PRINT_STORE_NAME = "print_store_name";
  const DEF_TERMINAL_STORE_TEL = "store_tel";
  const DEF_TERMINAL_INSTORE_CODE = "instore_code";
  const DEF_TERMINAL_INSTORE_CODE_COUNTRY = "instore_code_country";
  const DEF_TERMINAL_INSTORE_CODE_DEPARTMENT = "instore_code_department";
  const DEF_TERMINAL_INSTORE_PRINT_FLAG = 'instore_code_print_flg';
  const DEF_TERMINAL_STORE_CAHIN_NAME = "store_chain_name";
  const DEF_TERMINAL_COMPANY_ID = "company_id";
  const DEF_TERMINAL_COMPANY_NAME = "company_name";
  const DEF_TERMINAL_TYPE_FLAG = "type_flag";

  const DEF_TERMINAL_SLIP_TYPE    = "slip_type";
  const DEF_TERMINAL_NUM_TYPE     = "num_type";
  const DEF_TERMINAL_PREPAID_TYPE = "prepaid_type";


  /**
   * 汎用コードマスタ（general_codes）テーブル
   */
  const DEF_GENERAL_CODE_NAME = "name";
  const DEF_GENERAL_CODE_ITEM1 = "character_item1";
  const DEF_GENERAL_CODE_ITEM2 = "character_item2";
  const DEF_GENERAL_CODE_ITEM3 = "character_item3";
  const DEF_GENERAL_CODE_ITEM4 = "character_item4";
  const DEF_GENERAL_CODE_ITEM5 = "character_item5";
  const DEF_GENERAL_CODE_ITEM6 = "character_item6";
  const DEF_GENERAL_CODE_ITEM7 = "character_item7";
  const DEF_GENERAL_CODE_ITEM8 = "character_item8";
  const DEF_GENERAL_CODE_ITEM9 = "character_item9";
  const DEF_GENERAL_CODE_ITEM10 = "character_item10";

  /**
   * 手数料単価表（unit_charge_schedules）テーブル
   */
  const DEF_UNIT_CHARGE_SCHEDULES_ID = "id";
  const DEF_UNIT_CHARGE_SCHEDULES_COMPANY_ID = "company_id";
  const DEF_UNIT_CHARGE_SCHEDULES_UNIT_CHARGE = "unit_charge";



}
