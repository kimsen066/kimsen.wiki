<?php

/**
 * BizPayOrderPrint class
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
use Cake\Log\Log;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentTableConst;
use App\Utils\BizAgentDateUtil;
use App\Utils\BizAgentXmlUtil;

/**
 * 収納代行票出力（MODEL）
 */
class BizPayOrderPrint extends BizAgentModel {
  private $type102code0;
  private $type500code1;
  private $type501code10;
  private $type501code20;
  private $type501code30;
  private $type501code40;
  private $type502code20;
  private $type502code21;

  /**
   * 収納代行票データ取得
   *
   * @param Array $requestData
   * @return Array 応答データ
   */
  public function orderPrint($requestData) {
    BizAgentLogUtil::logInfo ( 'start BizPayOrderPrint.orderPrint', $this->terminal_id );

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
      BizAgentLogUtil::logWarning ( print_r ( $errors, true ), $this->terminal_id );

      //foreach ( $errors as $msg ) {
      //  $messages [] = implode ( '', $msg );
      //}
      //$ret_val = implode ( '', $messages );

      //$rsp = $this->editErrorResponse ( $ret_val );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          true );
      return $rsp;
    }

    // DBコネクションを取得
    $conn = BizPayDBCommon::getConnection ();
    if ($conn === false) {
      // 接続エラー
      //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          false );
      return $rsp;
    }

    // 注文管理IDでレシート情報を取得する。
    try {
      $receipt_info = new ReceiptInfo ( $requestData );
      $receiptData = $receipt_info->getReceiptByTransactionId( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
      if (! $receiptData) {
      	BizAgentLogUtil::logError ( "レシート情報検索無(getReceiptByOrderSerial) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

      	//$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_RECEIPT' ) );
      	$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（４７）",
      			false );
      	return $rsp;
      }
    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "レシート情報検索でエラー(getReceiptByOrderSerial) " . $pdoEx->getMessage (), $this->terminal_id );
      //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_RECEIPT' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（４７）",
          false );
      return $rsp;
    }

    // 取引IDで収納取引情報を取得する。
    try {
      $paymentTransaction = new PaymentTransactionInfo ( $requestData );
      $paymentTransactionData = $paymentTransaction->getPaymentTransactionByTorihikiId ( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
      if (! $paymentTransactionData) {
      	BizAgentLogUtil::logError ( "収納取引無(getPaymentTransactionByTorihikiId) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );
      	$rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
      			false );
        //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_PAYMENT_TRANSACTION' ) );
        return $rsp;
      }
    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "収納取引情報検索でエラー(getPaymentTransactionByTorihikiId) " . $pdoEx->getMessage (), $this->terminal_id );
      //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_PAYMENT_TRANSACTION' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          false );
      return $rsp;
    }

    $ret_tran = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
    if (!$ret_tran) {
      //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_START_TRANSACTION' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          false );
      return $rsp;
    }

    // レシート情報の受付票印刷部分を更新する。
    try {
      $retUpdate = $receipt_info->updateReceiptForTicketPrint ( $conn, $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );
      if (! $retUpdate) {
      	BizAgentLogUtil::logError ( "レシート更新でエラー(updateReceiptForTicketPrint) " . $requestData [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

        BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
        //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_UPDATE_RECEIPT' ) );
        $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（４８）",
        		false );
        return $rsp;
      }
    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "レシート更新でエラー(updateReceiptForTicketPrint) " . $pdoEx->getMessage (), $this->terminal_id );
      //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_UPDATE_RECEIPT' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（４８）",
          false );
      return $rsp;
    }

    // 汎用コードマスタから文言取得
    $generalCodeInfo = new GeneralCodeInfo ( $requestData );

    // 汎用コードマスタデータ格納領域
    try {
      // 収納代行で使用するマスタを読み込み
      if ($requestData[BizAgentConst::DEF_IF_CL_SERVICE_ID] == BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT) {
        $this->type102code0 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '102', '0' );
        if ($this->type102code0 === false) {
          BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[102][0]', $this->terminal_id  );
        }
        $this->type501code30 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '501', '30' );
        if ($this->type501code30 === false) {
          BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[501][30]', $this->terminal_id  );
        }
      }

      $this->type500code1 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '500', '1' );
      if ($this->type500code1 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[500][1]', $this->terminal_id  );
      }
      $this->type501code10 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '501', '10' );
      if ($this->type501code10 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[501][10]', $this->terminal_id  );
      }
      $this->type501code20 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '501', '20' );
      if ($this->type501code20 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[501][20]', $this->terminal_id  );
      }
      $this->type501code40 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '501', '40' );
      if ($this->type501code40 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[501][40]', $this->terminal_id  );
      }
      $this->type502code20 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '20' );
      if ($this->type502code20 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][20]', $this->terminal_id  );
      }
      $this->type502code21 = $generalCodeInfo->getGeneralCodeByTypeAndCode ( $conn, '502', '21' );
      if ($this->type502code21 === false) {
        BizAgentLogUtil::logWarning ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_DATA_GENERALCODE' ) . '[502][21]', $this->terminal_id  );
      }
    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "汎用コードマスター検索でエラー(getGeneralCodeByTypeAndCode) " . $pdoEx->getMessage (), $this->terminal_id );
      //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_DATA_GENERALCODE' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          false );
      return $rsp;
    }

    $ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
    if (!$ret_tran) {
      //$rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
      $rsp = $this->editSystemErrorResponseForAjax(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          false );
      BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
      return $rsp;
    }

    // 応答データを編集する。
    $rsp = $this->editNormalResponse ( $requestData, $receiptData, $paymentTransactionData );

    BizAgentLogUtil::logInfo ( 'end   BizPayOrderPrint.orderPrint', $this->terminal_id );

    // 成功時の応答を返す。
    print $rsp;
  }

  /**
   * 正常応答編集
   */
  private function editNormalResponse($request, $receipt, $paytrans) {
    $stampMsg = '';
    if ($paytrans [BizAgentTableConst::DEF_PAY_TRAN_STAMP_FLG] === BizAgentConst::DEF_STAMP_FLAG_ON) {
      $stampMsg = $this->checkAndGetArray ( $this->type501code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM6 );
    }

    // 戻り値準備
    $rsp = array (
        BizAgentConst::DEF_IF_CL_RETCODE => BizAgentConst::DEF_IF_CL_RETCODE_OK,
        BizAgentConst::DEF_IF_CL_MESSAGE => '',
        BizAgentConst::DEF_IF_CL_TERMINAL_ID => $this->terminal_id,
    	BizAgentConst::DEF_IF_CL_REPLY_TIME => $request [BizAgentConst::DEF_IF_CL_SEND_TIME],
        BizAgentConst::DEF_IF_CL_SERVICE_ID => $request [BizAgentConst::DEF_IF_CL_SERVICE_ID],
        BizAgentConst::DEF_IF_CL_ORDER_SERIAL => $request [BizAgentConst::DEF_IF_CL_ORDER_SERIAL],
        BizAgentConst::DEF_IF_CL_TORIHIKI_ID => $request [BizAgentConst::DEF_IF_CL_TORIHIKI_ID],

//         BizAgentConst::DEF_IF_CL_LOGO => '',
        BizAgentConst::DEF_IF_CL_TITLE => $this->checkAndGetArray ( $this->type501code10, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ),
        BizAgentConst::DEF_IF_CL_CHAIN_NAME => $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_CHAIN_NAME],
        BizAgentConst::DEF_IF_CL_SHOP_NAME => $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_STORE_NAME],
        BizAgentConst::DEF_IF_CL_SERVICE_NAME => $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_SERVICE_TYPE_NAME],
        BizAgentConst::DEF_IF_CL_REQUEST_TIME1 => $this->checkAndGetArray ( $this->type501code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ),
        BizAgentConst::DEF_IF_CL_REQUEST_TIME2 => $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_REQUEST_DATETIME],
        BizAgentConst::DEF_IF_CL_REQUEST_TIME3 => '　',
        BizAgentConst::DEF_IF_CL_LIMIT_TIME1 => $this->checkAndGetArray ( $this->type501code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2 ),
        BizAgentConst::DEF_IF_CL_LIMIT_TIME2 => $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_LIMIT_DATETIME],
        BizAgentConst::DEF_IF_CL_LIMIT_TIME3 => '　',
        BizAgentConst::DEF_IF_CL_EDIT_SITE_NAME => $this->checkAndGetArray ( $this->type501code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM3 ) . $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TENANT_NAME],
        BizAgentConst::DEF_IF_CL_EDIT_SYOHIN_NAME => $this->checkAndGetArray ( $this->type501code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 ) . $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_GOODS_NAME],
        BizAgentConst::DEF_IF_CL_G_SYOHIN_KINGAKU => $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TOTAL_AMOUNT],
        BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO1 => '',
        BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO2 => '',
        BizAgentConst::DEF_IF_CL_STAMP_MESSAGE => $stampMsg,
    	BizAgentConst::DEF_IF_CL_STAFF_MESSAGE1 => $this->checkAndGetArray ( $this->type501code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM1 ),
        BizAgentConst::DEF_IF_CL_STAFF_MESSAGE5 => $this->checkAndGetArray ( $this->type501code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM4 ),
        BizAgentConst::DEF_IF_CL_STAFF_MESSAGE2 => $this->checkAndGetArray ( $this->type501code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM3 ),
        BizAgentConst::DEF_IF_CL_STAFF_MESSAGE3 => $this->checkAndGetArray ( $this->type501code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM2 ),
        BizAgentConst::DEF_IF_CL_STAFF_MESSAGE4 => $this->checkAndGetArray ( $this->type501code40, BizAgentTableConst::DEF_GENERAL_CODE_ITEM5 ),
        BizAgentConst::DEF_IF_CL_BARCODE => $receipt [BizAgentTableConst::DEF_RECEIPTS_COLUMN_TICKET_BARCODE]
    );

    // プリペイドと収納代行で返す値が異なる個所を指定
    if ($request[BizAgentConst::DEF_IF_CL_SERVICE_ID] == BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
      // プリペイドの場合
      $rsp[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO1] = $this->checkAndGetArray ( $this->type501code20, BizAgentTableConst::DEF_GENERAL_CODE_ITEM8 ) . '　　'.$paytrans [BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO];
    } elseif ($request[BizAgentConst::DEF_IF_CL_SERVICE_ID] == BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT && $paytrans[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE] == BizAgentConst::DEF_IF_PPL_AGENT_CODE_ECON) {
      // 収納代行（ECON）の場合
      $rsp[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO1] = $this->checkAndGetArray ( $this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM7 ) . '　　　　'. $paytrans [BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO];
      $rsp[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO2] = $this->checkAndGetArray ( $this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM8 ) . '　　　'. $paytrans [BizAgentTableConst::DEF_PAY_TRAN_CONFIRMATION_NO];
    } else {
      // 収納代行（DSK）の場合
      $rsp[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO1] = $this->checkAndGetArray ( $this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM5 ) . '　　　'. $paytrans [BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO];
      $rsp[BizAgentConst::DEF_IF_CL_EDIT_INPUT_NO2] = $this->checkAndGetArray ( $this->type502code21, BizAgentTableConst::DEF_GENERAL_CODE_ITEM6 ) . '　　　'. $paytrans [BizAgentTableConst::DEF_PAY_TRAN_CONFIRMATION_NO];
    }

    $xmlUtil = new BizAgentXmlUtil ();
    $rsp = $xmlUtil->makeArrayToXml ( $rsp, BizAgentConst::DEF_IF_CL_ROOT);

    BizAgentLogUtil::logInfo ( "応答: " . $rsp, $this->terminal_id );
    return $rsp;
  }
  /**
   * エラー応答編集
   */
  private function editErrorResponse($message) {
    $rspArray = array (
        BizAgentConst::DEF_IF_CL_RETCODE => BizAgentConst::DEF_IF_CL_RETCODE_NG,
        BizAgentConst::DEF_IF_CL_MESSAGE => $message
    );

    $xmlUtil = new BizAgentXmlUtil ();
    $rsp = $xmlUtil->makeArrayToXml ( $rspArray, BizAgentConst::DEF_IF_CL_ROOT);

    BizAgentLogUtil::logError ( "応答: " . $rsp, $this->terminal_id );

    return $rsp;
  }

}