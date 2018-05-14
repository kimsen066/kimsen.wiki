トランザクション不整合について現在Ministop側で調査をしていただいておりますが、Repostの実装は必須かと思われます。
金曜日に中間報告を受け、ネットワークエラーの可能性が高いとのことでした。
現在トランザクション不整合発生確率が7%前後まで到達しています。

現状、Select Biller Itemsを事前に呼ぶ必要がありますが、
やはり正式な目的でのメソッドを準備しておくべきかと思いますので
GetPartnerRefNoのようなメソッドの準備をご検討いただけないでしょうか。

もし対応が可能でしたら対応期間の見積もりをお願いできないでしょうか。
どうぞよろしくお願いいたします。
<?php
/**
 * BizPayPPLOrderController class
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
use App\Model\BizPayInitDisplay;
use App\Model\BizPayOrderInquiry;
use App\Model\BizPayOrderCancel;
use App\Model\BizPayRequestXml;
use App\Model\BizPayOrderPrint;
use App\Model\BizPayCashRegist;
use App\Model\BizPayPrintCompleted;
use Cake\Core\Exception\Exception;
use Cake\Core\Configure;
use Cake\Log\Log;
use Cake\I18n\I18n;
/**
 * PPL支払番号入力画面表示Controller    app.Controller.BizPayPPLOrderController
 *
 *
 * @copyright
 * @package       app.Controller
 * @license       http://www.opensource.org/licenses/mit-license.php MIT License
 */
class BizPayPPLOrderController extends AppController {

  /**
   * 初期状態の画面を表示
   */
  public function index() {

    $data = $this->request->query;
     // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    // モデルクラス生成
    $bizPayInitDisplay = new BizPayInitDisplay($data);

    // 表示処理実行
    $res = $bizPayInitDisplay->initDisplay($data, BizAgentConst::DEF_IF_SYORI_KBN_RECEIVING_AGENT);

    // 埋め込みデータを設定
    $this->set('res',$res);
    // 応答編集/返却を依頼
    $this->render($this->checkSystemError($res, '/BizAgent/BizPayPPLOrder/index'));

  }

  /**
   * PPL注文照会
   *
   * 入力された番号1と番号2の注文情報を取得し受付票印刷画面を表示する。
   *
   * method : POST
   *
   * @param 端末ID,注文照会日時,サービス識別,番号1,番号2
   * @return 受付票印刷画面
   *
   */
  public function pplOrderInquiry() {

    // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    // モデルクラス生成
    $bizPayOrderInquiry = new BizPayOrderInquiry($this->request->data);

    // 支払番号問い合わせ処理実行
    $res = $bizPayOrderInquiry->orderInquiry($this->request->data);

    // 埋め込みデータを設定
    $this->set('res',$res);

    // 返却を依頼
    $ret = $res[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_INTERNAL_RET_CODE];
    $syserror = $res[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_IF_CL_FATAL_ERROR];

    if ($ret === BizAgentConst::DEF_INTERNAL_RET_CODE_OK) {
      $this->render('/BizAgent/BizPayPPLOrder/displayresult');
    } else {
    	if ($syserror == 0) {
      		$this->render($this->checkSystemError($res, '/BizAgent/BizPayPPLOrder/index'));
    	} else {
    		$this->systemErrorNotify = $res;
    		$this->setAction('pidDisplayInternalSystemError');
    		return;
    	}
    }

  }


  /**
   * 取消処理実行（「取消」ボタン押下時）
   */
  public function pplOrderCancel() {

    $data = $this->request->data;
    // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    // モデルクラス生成
    $bizPayOrderCancel = new BizPayOrderCancel($data);
    // 表示処理実行
    $res = $bizPayOrderCancel->orderCancel($data);

    // 埋め込みデータを設定
    $this->set('res',$res);

    // 応答編集/返却を依頼
    $this->render('/BizAgent/BizPayPPLOrder/index');
    $ret = $res[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_INTERNAL_RET_CODE];

    if ($ret === BizAgentConst::DEF_INTERNAL_RET_CODE_OK) {
      $this->render('/BizAgent/BizPayPPLOrder/index');
    } else {
      $this->render($this->checkSystemError($res, '/BizAgent/BizPayPPLOrder/displayresult'));
    }

  }

  /**
   * 取消処理実行（「中止」ボタン押下時）
   */
  public function pplOrderStop() {

    $data = $this->request->data;
    // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    // モデルクラス生成
    $bizPayOrderCancel = new BizPayOrderCancel($data);
    // 表示処理実行
    $res = $bizPayOrderCancel->orderCancel($data);

    // 応答コード取得
    $ret = $res[BizAgentConst::DEF_IF_CL_RESPONSE][BizAgentConst::DEF_INTERNAL_RET_CODE];

    // 処理結果が正常ならトップページへ、そうでないなら元の画面に遷移
    if ($ret === BizAgentConst::DEF_INTERNAL_RET_CODE_OK) {
        // トップページへ遷移
      $this->redirect(Configure::read('DEF_URL_MP80_TOP_PAGE'));
    } else {
      $this->render($this->checkSystemError($res, '/BizAgent/BizPayPPLOrder/confirmreceipt'));
    }

  }

  /**
   * 収納代行票出力処理（Ajax）
   *
   * 支払受付画面（受付票印刷）で「完了」ボタン押下時
   * 要求データはXML形式
   */
  public function pplOrderPrint() {

    // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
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
    $bizPayOrderPrint = new BizPayOrderPrint($retXml);

    // 収納代行票（受付票）のデータを取得
    $res = $bizPayOrderPrint->orderPrint($retXml);

    // 応答を返却
    print $res;
  }


  /**
   * PPL入金処理画面表示
   *
   */
  public function pplDisplayCashRegist() {

    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    $req = $this->request->data;

    $this->log(BizAgentStringUtil::AssociateArrayToString($req),"debug");

    if (!isset($req[BizAgentConst::DEF_IF_CL_MESSAGE])) {
      $req[BizAgentConst::DEF_IF_CL_MESSAGE] = '';
    }

    $res = array(
        BizAgentConst::DEF_IF_CL_RESPONSE => $req
    );

    $this->set('res',$res);

    // 結果を表示
    $this->render('/BizAgent/BizPayPPLOrder/confirmreceipt');
  }

  /**
   * 入金確認ダイアログ処理
   *
   * 入金確認のダイアログ画面を表示する。
   *
   * @throws none
   * @param none
   * @return void
   */
  public function pplConfirmCashRegist(){

    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    $req = $this->request->data;
    $req[BizAgentConst::DEF_IF_CL_MESSAGE] = '';
    $req[BizAgentConst::DEF_IF_CL_TOP_PAGE] = Configure::read('DEF_URL_MP80_TOP_PAGE');
    $res = array(
        BizAgentConst::DEF_IF_CL_RESPONSE => $req
    );

    $this->set('res',$res);

    // 結果を表示
    $this->render('/BizAgent/BizPayPPLOrder/dialog');

  }

  /**
   * 入金処理(Ajax)
   *
   * 入金処理を行い、受領票印刷用のデータを返却する。
   *
   *
   * @throws none
   * @param none
   * @return void
   */
  public function pplCashRegist(){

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
    $bizPayCashRegist = new BizPayCashRegist($retXml);

    // 収納代行票（受付票）のデータを取得
    $res = $bizPayCashRegist->cashRegist($retXml);

    // 応答を返却
    print $res;
  }

  /**
   * 印刷完了(Ajax)
   *
   * 受領票の印刷が完了した場合に通知される。
   * 収納ステータスを受信済に変更する。
   *
   * @throws none
   * @param none
   * @return void
   */
  public function pplPrintCompleted(){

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
  	$bizPayPrintCompleted = new BizPayPrintCompleted($retXml);

  	// 収納代行票（受付票）のデータを取得
  	$res = $bizPayPrintCompleted->printCompleted($retXml);

  	// 応答を返却
  	print $res;
  }

  /**
   * 処理終了
   *
   * 領収書印刷が全て正常に終了した場合に呼び出される。
   */
  public function pplFinish() {

    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);
    $this->redirect(Configure::read('DEF_URL_MP80_TOP_PAGE'));
  }

  /**
   * システムエラー画面表示
   *
   */
  public function pplDisplaySystemError() {

  	$this->autoRender = false;
  	$this->viewBuilder()->autoLayout(false);

  	$req = $this->request->data;
  	$this->log(BizAgentStringUtil::AssociateArrayToString($req,"debug"));

  	$req[BizAgentConst::DEF_IF_CL_MESSAGE] = '';
  	$res = array(
  			BizAgentConst::DEF_IF_CL_RESPONSE => $req
  	);

  	$this->set('res',$res);

  	$this->render('/BizAgent/error/systemerror');
  }

  /**
   * 内部からのシステムエラー画面表示
   *
   */
  public function pplDisplayInternalSystemError() {

  	$this->autoRender = false;
  	$this->viewBuilder()->autoLayout(false);

  	$this->log(BizAgentStringUtil::AssociateArrayToString($this->systemErrorNotify,"debug"));

  	$req[BizAgentConst::DEF_IF_CL_MESSAGE] = '';

  	$res = array(
  			BizAgentConst::DEF_IF_CL_RESPONSE => $this->systemErrorNotify
  	);

  	$this->set('res',$res);

  	$this->render('/BizAgent/error/systemerror');
  }

  /**
   * エラー応答編集（印刷データ取得）
   *
   * @param string エラーメッセージ
   * @return array 応答データ
   */
  private function printErrorResponse($message) {
    $rspArray = array (BizAgentConst::DEF_IF_CL_RETCODE => BizAgentConst::DEF_IF_CL_RETCODE_NG,
        BizAgentConst::DEF_IF_CL_MESSAGE => $message
    );

    $xmlUtil = new BizAgentXmlUtil();
    $rsp = $xmlUtil->makeArrayToXml($rspArray);
    return $rsp;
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