<?php
/**
 * BizPayCommonQREncodeController class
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
namespace App\Controller;

use App\Controller\AppController;
use App\Model\BizPayCommonQREncode;
use App\Utils\BizAgentStringUtil;
use Cake\Core\Exception\Exception;
use Cake\Core\Configure;
use Cake\Log\Log;
use App\Utils\BizAgentLogUtil;
use Cake\I18n\I18n;
use Cake\Network\Exception\NotFoundException;
use Imagick;


class BizPayCommonQREncodeController extends AppController {
  public function qrcode() {
    // POSTデータ取得
    //$data = $this->request->data;

    // POSTおよびGETメソッドでもデータを取得
    $data = '';
    if ($this->request->is('post')) {
    	$data = $this->request->data;
    } else if ($this->request->is('get')) { // get
    	$data = $this->request->query;
    } else {
    	header("HTTP/1.1 500 Internal Server Error") ;
    	print 'Internal Server Error';
    	exit;
    }

    // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    try {
      // モデルクラス生成
      $bizPayCommonQREncode = new BizPayCommonQREncode();

      // 表示処理実行
      $imagick = $bizPayCommonQREncode->qrEncode($data);
      if (is_null($imagick)) {
        // エラー処理
        throw new Exception(__d('qrcode','IMAGE_QRCODE_ERROR'));
      }
      header("Content-Type: image/bmp");
      echo $imagick;
    } catch (Exception $e) {
      BizAgentLogUtil::logError('error BizPayCommonQREncodeController', $this->terminal_id);
      BizAgentLogUtil::logError($e->getMessage(),$this->terminal_id);
      BizAgentLogUtil::logError($e->getTraceAsString(),$this->terminal_id);
      // エラー発生時はサーバエラーを返す。
      header("HTTP/1.1 500 Internal Server Error") ;
      print 'Internal Server Error';
      exit;
    }
  }
}
