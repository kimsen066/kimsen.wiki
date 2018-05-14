<?php
/**
 * BizShopInfoMapSelectConst class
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
 * QRCODE定数定義
 *
 * 使用方法:
 *      宣言: use App\Utils\BizShopInfoMapSelectConst
 *
 *      使用: BizAgentConst::DEF_IF_CL_AREA_NAME
 */
class BizShopInfoMapSelectConst {

  /*
   * インターフェース項目の定義
   */
  const DEF_IF_CL_AREA_NAME = "area";
  const DEF_IF_CL_COMPANY_ID = "company_id";

  /*
   * 戻り値パラメータ
   *
   */

  const DEF_RESULT_OK            = '0000';
  const DEF_RESULT_NG            = 'E999';

  const DEF_RESULT_DB_CHAIN               = 'chain_name';
  const DEF_RESULT_DB_SHOP                = 'print_store_name';
  const DEF_RESULT_DB_ADDRESS             = 'address';
  const DEF_RESULT_DB_TEL                 = 'tel';
  const DEF_RESULT_DB_OPENCLOSE           = 'business_hours';
  const DEF_RESULT_DB_CLOSINGDAY          = 'regular_closing_day';
  const DEF_RESULT_DB_LONGITUDE           = 'longitude';
  const DEF_RESULT_DB_LATITUDE            = 'latitude';
  const DEF_RESULT_DB_MAKERFILENAME       = 'map_marker_file_name';
  const DEF_RESULT_DB_MAPREMARKS          = 'map_remarks';



}
