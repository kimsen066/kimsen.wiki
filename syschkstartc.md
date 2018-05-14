<?php
/**
 * BizPayPayOffController class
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
use App\Utils\BizAgentConst;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentXmlUtil;
use App\Model\BizPayRequestXml;
use App\Model\BizPaySyschkStart;
use Cake\Core\Exception\Exception;
use Cake\Core\Configure;
use Cake\Log\Log;
use Cake\I18n\I18n;

/**
 * 店舗端末接続登録
 *
 */
class BizPaySyschkStartController extends AppController {
  
  /**
   * 応答を表示
   */
  public function index() {
    
    $data = $this->request->query;
  
    // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);
  
    // モデルクラス生成
    $bizPaySyschkStart = new BizPaySyschkStart($data);
  
    // 実際の処理を実行
    $res = $bizPaySyschkStart->viewServiceType($data);
    
    if ($res === false) {
      $this->response->statusCode(500);
      print 'Internal Server Error';
    } else {
      // 応答を返却
      print $res;
    }
  }
  
}