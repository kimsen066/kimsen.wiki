<?php
/**
 * BizPayCommonQREncode class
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
use Cake\Log\Log;
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\QRCodeConst;
use App\Utils\QRCode;
use Imagick;
use App\Utils\App\Utils;
use Cake\Core\Exception\Exception;

/**
 * QRコード生成クラス
 * 
 *
 */
class BizPayCommonQREncode extends BizAgentModel {
  
  /**
   * QRコード生成メソッド
   * @param array $data リクエストパラメータ
   * @return Ambigous <object, NULL, \Imagick>
   */
  public function qrEncode($data){
    $barcode_key = QRCodeConst::DEF_IF_CL_QRTEXT_NAME;
    
    // 処理開始
    BizAgentLogUtil::logInfo("start BizPayCommonQREncode.qrEncode",$this->terminal_id);
    BizAgentLogUtil::logDebug("Params :".BizAgentStringUtil::AssociateArrayToString($data), $this->terminal_id);
    
    // QRコード作成
    BizAgentLogUtil::logDebug("start create QRCode", $this->terminal_id);
    $qrcode = new QRCode();
    $imagick = null;
    try {
      if (!isset($data[$barcode_key])) {
        throw new Exception(__d('qrcode','NO_QRTEXT_PARAM'));
      }
      $qrcode_text = $data[$barcode_key];
      $imagick = $qrcode->createQR($qrcode_text);
      if (is_null($imagick)) {
        throw new Exception(__d('qrcode','IMAGE_QRCODE_ERROR'));
      }
    } catch (Exception $e) {
      BizAgentLogUtil::logError($e->getMessage(), $this->terminal_id);
      BizAgentLogUtil::logError($e->getTraceAsString(), $this->terminal_id);
      return null;
    }
    BizAgentLogUtil::logDebug("end create QRCode", $this->terminal_id);
    
    // 処理終了
    BizAgentLogUtil::logInfo("end BizPayCommonQREncode.qrEncode", $this->terminal_id);
    return $imagick;
  }
}



