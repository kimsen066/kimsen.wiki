<?php

/**
 * BizPayCashRegist class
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

use Cake\Datasource\ConnectionManager;
use Cake\I18n\I18n;
use Cake\Core\Configure;
use App\Model;
use App\Model\BizAgentModel;
use App\Model\BizPayPrintInfoForIssueReceipt;
use Cake\Log\Log;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentTableConst;
use App\Utils\BizAgentDateUtil;
use App\Utils\BizAgentXmlUtil;
use App\Utils\Communication;
use App\Utils\BizAgentTrainingMode;
use App\Utils\BizAgentGetURL;


/**
 * 入金処理（MODEL）
 */
class BizPayCashRegist extends BizAgentModel {

  /* 汎用コードマスター */
  /* 帳票共通固定文言 */
  private $type500code1;
  /* レシート固定文言　タイトル */
  private $type502code10;
  /* レシート固定文言　項目名1 */
  private $type502code20;
  /* レシート固定文言　金額細く */
  private $type502code30;
  /* レシート固定文言　メッセージ */
  private $type502code40;
  /* */
  private $type102code0;
  /* サービスID */
  private $serviceId;

  /**
   * 入金処理
   *
   * 入金確定指示をPPLサーバーへ送信する。
   * 結果を受け取り、領収書印刷に必要なデータを集める。
   *
   * @param
   *        	Array 連想配列の要求データ
   * @return string XML形式データ
   */
  public function cashRegist($requestData) {
    BizAgentLogUtil::logInfo ( 'start BizPayCashRegist.cashRegist', $this->terminal_id );

    // 用紙のページ数
    $pageCount = 0;
    $this->serviceId = '';

    $trainingMode = '';

    //////////////////////////////////////////////////////
    // バリデーションチェック処理
    //
    //////////////////////////////////////////////////////

    // バリデーションチェック(端末IDチェック)
    $validation = new BizPayValidation ( $requestData );
    $tid_error = $validation->chkRequire ( $requestData );
    // サービス識別、注文管理番号、取引IDをチェック
    $main_error = $validation->chkRequireMainParams ( $requestData );
    // バリデーション結果をマージ
    $errors = array_merge ( $tid_error, $main_error );

    if (! empty ( $errors )) {
      // 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
      BizAgentLogUtil::logDebug ( 'Validation NG', $this->terminal_id );
      BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );

      //foreach ( $errors as $msg ) {
      //  $messages [] = implode ( '', $msg );
      //}
      //$ret_val = implode ( '', $messages );

      //$rsp = $this->editErrorResponse ( $requestData, $ret_val );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          true );
      return $rsp;
    }

    //////////////////////////////////////////////////////
    // DB接続、トランザクション開始
    //
    //////////////////////////////////////////////////////

    $this->serviceId = $requestData[BizAgentConst::DEF_IF_CL_SERVICE_ID];

    // DBコネクションを取得
    $conn = BizPayDBCommon::getConnection ($this->terminal_id);
    if ($conn === false) {
      // 接続エラー
      //$rsp = $this->editErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          true );
      return $rsp;
    }

    //////////////////////////////////////////////////////
    // 取引情報を取得
    //
    //////////////////////////////////////////////////////
    $paymentTransaction = new PaymentTransactionInfo ( $requestData );

    // 取引IDで収納取引情報を取得する。
    try {
    	$paymentTransactionData = $paymentTransaction->getPaymentTransactionByTorihikiId ( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
    	if (! $paymentTransactionData) {
    		BizAgentLogUtil::logError ( "収納取引情報なし(getPaymentTransactionByTorihikiId) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );
    		//$rsp = $this->editErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_PAYMENT_TRANSACTION' ) );
    		$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５３）",
    				true );
    		//BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
    		return $rsp;
    	}
    } catch ( \PDOException $pdoEx ) {
    	BizAgentLogUtil::logError ( "収納取引情報検索でエラー(getPaymentTransactionByTorihikiId) " . $pdoEx->getMessage (), $this->terminal_id );
    	//$rsp = $this->editErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_PAYMENT_TRANSACTION' ) );
    	$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５３）",
    			true );
    	//BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
    	return $rsp;
    }

    // レシートの印刷状況を参照し、処理中かどうかの確認を行う。
    $receipt_info = new ReceiptInfo($requestData);

    try {
    	$receiptPrintStatus = $receipt_info->getReceiptPrintStatus ( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
    	if (! $receiptPrintStatus) {
    		BizAgentLogUtil::logError ( "レシート無(getReceiptPrintStatus) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

    		$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５３）",
    				true );
    		return $rsp;
    	}
    } catch ( \PDOException $pdoEx ) {
    	BizAgentLogUtil::logError ( "レシート参照でエラー(getReceiptPrintStatus) " . $pdoEx->getMessage (), $this->terminal_id );
    	$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５３）",
    			true );
    	return $rsp;
    }

    // 処理中のエラー応答を返却する。
    if ($receiptPrintStatus['receipt_print_status'] == '1') {
    	BizAgentLogUtil::logError ( "レシート参照でエラー(getReceiptPrintStatus)重複リクエスト " , $this->terminal_id );

    	$rsp = $this->editErrorResponseDuplicate($requestData, 'Duplicate', null);
    	return $rsp;
    }

    // レシートの印刷状況を更新する。2重要求の回避用
    $ret_trans = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
    if (!$ret_trans) {
    	//$rsp = $this->editErrorResponse ( $requestData,	__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_START_TRANSACTION' ) );
    	$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５３）",
    			true );
    	return $rsp;
    }

    try {
    	$retUpdate = $receipt_info->updateReceiptPrintStatusOn ( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
    	if (! $retUpdate) {
    		BizAgentLogUtil::logError ( "レシート無(updateReceiptForReceiptPrintStatus) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );
    		$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５３）",
    				true );
    		BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
    		return $rsp;
    	}
    } catch ( \PDOException $pdoEx ) {
    	BizAgentLogUtil::logError ( "レシート更新でエラー(updateReceiptReceiptPrintStatus) " . $pdoEx->getMessage (), $this->terminal_id );
    	$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５３）",
    			true );
    	BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
    	return $rsp;
    }

    $ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
    if (!$ret_trans) {
    	//$rsp = $this->editErrorResponse ( $requestData,	__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
    	$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
    			true );
    	BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
    	return $rsp;
    }

    // トレーニングモードの確認
    $trainingMode = BizAgentTrainingMode::isTrainingMode($paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO], $paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_CONFIRMATION_NO]);

    //////////////////////////////////////////////////////
    // PPLサーバとの通信
    //
    //////////////////////////////////////////////////////
    // 入金通知のパラメータを編集
    $url = '';
    $pplPidRequest = array (
        BizAgentConst::DEF_IF_PPL_TORIHIKI_ID => $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID],
        BizAgentConst::DEF_IF_PPL_CHAIN_CODE  => $paymentTransactionData [BizAgentTableConst::DEF_PAY_TRAN_COMPANY_CODE],
        BizAgentConst::DEF_IF_PPL_TENPO_CODE  => $paymentTransactionData [BizAgentTableConst::DEF_PAY_TRAN_STORE_CODE],
        BizAgentConst::DEF_IF_PPL_TERMINAL_CODE => $this->terminal_id,
        BizAgentConst::DEF_IF_PPL_KSTN_TIME   => $requestData [BizAgentConst::DEF_IF_CL_SEND_TIME],
        BizAgentConst::DEF_IF_PPL_AGENT_CODE  => $paymentTransactionData [BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE],
        BizAgentConst::DEF_IF_PPL_ORDER_SERIAL => $requestData [BizAgentConst::DEF_IF_CL_ORDER_SERIAL],
        BizAgentConst::DEF_IF_PPL_CASH_STATUS => BizAgentConst::DEF_IF_PPL_REQUEST_STATUS_PAYMENT,
    	BizAgentConst::DEF_IF_PPL_UNIT_CHARGE => $paymentTransactionData  [BizAgentTableConst::DEF_PAY_TRAN_UNIT_CHARGE]
    );

    if ($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID] === BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
      $pplPidRequest [BizAgentConst::DEF_IF_PPL_SYORI_KBN] = BizAgentConst::DEF_IF_PPL_SERVICE_ID_PREPAID;
      //$url = Configure::read ( BizAgentConst::DEF_URL_PPL_PID_CASH_REGIST );
    } else {
      $pplPidRequest [BizAgentConst::DEF_IF_PPL_SYORI_KBN] = BizAgentConst::DEF_IF_PPL_SERVICE_ID_RECEIVING_AGENT;
      //$url = Configure::read ( BizAgentConst::DEF_URL_PPL_CASH_REGIST );
    }

    $url = '';
    $url = BizAgentGetURL::getCashRegistURL($requestData [BizAgentConst::DEF_IF_CL_SERVICE_ID], $trainingMode);


    // PPLサーバに要求（入金通知）を送信し応答を受け取る。
    $communication = new Communication ( $requestData );

    $retComm = $communication->executeCommunication ( $url, $pplPidRequest );
    if (! $retComm) {

      //$rsp = $this->editErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_PPL_COMMUNICATION_ERROR' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５５）",
          true );
      return $rsp;
    }

    // 応答を配列で受け取る
    $rootArray = $communication->getXmlArray ();
    $responseArray = $rootArray[BizAgentConst::DEF_IF_PPL_RESPONSE];
    // 元のXML形式データを受け取る
    $responseXml = $communication->getXmlOrg ();

    // 応答の配列から処理で必要な値を取得する。

    // 結果コード
    $infoCode_ppl = $this->checkAndGetValue ( $responseArray [BizAgentConst::DEF_IF_PPL_RET_CODE] );
    // 応答コードがエラーの場合は、処理中断する。
    if ($infoCode_ppl !== BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL) {
      BizAgentLogUtil::logError ( 'Response Error: PPL Response '.$infoCode_ppl , $this->terminal_id );
      //$rsp = $this->editErrorResponse ( $requestData, $info_inq );

      $addString = "";
      switch ($infoCode_ppl) {

      	// infocode : DBエラー
      	case BizAgentConst::DEF_INFOCODE_DB_ERROR: // "1000";
      		{
      			$addString = "（５９）";
      			break;
      		}
      		// infocode : アクセスエラー
      	case BizAgentConst::DEF_INFOCODE_ACCESS_ERROR: // "1001";
      		{
      			$addString = "（６０）";
      			break;
      		}
      		// infocode : パラメータエラー
      	case BizAgentConst::DEF_INFOCODE_PARAM_ERROR: // "1002";
      		{
      			$addString = "（６１）";
      			break;
      		}
      		// infocode : 該当注文データ無し
      	case BizAgentConst::DEF_INFOCODE_NOT_EXISTS_ERROR: // "1003";
      		{
      			$addString = "（６２）";
      			break;
      		}
      	// infocode : 空文字
      	case '':
      		{
      			$addString = "（５８）";
      			break;
      		}
      	default :
      		{
      			$addString = "";
      			break;
      		}
      }

      if ($infoCode_ppl == BizAgentConst::DEF_INFOCODE_OVER_LIMITDATE_ERROR) {
      	//$rsp = $this->editErrorResponse2($requestData, __d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NOT_AVAILABLE_PAYMENT_FROM_PPL') . "（６３）");
      	$rsp = $this->editErrorResponse2($requestData, "支払可能時間を超過しています。もう１度最初からやりなおして下さい。（６３）");

       	// 収納取引テーブルの収納状態を照会取消に設定
      	try {
      		$resultUpdate = $paymentTransaction->updatePaymentStatus ( $conn, $requestData, BizAgentConst::DEF_PAYMENT_STATUS_INQUIRY_CANCEL );
      		if (! $resultUpdate) {
      			BizAgentLogUtil::logError ( "収納取引情報更新(照会取消)で更新できませんでした(updatePaymentStatus) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );
      			$rsp = $this->editSystemErrorResponseForAjax ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "６３", true );
      			return $rsp;
      		}
      	} catch ( \PDOException $pdoEx ) {
      		BizAgentLogUtil::logError ( "収納取引情報更新(照会取消)でエラー(updatePaymentStatus) " . $pdoEx->getMessage (), $this->terminal_id );
      		$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（６３）",
      				true );
      		return $rsp;
      	}

      } else {
      	$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . $addString,
      			true );
      }
      return $rsp;
    }
    //////////////////////////////////////////////////////
    // 端末に渡すデータを取得
    //
    //////////////////////////////////////////////////////

    // レシート、用紙、収納代行の各テーブルを更新し印刷データを取得する。
    $ret_trans = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
    if (!$ret_trans) {
      //$rsp = $this->editErrorResponse ( $requestData,	__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_START_TRANSACTION' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５３）",
          true );
      return $rsp;
    }

    $bizPayPrintInfoForIssueReceipt = new BizPayPrintInfoForIssueReceipt($requestData);
    $bizPayPrintInfoForIssueReceipt->setPaymentTransactionData($paymentTransactionData);
    //
    $ret = $bizPayPrintInfoForIssueReceipt->getPrintInfoForReceipt($conn, $requestData);
    if (!$ret) {
      BizAgentLogUtil::logError ( "収納取引情報が取得できませんでした(getPrintInfoForReceipt) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );
      //$rsp = $this->editErrorResponse(null, null, $bizPayPrintInfoForIssueReceipt->getRspdata());
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . $bizPayPrintInfoForIssueReceipt->addMessage,
          true );
      BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
      return $rsp;
    }
    //////////////////////////////////////////////////////
    // 収納取引テーブルの収納状態を「入金中」に設定
    //
    //////////////////////////////////////////////////////

    // 収納取引テーブルの収納状態を入金中に設定
    try {
      $resultUpdate = $paymentTransaction->updatePaymentStatus ( $conn, $requestData, BizAgentConst::DEF_PAYMENT_STATUS_DURING_RECEIPT );
      if (! $resultUpdate) {
      	BizAgentLogUtil::logError ( "収納取引情報更新(入金中)で更新できませんでした(updatePaymentStatus) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );
        BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
        $rsp = $this->editSystemErrorResponseForAjax ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY' ) . "５４", true );
        return $rsp;
      }
    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "収納取引情報更新(入金中)でエラー(updatePaymentStatus) " . $pdoEx->getMessage (), $this->terminal_id );
      //$rsp = $this->editErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_PAYMENT_UPDATE_ERROR' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（５４）",
          true );
      BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
      return $rsp;
    }

    $ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
    if (!$ret_trans) {
      //$rsp = $this->editErrorResponse ( $requestData,	__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          true );
      BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
      return $rsp;
    }
    //////////////////////////////////////////////////////
    // 端末に応答を返す
    //
    //////////////////////////////////////////////////////

    // 応答データを編集する。
    $rsp = $this->editNormalResponse (
            /* 印刷データ */
            $bizPayPrintInfoForIssueReceipt->getRspdata(),
            /* 用紙の件数 */
            intval ( $bizPayPrintInfoForIssueReceipt->getReceiptData() [BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAPER_COUNT] ),
            /* 用紙情報 */
            $bizPayPrintInfoForIssueReceipt->getFormData()
          );

    BizAgentLogUtil::logInfo ( 'end   BizPayCashRegist.cashRegist', $this->terminal_id );

    // 成功時の応答を返す。
    print $rsp;
  }

  /**
   * 正常応答編集
   */
  private function editNormalResponse($printData, $pageCount, $formData) {

    // 用紙情報が存在すれば設定する
    $addData = null;
    if ($pageCount > 0) {
      $addData .= "<?xml version=\"1.0\" encoding=\"UTF-8\"?>";
      $addData .= "<" . BizAgentConst::DEF_IF_CL_ROOT . ">";
      $addData .=	$this->checkAndGetArray($formData, BizAgentTableConst::DEF_FORMS_COLUMN_SCRIPT_XML);
      $addData .= "</" . BizAgentConst::DEF_IF_CL_ROOT . ">";
    }

    // 応答のXMLを編集する。
    $formArray = null;
    $xmlUtil = new BizAgentXmlUtil ($this->terminal_id);
    // 用紙情報を連想配列に変換
    if (isset($addData)) {
    	$ret = $xmlUtil->xmlAnalysis($addData);
    	$tmpArray = $xmlUtil->getXmlArray();
    	$formArray = $tmpArray[BizAgentConst::DEF_IF_CL_ROOT];
    }

    $rsp = $xmlUtil->makeArrayToXml ( $printData, BizAgentConst::DEF_IF_CL_ROOT, $formArray);

    BizAgentLogUtil::logInfo ( "応答: " . $rsp, $this->terminal_id );
    return $rsp;
  }

  /**
   * エラー応答編集(支払可能時間超過)
   *
   */
  private function editErrorResponse2($requestData, $message, $rspBaseData = null) {

  	$rspArray = array();

  	if (isset($requestData)) {
  		$rspArray = array (
  				BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
  				BizAgentConst::DEF_IF_CL_REPLY_TIME => BizAgentDateUtil::getCurrentDateTime(),
  				BizAgentConst::DEF_IF_CL_SERVICE_ID => $this->serviceId,
  				BizAgentConst::DEF_IF_CL_RETCODE => "9990",
  				BizAgentConst::DEF_IF_CL_MESSAGE => $message
  		);
  	} else {
  		$rspArray = $rspBaseData;
  	}

  	// 応答のXMLを編集する。
  	$xmlUtil = new BizAgentXmlUtil ($this->terminal_id);
  	$rsp = $xmlUtil->makeArrayToXml ( $rspArray, BizAgentConst::DEF_IF_CL_ROOT );

  	BizAgentLogUtil::logInfo ( "応答: " . $rsp, $this->terminal_id );

  	return $rsp;
  }

  /**
   * エラー応答編集
   */
  private function editErrorResponse($requestData, $message, $rspBaseData = null) {

    $rspArray = array();

    if (isset($requestData)) {
      $rspArray = array (
        BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
        BizAgentConst::DEF_IF_CL_REPLY_TIME => BizAgentDateUtil::getCurrentDateTime(),
        BizAgentConst::DEF_IF_CL_SERVICE_ID => $this->serviceId,
        BizAgentConst::DEF_IF_CL_RETCODE => BizAgentConst::DEF_IF_CL_RETCODE_NG,
        BizAgentConst::DEF_IF_CL_MESSAGE => $message
        );
    } else {
      $rspArray = $rspBaseData;
    }

    // 応答のXMLを編集する。
    $xmlUtil = new BizAgentXmlUtil ($this->terminal_id);
    $rsp = $xmlUtil->makeArrayToXml ( $rspArray, BizAgentConst::DEF_IF_CL_ROOT );

    BizAgentLogUtil::logInfo ( "応答: " . $rsp, $this->terminal_id );

    return $rsp;
  }

  /**
   * エラー応答編集(2重処理)
   *
   */
  private function editErrorResponseDuplicate($requestData, $message, $rspBaseData = null) {

  	$rspArray = array();

  	if (isset($requestData)) {
  		$rspArray = array (
  				BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
  				BizAgentConst::DEF_IF_CL_REPLY_TIME => BizAgentDateUtil::getCurrentDateTime(),
  				BizAgentConst::DEF_IF_CL_SERVICE_ID => $this->serviceId,
  				BizAgentConst::DEF_IF_CL_RETCODE => "9000",
  				BizAgentConst::DEF_IF_CL_MESSAGE => $message
  		);
  	} else {
  		$rspArray = $rspBaseData;
  	}

  	// 応答のXMLを編集する。
  	$xmlUtil = new BizAgentXmlUtil ($this->terminal_id);
  	$rsp = $xmlUtil->makeArrayToXml ( $rspArray, BizAgentConst::DEF_IF_CL_ROOT );

  	BizAgentLogUtil::logInfo ( "応答: " . $rsp, $this->terminal_id );

  	return $rsp;
  }

}