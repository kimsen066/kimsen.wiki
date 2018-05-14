<?php
/**
 * BizAgentConst class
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
 *      宣言: use App\Utils\QRCodeConst
 *
 *      使用: BizAgentConst::DEF_IF_CL_QRTEXT_NAME
 */
class QRCodeConst {

  /*
   * インターフェース項目の定義
   */
  const DEF_IF_CL_QRTEXT_NAME = "barcode";
  
  /*
   * QRコード生成用パラメータ
   * 
   */
  
  const DEF_QRCODE_VERSION       = 11;
  const DEF_QRCODE_MODULE_SIZE   = 3;
  const DEF_QRCODE_ERROR_COLLECT = 'M';
  
  const DEF_QRCODE_DISPLAY       = 'return';
  const DEF_QRCODE_ROW_IMG       = 'png';
  const DEF_QRCODE_IMG_FORMAT    = 'bmp3';
  
}
