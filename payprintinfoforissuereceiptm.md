<?php

/**
 * BizPayPrintInfoForIssueReceipt class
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

use App\Model;
use Cake\Core\Configure;
use Cake\Log\Log;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentDateUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentTableConst;

/**
 * 入金処理（MODEL）
 */
class BizPayPrintInfoForIssueReceipt extends BizAgentModel {

  /* 汎用コードマスター */
  /* 帳票共通固定文言 */
  private $type500code1;
  /* レシート固定文言　タイトル */
  private $type502code10;
  /* レシート固定文言　項目名1 */
  private $type502code20;
  private $type502code21;
  /* レシート固定文言　金額細く */
  private $type502code30;
  /* レシート固定文言　メッセージ */
  private $type502code40;
  /* サービス種別 */
  private $type102code0;
  private $type102code1;
  /* 収納代行業者区分 */
  private $type106code01;
  private $type106code02;

  /* 収納取引情報 */
  private $paymentTransactionData;
  /* レシート情報 */
  private $receiptData;
  /* 用紙情報 */
  private $formData;
  /* サービスID */
  private $serviceId;
  /* 応答データ（連想配列） */
  private $rspData;

  public $addMessage;

  /**
   * コンストラクタ
   *
   * リクエストパラメータから端末IDを取得する。
   * 端末IDが未設定の場合は空文字を設定する。
   * @param mixed $data リクエストパラメータ配列
   * @return なし
   */
  public function __construct($data = NULL) {
    $this->type500code1 = null;
    $this->type502code10 = null;
    $this->type502code20 = null;
    $this->type502code21 = null;
    $this->type502code30 = null;
    $this->type502code40 = null;
    $this->type102code0 = null;
    $this->type102code1 = null;
    $this->type106code01 = null;
    $this->type106code02 = null;
    $this->paymentTransactionData = null;
    $this->receiptData = null;
    $this->formData = null;
    $this->serviceId = null;
    $this->rspData = null;
    $this->addMessage = "";

    parent::__construct($data);
  }
  /**
   * 領収書印刷用データ取得
   *
   * 領収書印刷のためのデータを取得する。
   *
   * 収納取引情報の設定が必要。（事前に setPaymentTransactionData()でセットすること）
     *
     * @param  object DBコネクション
   * @param  	Array 連想配列の要求データ
   * @return mixed
   */
  public function getPrintInfoForReceipt($conn, $requestData, $rePrint = false) {
    BizAgentLogUtil::logInfo ( 'start BizPayPrintInfoForIssueReceipt.getPrintInfoForReceipt', $this->terminal_id );

    $this->serviceId = $requestData[BizAgentConst::DEF_IF_CL_SERVICE_ID];

    // 取引IDでレシート情報を取得する。
    $this->addMessage = "５６";
    try {
      $receipt_info = new ReceiptInfo ( $requestData );
      $this->receiptData = $receipt_info->getReceiptByTransactionId( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
      if (! $this->receiptData) {
      	BizAgentLogUtil::logError ( "レシート情報無(getReceiptByOrderSerial) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

        //$this->editArrayErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_RECEIPT' ) );
        return false;
      }
    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "レシート情報検索でエラー(getReceiptByOrderSerial) " . $pdoEx->getMessage (), $this->terminal_id );
      //$this->editArrayErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_RECEIPT' ) );
      return false;
    }

    $pageCount = intval ( $this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAPER_COUNT] );

    // 取引IDで用紙情報を取得する。
    $this->addMessage = "５６";
    $form_info = '';
    if ($pageCount > 0) {
      try {
        $form_info = new FormInfo ( $requestData );
        $this->formData = $form_info->getFormByTransactionId( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
        if (! $this->formData) {
        	BizAgentLogUtil::logError ( "用紙情報無(getReceiptByOrderSerial) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

          //$this->editArrayErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_FORM' ) );
          return false;
        }
      } catch ( \PDOException $pdoEx ) {
        BizAgentLogUtil::logError ( "用紙情報検索でエラー(getReceiptByOrderSerial) " . $pdoEx->getMessage (), $this->terminal_id );
        //$this->editArrayErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_FORM' ) );
        return false;
      }
    }

    // レシート、用紙、収納代行の各テーブルを更新する。

    // レシート情報の領収書印刷部分を更新する。
    $this->addMessage = "５７";
    try {
      $retUpdate = $receipt_info->updateReceiptForReceiptPrint ( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
      if (! $retUpdate) {
      	BizAgentLogUtil::logError ( "レシート無(updateReceiptForTicketPrint) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

        //$this->editArrayErrorResponse ( $requestData, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_UPDATE_RECEIPT' ) );
        return false;
      }
    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "レシート更新でエラー(updateReceiptForTicketPrint) " . $pdoEx->getMessage (), $this->terminal_id );
      //$this->editArrayErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_UPDATE_RECEIPT' ) );
      return false;
    }

    // 用紙情報の印刷部分を更新する。
     if ($pageCount > 0) {
       try {
        $retUpdate = $form_info->updateFormForPrintStatus ( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
        if (! $retUpdate) {
        	BizAgentLogUtil::logError ( "用紙更新（印刷部分）無(updateReceiptForTicketPrint) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

          //$this->editArrayErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_UPDATE_FORM' ) );
          return false;
        }
      } catch ( \PDOException $pdoEx ) {
        BizAgentLogUtil::logError ( "用紙更新（印刷部分）でエラー(updateReceiptForTicketPrint) " . $pdoEx->getMessage (), $this->terminal_id );
        //$this->editArrayErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_UPDATE_FORM' ) );
        return false;
      }
    }

    // 汎用コードマスタから文言取得
    $this->addMessage = "";
    $generalCodeInfo = new GeneralCodeInfo ( $requestData );

    // 汎用コードマスタデータ格納領域
    try {
      $this->type500code1 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '500', '1' );
      if ($this->type500code1 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[500][1]', $this->terminal_id );
      }
      $this->type502code10 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '10' );
      if ($this->type502code10 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][10]', $this->terminal_id  );
      }
      $this->type502code20 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '20' );
      if ($this->type502code20 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][20]', $this->terminal_id  );
      }
      $this->type502code21 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '21' );
      if ($this->type502code21 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][21]', $this->terminal_id  );
      }
      $this->type502code30 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '30' );
      if ($this->type502code30 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][30]', $this->terminal_id  );
      }

      $this->type502code40 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '40' );
      if ($this->type502code40 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][40]', $this->terminal_id  );
      }

      $this->type102code0 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '102', '0' );
      if ($this->type102code0 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[102][0]', $this->terminal_id  );
      }
      $this->type102code1 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '102', '1' );
      if ($this->type102code1 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[102][1]', $this->terminal_id  );
      }
      $this->type106code01 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '106', '01' );
      if ($this->type106code01 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[106][01]', $this->terminal_id  );
      }
      $this->type106code02 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '106', '02' );
      if ($this->type106code02 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[106][02]', $this->terminal_id  );
      }


    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "汎用コードマスター検索でエラー(getGeneralCodeByTypeAndCode) " . $pdoEx->getMessage (), $this->terminal_id );
      //$this->editArrayErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_GENERALCODE' ) );
      return false;
    }

    $this->editArrayNormalResponse($requestData, $this->receiptData['receipt_print_times'] + 1, $rePrint);
    BizAgentLogUtil::logDebug ( "応答: " . BizAgentStringUtil::AssociateArrayToString($this->rspData), $this->terminal_id );
    BizAgentLogUtil::logInfo ( 'end   BizPayPrintInfoForIssueReceipt.getPrintInfoForReceipt', $this->terminal_id );

    // 成功時の応答を返す。
    return true;
  }

  /**
   * 正常応答編集
   */
  private function editArrayNormalResponse($request, $printTimes, $reprint = false) {

    // 印紙関連
    $stampUrl = '';
    $stampFlg = $this->checkAndGetValue($this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_STAMP_FLG]);
    if ($stampFlg == BizAgentConst::DEF_STAMP_FLAG_ON) {
      $stampUrl = Configure::read(BizAgentConst::DEF_URL_STAMP_FLG_ON);
    } else {
      $stampUrl = Configure::read(BizAgentConst::DEF_URL_STAMP_FLG_OFF);
    }

    // 収納代行業者TEL
    $payAgentTel = '';
    if ($this->paymentTransactionData [BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE] == BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK) {
      $payAgentTel = $this->checkAndGetArray ( $this->type106code01, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2 );
    } else {
      $payAgentTel = $this->checkAndGetArray ( $this->type106code02, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2 );
    }

    // 用紙枚数
    $paperCountOrg = $this->checkAndGetArray ( $this->type502code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 );
    $paperCount = '';
    $paperCountVal = intval($this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAPER_COUNT]));
    if ($paperCountVal > 0) {
      $paperCount = str_replace("\${a}", $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAPER_COUNT]), $paperCountOrg);
    }

    // 戻り値準備
    $rspArray = array();
//     $rspArray = array (
//         BizAgentConst::DEF_IF_CL_RETCODE => BizAgentConst::DEF_IF_CL_RETCODE_OK,
//         BizAgentConst::DEF_IF_CL_MESSAGE => ''
//         );

    $rspArray[BizAgentConst::DEF_IF_CL_TERMINAL_ID] = $this->terminal_id;
    $rspArray[BizAgentConst::DEF_IF_CL_REPLY_TIME]  = BizAgentDateUtil::getCurrentDateTime();
    $rspArray[BizAgentConst::DEF_IF_CL_SERVICE_ID]  = $this->serviceId;

    $rspArray[BizAgentConst::DEF_IF_CL_TYPE_FLAG]   = $this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_VERTICAL_FLG];

    $rspArray[BizAgentConst::DEF_IF_CL_RETCODE]     = BizAgentConst::DEF_IF_CL_RETCODE_OK;
    $rspArray[BizAgentConst::DEF_IF_CL_MESSAGE]      = '';
//     $rspArray[BizAgentConst::DEF_IF_NODE_ORDER_SERIAL] = $request [BizAgentConst::DEF_IF_CL_ORDER_SERIAL];
//     $rspArray[BizAgentConst::DEF_IF_CL_TORIHIKI_ID]  = $request [BizAgentConst::DEF_IF_CL_TORIHIKI_ID];

//    $rspArray[BizAgentConst::DEF_IF_CL_LOGO] = '';

    $rspArray[BizAgentConst::DEF_IF_CL_CHAIN_NAME]	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_CHAIN_NAME]);
    $rspArray[BizAgentConst::DEF_IF_CL_SHOP_NAME]	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_STORE_NAME]);
    $rspArray[BizAgentConst::DEF_IF_CL_SHOP_TEL] 	= $this->checkAndGetValue($this->receiptData[BizAgentTableConst::DEF_RECEIPTS_COLUMN_STORE_TEL]);
    if ($reprint) {
    	$rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_TITLE2] = $this->checkAndGetArray($this->type502code10, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2) . $printTimes . '回目';
    } else {
    	$rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_TITLE2] = $this->checkAndGetArray($this->type502code10, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2);

    }
  if ($this->serviceId == BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT) {
    // 収納代行の場合
    $rspArray[BizAgentConst::DEF_IF_CL_SERVICE_NAME] =  $this->checkAndGetArray ( $this->type102code0, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 );
  } else {
    // プリペイドの場合
    $rspArray[BizAgentConst::DEF_IF_CL_SERVICE_NAME] =  $this->checkAndGetArray ( $this->type102code1, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 );
  }
    $rspArray[BizAgentConst::DEF_IF_CL_CUSTOMER_NAME] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TENANT_CUSTOMER]);
//    $rspArray[BizAgentConst::DEF_IF_CL_AMOUNT]		= $this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TOTAL_AMOUNT];
    $rspArray[BizAgentConst::DEF_IF_CL_SITE_NAME]	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TENANT_NAME]);
    $rspArray[BizAgentConst::DEF_IF_CL_SYOHIN_NAME]	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_GOODS_NAME]);
    $rspArray[BizAgentConst::DEF_IF_CL_SYOHIN_KINGAKU] = $this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_AMOUNT_INCLUDE_TAX];
    $rspArray[BizAgentConst::DEF_IF_CL_R_SYOHIN_KINGAKU] = $this->receiptData[BizAgentTableConst::DEF_RECEIPTS_COLUMN_RECEIPT_AMOUNT];
    $rspArray[BizAgentConst::DEF_IF_CL_AMOUNT_CHAR]	= $this->checkAndGetArray ( $this->type502code30, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ) ;
//     $rspArray[BizAgentConst::DEF_IF_CL_RYOSYU_CHAR]	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TENANT_NAME]) . $this->checkAndGetArray ( $this->type502code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM6 ) ;
    // 収納代行、プリペイドで内容が異なる。
    $rspArray[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO1] = '';
    $rspArray[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO2] = '';
    if ($this->serviceId == BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT && $this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE] == BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK) {
      // 収納代行（DSK）の場合
      $rspArray[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO1] = $this->checkAndgetArray ($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM5 ).'　　　'.$this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO];
      $rspArray[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO2] = $this->checkAndgetArray ($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM6 ).'　　　'.$this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_CONFIRMATION_NO];
    }elseif ($this->serviceId == BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT && $this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE] == BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON) {
      // 収納代行（ECON）の場合
      $rspArray[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO1] = $this->checkAndgetArray ($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM7 ).'　　　　'.$this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO];
      $rspArray[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO2] = $this->checkAndgetArray ($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM8 ).'　　　'.$this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_CONFIRMATION_NO];
    }else {
      // プリペイドの場合（inputNo2は空のままにする）
      $rspArray[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO1] = $this->checkAndgetArray ($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM7 ).'　　　'.$this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO];
    }

    $rspArray[BizAgentConst::DEF_IF_CL_NODE_INPUT_NO1] = $this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO];
    $rspArray[BizAgentConst::DEF_IF_CL_NODE_INPUT_NO2] = '';
    // 収納取引の場合のみ値をいれ、プリペイドは空文字のままにする。
    if ($this->serviceId == BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT){
      $rspArray[BizAgentConst::DEF_IF_CL_NODE_INPUT_NO2] = $this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_CONFIRMATION_NO];
    }

    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_TEXT1] = $this->checkAndGetArray($this->type502code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1);
    if ($this->serviceId == BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT) {
      // 収納代行の場合
      $rspArray[BizAgentConst::DEF_IF_CL_JURYO_TEXT2] = $this->receiptData[BizAgentTableConst::DEF_RECEIPTS_COLUMN_CHAIN_NAME].$this->checkAndgetArray ($this->type502code40,BizAgentTableConst::DEF_GENERAL_CODE_ITEM2);
    } else {
      // プリペイドの場合は空文字
      $rspArray[BizAgentConst::DEF_IF_CL_JURYO_TEXT2] = '';
    }
    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_TEXT3] = '　';

    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_SIHARAI1] = $this->checkAndGetArray($this->type502code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM3);
    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_SIHARAI2] = '　';
    $rspArray[BizAgentConst::DEF_IF_CL_STAMP_URL]      = $stampUrl;

    $rspArray[BizAgentConst::DEF_IF_CL_EDIT_YOSHI_NUM] = $paperCount;
    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_PAPER] = '　';

    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_DAIKO1] = $this->checkAndGetArray($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2).'　'.$this->receiptData[BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAYMENT_AGENCY];
    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_DAIKO2] = '　';
    if ($this->paymentTransactionData[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE] == BizAgentConst::DEF_IF_PPL_AGENT_CODE_DSK) {
      // DSKの場合
      $rspArray[BizAgentConst::DEF_IF_CL_JURYO_DAIKO3] = $this->checkAndGetArray($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM9).'　'.$this->checkAndGetArray($this->type106code01, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2);
    } else {
      // econの場合
      $rspArray[BizAgentConst::DEF_IF_CL_JURYO_DAIKO3] = $this->checkAndGetArray($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM9).'　'.$this->checkAndGetArray($this->type106code02, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2);
    }

    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_LAST_MSG1] = $this->checkAndGetArray($this->type502code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM5);
    $rspArray[BizAgentConst::DEF_IF_CL_JURYO_LAST_MSG2] = '　';

    $rspArray[BizAgentConst::DEF_IF_CL_TORIHIKI1] = $this->checkAndGetArray($this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM3);
    $rspArray[BizAgentConst::DEF_IF_CL_TORIHIKI2] = Configure::read(BizAgentConst::DEF_URL_QR_CODE);
    $rspArray[BizAgentConst::DEF_IF_CL_STAMP_FLAG] = $stampFlg ;
    $rspArray[BizAgentConst::DEF_IF_CL_YOSHI_NUM]  = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAPER_COUNT]);
    $rspArray[BizAgentConst::DEF_IF_NODE_TORIHIKI_ID] = $request [BizAgentConst::DEF_IF_CL_TORIHIKI_ID];

    if ($reprint) {
        $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_TITLE]   = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TITLE]). '(' . $printTimes . '回目)';
    } else {
    	$rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_TITLE]   = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TITLE]);
    }

    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU1] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT01]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU2] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT02]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU3] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT03]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU4] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT04]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU5] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT05]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU6] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT06]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU7] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT07]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU8] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT08]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU9] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT09]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU10] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT10]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU11] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT11]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU12] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT12]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU13] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT13]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU14] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT14]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU15] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT15]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU16] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT16]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU17] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT17]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU18] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT18]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU19] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT19]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU20] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT20]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU21] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT21]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU22] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT22]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU23] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT23]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU24] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT24]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU25] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT25]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU26] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT26]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU27] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT27]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU28] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT28]);
    $rspArray[BizAgentConst::DEF_IF_CL_RECEIPT_NAIYOU29] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT29]);


//     $rspArray[BizAgentConst::DEF_IF_CL_UKETSUKE_NO]	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT01]);
//     $rspArray[BizAgentConst::DEF_IF_CL_KOKYAKU_TEL]	= '';
//     $rspArray[BizAgentConst::DEF_IF_CL_SITE_INFO1]	= '';
//     $rspArray[BizAgentConst::DEF_IF_CL_SITE_INFO2]	= '';
//     $rspArray[BizAgentConst::DEF_IF_CL_UCHIWAKE]	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT08]);
//     $rspArray[BizAgentConst::DEF_IF_CL_DAIKIN] 		= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT09]);

//     $rspArray[BizAgentConst::DEF_IF_CL_TESURYO]		 = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT11]);
//     $rspArray[BizAgentConst::DEF_IF_CL_SOTOZEI] 	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT10]);
//     $rspArray[BizAgentConst::DEF_IF_CL_HASEN] 		= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT12]);
//     $rspArray[BizAgentConst::DEF_IF_CL_TOTAL_AMOUNT] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT13]);
//     $rspArray[BizAgentConst::DEF_IF_CL_TAX]			 = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT14]);
//     $rspArray[BizAgentConst::DEF_IF_CL_HAKKOSHA_CAPTION] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT16]);
//     $rspArray[BizAgentConst::DEF_IF_CL_TOIAWASE_CAPTION] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT17]);
//     $rspArray[BizAgentConst::DEF_IF_CL_TOIAWASE]		 = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT18]);
//     $rspArray[BizAgentConst::DEF_IF_CL_TEL_CAPTION]		 = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT19]);
//     $rspArray[BizAgentConst::DEF_IF_CL_SHOP_TEL2]		 = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT20]);
//     $rspArray[BizAgentConst::DEF_IF_CL_UKETSUKE_CAPTION] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT21]);
//     $rspArray[BizAgentConst::DEF_IF_CL_UKETSUKE_GIKAN] 		= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT22]);
//     $rspArray[BizAgentConst::DEF_IF_CL_MAILADDRESS_CAPTION] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT23]);
//     $rspArray[BizAgentConst::DEF_IF_CL_MAIL_ADDRESS] 	= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT24]);
//     $rspArray[BizAgentConst::DEF_IF_CL_HOMEPAGE_CAPTION] = $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT25]);
//     $rspArray[BizAgentConst::DEF_IF_CL_HOMEPAGE] 		= $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SCRIPT26]);
//     $rspArray[BizAgentConst::DEF_IF_CL_SIHARAI_KAKUNIN] = $this->checkAndGetArray ( $this->type502code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2 ) ;
//     $rspArray[BizAgentConst::DEF_IF_CL_TORIHIKI_ID_CAPTION] = $this->checkAndGetArray ( $this->type502code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM10 ) ;


//     $rspArray[BizAgentConst::DEF_IF_CL_PAPER_COUNT]		 = $paperCount;
//     $rspArray[BizAgentConst::DEF_IF_CL_PAPERS]			 =  $this->checkAndGetValue($this->receiptData [BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAPER_COUNT]);
//     $rspArray[BizAgentConst::DEF_IF_CL_DAIKOSHA]		 = $this->receiptData[BizAgentTableConst::DEF_RECEIPTS_COLUMN_PAYMENT_AGENCY];
//     $rspArray[BizAgentConst::DEF_IF_CL_DAIKOSHA_TEL]	 = $payAgentTel;
//     $rspArray[BizAgentConst::DEF_IF_CL_SAIFU] 			 = $this->checkAndGetArray ( $this->type502code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 );
//     $rspArray[BizAgentConst::DEF_IF_CL_QRCODE_URL]       = Configure::read(BizAgentConst::DEF_URL_QR_CODE);

    $this->rspData = $rspArray;
  }
  /**
   * エラー応答編集
   */
  private function editArrayErrorResponse($message) {
    $rspArray = array (
        BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
        BizAgentConst::DEF_IF_CL_REPLY_TIME => BizAgentDateUtil::getCurrentDateTime(),
        BizAgentConst::DEF_IF_CL_SERVICE_ID => $this->serviceId,
        BizAgentConst::DEF_IF_CL_RETCODE => BizAgentConst::DEF_IF_CL_RETCODE_NG,
        BizAgentConst::DEF_IF_CL_MESSAGE => $message
    );

    $this->rspData = $rspArray;
  }

  /**
   * 応答データ返却（連想配列）
   *
   * 正常時：領収書印刷用データ
   * 異常時：エラーデータ
   *
   * @return Array 応答データ（連想配列）
   */
  public function getRspdata() {
    return $this->rspData;
  }

  /* 収納取引情報 */
  public function setPaymentTransactionData($data) {
    $this->paymentTransactionData = $data;
  }

  /* レシート情報 */
  public function getReceiptData() {
    return $this->receiptData;
  }

  /* 用紙情報 */
  public function getFormData() {
    return $this->formData;
  }

}