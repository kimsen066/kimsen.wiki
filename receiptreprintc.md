<?php
/**
 * BizPayReceiptReprintController class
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
use App\Utils\BizAgentStringUtil;
use Cake\Core\Exception\Exception;
use Cake\Core\Configure;
use Cake\Log\Log;
use App\Model\BizPayRequestXml;
use App\Model\BizPayReceiptOrderPrint;
use App\Model\BizPayReceiptReprintList;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentXmlUtil;
use App\Utils\App\Utils;

/**
 * 受領証再印刷【Reprint】   app.Controller.BizPayReceiptReprintController
 *
 *
 * @copyright
 * @package       app.Controller
 * @license       http://www.opensource.org/licenses/mit-license.php MIT License
 */
class BizPayReceiptReprintController extends AppController {

  /**
   * 注文情報一覧（再印刷用）画面を表示
   *
   * method : GET
   *
   * @param  端末ID
   * @return 注文情報一覧画面（再印刷）
   *
   */
  public function index() {

  	// GET要求の受取
    $data = $this->request->query;
    if (!isset($data)) {
    	$data = $this->request->data;
    }

     // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

  	// 再印刷対象を取得
   	$bizPayReceiptReprintList = new BizPayReceiptReprintList($data);
   	$res = $bizPayReceiptReprintList->getReceiptReprintList($data);

    // 埋め込みデータを設定
    $this->set('res',$res);

    // 応答編集/返却を依頼
    $this->render($this->checkSystemError($res, '/BizAgent/BizPayReceiptReprint/index'));


  }

  /**
   * 再印刷出力処理(Ajax)
   *
   * 指定された注文情報について、領収書印刷用のデータを返却する。
   *
   *
   * @throws none
   * @param none
   * @return void
   */
  public function receiptOrderPrint(){

  	$this->autoRender = false;
  	$this->viewBuilder()->autoLayout(false);

  	// 要求受取(XML形式データ)
  	$data = file_get_contents("php://input");

  	// 要求データ形式をチェックし連想配列で受け取る。
  	$bizPayRequestXml = new  BizPayRequestXml();
  	$retXml = $bizPayRequestXml->getRequestData($data);
  	if ($retXml === false) {
  		$res = $this->printErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_INVALID_XML_REQUEST'));
  		print $res;
  		return;
  	}

  	// モデルクラス生成
  	$bizPayReceiptOrderPrint = new BizPayReceiptOrderPrint($retXml);

  	// 領収書印刷用データを返却する。
  	$res = $bizPayReceiptOrderPrint->receiptOrderPrint($retXml);

  	// 応答を返却
  	print $res;
  }
  /**
   *
   * @param array 応答データ
   * @param string 正常時に使用するviewテンプレート
   * @return string
   */
  private function checkSystemError($res, $normalTemplate) {
  	if (!isset($res[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_IF_CL_SYSTEM_ERROR])) {
  		return $normalTemplate;
  	} else {
  		return '/BizAgent/error/systemerror';
  	}
  }
}