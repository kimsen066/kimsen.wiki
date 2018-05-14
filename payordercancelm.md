<?php

/**
 * BizPayOrderCancel class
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
use App\Utils\Communication;
use App\Utils\BizAgentTrainingMode;
use App\Utils\BizAgentGetURL;

/**
 * 支払要求取消依頼（MODEL）
 */
class BizPayOrderCancel extends BizAgentModel {

  /**
   * 支払要求取消依頼実行
   *
   * @param Array $data
   *        	リクエストパラメータ
   * @return 応答配列
   */
  public function orderCancel($data) {

    //////////////////////////////////////////////////
    // 応答用配列初期化
    //
    /////////////////////////////////////////////////
    $return_array = array ();

    $ret_val = '';
    $messages = array ();

    // トレーニングモード
    $trainingMode = false;

    BizAgentLogUtil::logInfo ( 'start BizPayOrderCancel.orderCancel', $this->terminal_id );
    ///////////////////////////////////////////////
    //
    // バリデーションチェック
    //
    ///////////////////////////////////////////////

    BizAgentLogUtil::logDebug ( 'start CHECK Validation', $this->terminal_id );
    $validation = new BizPayValidation ( $data );

    // 端末ID有無をチェック
    $tid_error = $validation->chkRequire ( $data );
    // サービス識別、注文管理番号、取引IDをチェック
    $main_error = $validation->chkRequireMainParams ( $data );
    // バリデーション結果をマージ
    $errors = array_merge ( $tid_error, $main_error );
    if (empty ( $errors )) {
      // エラーがなかったことをログに出力して結果をtrue（成功）とする。
      BizAgentLogUtil::logDebug ( 'Validation OK', $this->terminal_id );
    } else {
      // 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
      BizAgentLogUtil::logDebug ( 'Validation NG', $this->terminal_id );
      BizAgentLogUtil::logWarning ( print_r ( $errors, true ), $this->terminal_id );

      //foreach ( $errors as $msg ) {
      //  $messages [] = implode ( '', $msg );
      //}
      //$ret_val = implode ( '<br>', $messages );

      //$return_array = $this->editErrorResponse ( $data, $ret_val );
      $return_array = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          true );
      return $return_array;
    }

    ///////////////////////////////////////////////
    //
    // バリデーション終了。
    // これ以降はバリデーション成功時の処理。
    //
    ///////////////////////////////////////////////

    BizAgentLogUtil::logDebug ( 'end CHECK Validation', $this->terminal_id );

    ///////////////////////////////////////////////
    //
    // 取引情報取得
    //
    ///////////////////////////////////////////////

    BizAgentLogUtil::logInfo ( 'start Get Payment Transaction Info', $this->terminal_id );

    $conn = BizPayDBCommon::getConnection ($this->terminal_id);
    if ($conn === false) {
      // 接続エラー
      //$rsp = $this->editErrorResponse ( $pin, $inputNo1, $inputNo2, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' ) );
      $rsp = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
          false );
      return $rsp;
    }

    // 取引情報を取得する。
    $paymentTransaction = new PaymentTransactionInfo ( $data );
    try {
      $payment_info = $paymentTransaction->getPaymentTransactionByTorihikiId ( $conn, $data [BizAgentConst::DEF_IF_CL_TORIHIKI_ID] );

      // 取引情報が存在しない場合はエラーメッセージを返す。
      if ($payment_info === false) {
        BizAgentLogUtil::logError ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'PAYMENT_TRANSACTION_INFO_NULL' ) . $data [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );
        //$return_array = $this->editErrorResponse ( $data, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'PAYMENT_TRANSACTION_INFO_NULL' ) );
        //return $return_array;
        $rsp = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（３７）",
            false );
        return $rsp;
      }
    } catch ( \PDOException $pdoEx ) {
      BizAgentLogUtil::logError ( "収納取引情報検索でエラー(getPaymentTransactionByTorihikiId) " . $pdoEx->getMessage (), $this->terminal_id );
      //$rsp = $this->editErrorResponse ( $data, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAYLOG, 'PAYMENT_TRANSACTION_INFO_NULL' ) );
      $rsp = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（３７）",
          false );
      return $rsp;
    }

    // トレーニングモードの確認
    $trainingMode = BizAgentTrainingMode::isTrainingMode($payment_info[BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_NO], $payment_info[BizAgentTableConst::DEF_PAY_TRAN_CONFIRMATION_NO]);

    // 結果をログに出力する。
    BizAgentLogUtil::logDebug ( BizAgentStringUtil::AssociateArrayToString ( $payment_info ), $this->terminal_id );

    BizAgentLogUtil::logInfo ( 'end Get Payment Transaction Info', $this->terminal_id );

    ///////////////////////////////////////////////
    //
    // ペーパーレス決済サーバーへの支払要求取消電文を作成
    //
    ///////////////////////////////////////////////

    // PPLに渡す処理区分を指定
    $shori_kbn = BizAgentConst::DEF_IF_SYORI_KBN_RECEIVING_AGENT;
    if ($data [BizAgentConst::DEF_IF_CL_SERVICE_ID] == BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
      $shori_kbn = BizAgentConst::DEF_IF_SYORI_KBN_PREPAID;
    }

    // リクエストを配列で取得する。
    $ppl_request = array (
        BizAgentConst::DEF_IF_PPL_TORIHIKI_ID => $data [BizAgentConst::DEF_IF_CL_TORIHIKI_ID],
        BizAgentConst::DEF_IF_PPL_CHAIN_CODE => $payment_info [BizAgentTableConst::DEF_PAY_TRAN_COMPANY_CODE],
        BizAgentConst::DEF_IF_PPL_TENPO_CODE => $payment_info [BizAgentTableConst::DEF_PAY_TRAN_STORE_CODE],
        BizAgentConst::DEF_IF_PPL_TERMINAL_CODE => $this->terminal_id,
        BizAgentConst::DEF_IF_PPL_SYORI_KBN => $shori_kbn,
        BizAgentConst::DEF_IF_PPL_KSTN_TIME => $data [BizAgentConst::DEF_IF_CL_SEND_TIME],
        BizAgentConst::DEF_IF_PPL_ORDER_SERIAL => $data [BizAgentConst::DEF_IF_CL_ORDER_SERIAL],
        BizAgentConst::DEF_IF_PPL_AGENT_CODE => $payment_info [BizAgentTableConst::DEF_PAY_TRAN_PAYMENT_AGENCY_CODE]
    );

    ///////////////////////////////////////////////
    //
    // ペーパーレス決済サーバーへの電文を送信し
    // 結果を受信する。
    //
    ///////////////////////////////////////////////

    $url = '';
    $url = BizAgentGetURL::getOrderCancelURL($data [BizAgentConst::DEF_IF_CL_SERVICE_ID], $trainingMode);

    //if ($data [BizAgentConst::DEF_IF_CL_SERVICE_ID] == BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
    //  $url = Configure::read ( BizAgentConst::DEF_URL_PPL_PID_ORDER_CANCEL );
    //} else {
    //  $url = Configure::read ( 'DEF_URL_PPL_ORDER_CANCEL' );
    //}

    $communication = new Communication ();
    $com_result = $communication->executeCommunication ( $url, $ppl_request );

    // ペーパーレス決済サーバとの接続が成功した場合は、応答をセットする。
    // 失敗したときにエラーを返して終了。
    $ppl_response = array ();
    if ($com_result) {
      $com_array = $communication->getXmlArray ();
      $ppl_response = $com_array [BizAgentConst::DEF_IF_PPL_RESPONSE];
    } else {
      // エラーメッセージをセットする
      //$return_array = $this->editErrorResponse ( $data, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_NO_PPL_COMMUNICATION_ERROR' ) );
      $return_array = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（３８）",
          false );
       // 処理を終了する
      return $return_array;
    }

    ///////////////////////////////////////////////
    //
    // 収納取引テーブルの該当レコードの
    // 収納状態を照会取消にする。
    //
    ///////////////////////////////////////////////

    if ($ppl_response [BizAgentConst::DEF_IF_PPL_RET_CODE] === BizAgentConst::DEF_IF_PPL_RESPONSE_NORMAL) {

      // トランザクション開始
      $ret_tran = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
      if (!$ret_tran) {
        //$rsp = $this->editErrorResponse ( $data, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_START_TRANSACTION' ) );
        $rsp = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
            false );
        return $rsp;
      }

      // 収納取引テーブルの収納状態を照会取消に設定
      try {
        $result_cancel = $paymentTransaction->updatePaymentStatus ( $conn, $data, BizAgentConst::DEF_PAYMENT_STATUS_INQUIRY_CANCEL );
      } catch ( \PDOException $pdoEx ) {
        BizAgentLogUtil::logError ( "収納取引情報更新でエラー(updatePaymentStatus) " . $pdoEx->getMessage (), $this->terminal_id );
        //$rsp = $this->editErrorResponse ( $data, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_PAYMENT_UPDATE_ERROR' ) );
        $rsp = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（３９）",
            false );
        BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
        return $rsp;
      }

      if (!$result_cancel) {
      	BizAgentLogUtil::logError ( "収納取引情報更新で更新できませんでした(updatePaymentStatus) " . $data [BizAgentConst::DEF_IF_CL_TORIHIKI_ID], $this->terminal_id );

        // 失敗した場合はロールバックしエラーメッセージをセットして終了
        BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
        //$return_array = $this->editErrorResponse ( $data, __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAYLOG,  'MSG_PAYMENT_UPDATE_ERROR' ) );
        $return_array = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . "（３９）",
            false );
        return $return_array;
      }

      $ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
      if (!$ret_tran) {
        //$rsp = $this->editErrorResponse ( $data,	__d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
        $rsp = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY'),
            false );
        BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
        return $rsp;
      }



      ///////////////////////////////////////////////
      //
      // ペーパーレス決済サーバーの応答を処理し
      // 画面に返す。
      //
      ///////////////////////////////////////////////
      $return_array = $this->editNormalResponse ( $data );

      // 応答のinfoCodeが0000の時は結果正常として返す。そうでない場合は
      // エラーメッセージを設定
    } else {

      $addString = "";
      $ppl_retcode = $ppl_response [BizAgentConst::DEF_IF_PPL_RET_CODE];
      switch ($ppl_retcode) {

      		// infocode : DBエラー
      	case BizAgentConst::DEF_INFOCODE_DB_ERROR: // "1000";
      		{
				$addString = "（４１）";
      			break;
      		}
      		// infocode : アクセスエラー
      	case BizAgentConst::DEF_INFOCODE_ACCESS_ERROR: // "1001";
      		{
      			$addString = "（４２）";
      			break;
      		}
      		// infocode : パラメータエラー
      	case BizAgentConst::DEF_INFOCODE_PARAM_ERROR: // "1002";
      		{
      			$addString = "（４３）";
      			break;
      		}
      		// infocode : 該当注文データ無し
      	case BizAgentConst::DEF_INFOCODE_NOT_EXISTS_ERROR: // "1003";
      		{
      			$addString = "（４４）";
      			break;
      		}
      		// infocode : 該当注文データ無し
      	case '':
      			{
      				$addString = "（４０）";
      				break;
      			}
      	default :
      		{
      			$addString = "（４５）";
      			break;
      		}
      }


      BizAgentLogUtil::logWarning ( 'Response Error: PPL Response:   ' . $ppl_response [BizAgentConst::DEF_IF_PPL_RET_CODE] , $this->terminal_id );
      //$return_array = $this->editErrorResponse ( $data, $ppl_response [BizAgentConst::DEF_IF_PPL_CANCEL_INFO_OUTPUT][BizAgentConst::DEF_IF_PPL_INFO] );
      $return_array = $this->editSystemErrorResponse(__d(BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_SYSTEM_ERROR_NOTIFY') . $addString,
      		false );

    }

    BizAgentLogUtil::logInfo ( 'end   BizPayOrderCancel.orderCancel', $this->terminal_id );

    // 応答を返して処理を終了する。
    return $return_array;
  }

  /**
   * 正常応答編集
   */
  private function editNormalResponse($requestData) {
    $rspData = $requestData;

    // 入力番号を初期化する。
    $rspData[BizAgentConst::DEF_IF_CL_INPUT_NO1] = '';
    $rspData[BizAgentConst::DEF_IF_CL_INPUT_NO2] = '';
    $rspData[BizAgentConst::DEF_IF_CL_PIN_NO] = '';

    $rspData [BizAgentConst::DEF_INTERNAL_RET_CODE] = BizAgentConst::DEF_INTERNAL_RET_CODE_OK;
    $rspData [BizAgentConst::DEF_IF_CL_MESSAGE] = __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_READ_BARCORD_OR_TENKEY' );
    $rspData [BizAgentConst::DEF_IF_CL_TOP_PAGE] = Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE );

    // 戻り値準備
    $rsp = array (
        BizAgentConst::DEF_IF_CL_RESPONSE => $rspData
    );

    return $rsp;
  }
  /**
   * エラー応答編集
   */
  private function editErrorResponse($requestData, $message) {
    $rspData = $requestData;

    $rspData [BizAgentConst::DEF_INTERNAL_RET_CODE] = BizAgentConst::DEF_INTERNAL_RET_CODE_NG;
    $rspData [BizAgentConst::DEF_IF_CL_MESSAGE] = $message;
    $rspData [BizAgentConst::DEF_IF_CL_TOP_PAGE] = Configure::read ( BizAgentConst::DEF_URL_MP80_TOP_PAGE );

    // 戻り値準備
    $rsp = array (
        BizAgentConst::DEF_IF_CL_RESPONSE => $rspData
    );

    return $rsp;
  }
}