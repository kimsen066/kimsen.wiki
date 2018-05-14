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
use App\Model\BizPayPayOffReport;
use Cake\Core\Exception\Exception;
use Cake\Core\Configure;
use Cake\Log\Log;
use Cake\I18n\I18n;

/**
 * 清算情報出力処理
 *
 *
 */
class BizPayPayOffReportController extends AppController {

  /**
   * 初期状態の画面を表示
   */
  public function index() {

    $data = $this->request->data;

    BizAgentLogUtil::logDebug(print_r($data,true),"");

    // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    // モデルクラス生成
    $PayOffReport = new BizPayPayOffReport($data);

    // バリデーションチェック処理
    $ret = $PayOffReport->initCheck($data);
    if (!$ret) {
    	header("HTTP/1.1 403 Access Deny") ;
    	print 'Access Deny';
    	exit;
    }

    // 清算票のデータを取得
    $res = $PayOffReport->makeReport($data);

    // 確定通知を行う。
    $PayOffReport->fixNotifyToPPL($data);

    // 応答を返却
    print $res;

  }

}