<?php
/**
 * QRCode class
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

use Exception;
use Image_QRCode;
use Image_QRCode_Exception;
use Imagick;

/**
 * QRコード関連クラス
 * @author takabayashi
 *
 */
class QRCode {
  /**
   * QRコードを作成する。
   * @param string $qrcode_text QRコードに埋め込むテキスト
   * @return object QRコード画像ストリーム（Imagickオブジェクト）
   */
  public function createQR($qrcode_text) {
    require_once("Image/QRCode.php");
    // QRコードのバージョン
    $qr_version = QRCodeConst::DEF_QRCODE_VERSION;
    // QRコードのモジュール幅
    $module_size = QRCodeConst::DEF_QRCODE_MODULE_SIZE;
    // QRコードの誤り訂正レベル
    $error_correct = QRCodeConst::DEF_QRCODE_ERROR_COLLECT;
    // QRコードに含めるテキスト
    $text = $qrcode_text;

    // QRコード作成処理
    $qr = new Image_QRCode(array('version' => $qr_version));
    $options = array(
        'image_type' => QRCodeConst::DEF_QRCODE_ROW_IMG,
        'module_size' => $module_size,
        'error_correct' => $error_correct,
        'output_type' => QRCodeConst::DEF_QRCODE_DISPLAY
    );
    try {
      $gd = $qr->makeCode($text, $options);
    } catch (Image_QRCode_Exception $e) {
      // QRコード作成失敗時はエラーログを出力しNULLを返す
      BizAgentLogUtil::logDebug('error Image_QRCode.makeCode', '');
      BizAgentLogUtil::logDebug($e->getMessage(), '');
      BizAgentLogUtil::logDebug($e->getTraceAsString(), '');
      return null;
    }

    // PNG画像をストリームで取得する。
    ob_start();
    imagepng($gd);
    $img_buf = ob_get_contents();
    ob_end_clean();

    // 取得したPNG画像をモノクロBMPに変換する。
    $imagick = new Imagick();
    $imagick->readImageBlob($img_buf);
    $imagick->setimagetype(Imagick::IMGTYPE_GRAYSCALE);
    $imagick->posterizeimage(2, false);
    $imagick->setImageFormat(QRCodeConst::DEF_QRCODE_IMG_FORMAT);

    // モノクロBMPを返す。
    return $imagick;
  }
}