<?php

/**
 * BizPaySyschkStart class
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
use App\Log\Engine\BizagentLog;

/**
 * 店舗端末接続登録(MODEL)
 */
class BizPaySyschkStart extends BizAgentModel {
  /**
   * 店舗端末接続登録処理
   * @param array $requestData リクエストパラメータ
   * @return 実際の応答
   */
  public function viewServiceType($requestData) {

    // ログ開始
    BizAgentLogUtil::logDebug ( 'start viewServiceType', $this->terminal_id );
    BizAgentLogUtil::logInfo ( 'start System Check', $this->terminal_id);
    BizAgentLogUtil::logDebug ( 'PARAMS: '. BizAgentStringUtil::AssociateArrayToString($requestData), $this->terminal_id);

    ////////////////////////////////////////
    // バリデーションチェック
    ////////////////////////////////////////

    // バリデーションチェック(端末IDチェック)
    $validation = new BizPayValidation ( $requestData );
    $tid_error = $validation->chkRequire ( $requestData );
    // 送信日時をチェック
    $sendtime_error = $validation->chkSendTime ( $requestData );
    // バリデーション結果をマージ
    $errors = array_merge ( $tid_error, $sendtime_error );

    if (! empty ( $errors )) {
      // 発生したエラーメッセージをログに出力し、結果をfalse（失敗）とする。
      BizAgentLogUtil::logError ( 'Validation NG', $this->terminal_id );
      BizAgentLogUtil::logError ( print_r ( $errors, true ), $this->terminal_id );
      foreach ( $errors as $msg ) {
        $messages [] = implode ( '', $msg );
      }
      $ret_val = implode ( '', $messages );

      $rsp = $this->editErrorResponse ( $ret_val );
      return $rsp;
    }


    /////////////////////////////////////////////////////
    // 端末マスタから、端末の利用開始可否をチェックする。
    /////////////////////////////////////////////////////

    // DBコネクションを取得
    $conn = BizPayDBCommon::getConnection ($this->terminal_id);
    if ($conn === false) {
      // 接続エラー
      $rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_DB_CONNECT' ) );
      return $rsp;
    }

    // トランザクション開始
    $ret_tran = BizPayDBCommon::startTransaction ( $conn, $this->terminal_id );
    if (!$ret_tran) {
      $rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_START_TRANSACTION' ) );
      return $rsp;
    }

    $terminalInfo = new TerminalInfo($requestData);

    try {
      $service_info = $terminalInfo->getServiceInfo($conn);
      if (! $service_info) {
        $rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_NO_TERMINAL' ) );
        return $rsp;
      }
    } catch (\PDOException $pdoEx ) {
      BizAgentLogUtil::logError('端末情報取得時（getServiceInfo）にエラー', $this->terminal_id);
      $rsp = $this->editErrorResponse ( $pdoEx->getMessage() );
      BizAgentLogUtil::logError($pdoEx->getTraceAsString(), $this->terminal_id);
      return $rsp;
    }

    // 取得した値に応じてservice-typeを決定する。
    $service_type = $this->getServiceType($service_info);

    /////////////////////////////////////////////////////
    // 端末使用履歴テーブルに登録する。
    /////////////////////////////////////////////////////

    $terminalRunningHistory = new TerminalsRunningHistoryInfo($requestData);

    try {
      $ret = $terminalRunningHistory->insertStart($conn, $service_info, $requestData);
      if ($ret === false) {
        BizAgentLogUtil::logError ('端末接続登録時（insertStart）にエラー', $this->terminal_id );
        $rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_LOG, 'MSG_INSERT_ERROR_TERMINAL_RUNNING_HISTORY' ) );
        BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
        return $rsp;
      }
    } catch (\PDOException $pdoEx) {
      BizAgentLogUtil::logError ('端末接続登録時（insertStart）にエラー', $this->terminal_id );
      $rsp = $this->editErrorResponse ( $pdoEx->getMessage(), $this->terminal_id );
      BizAgentLogUtil::logError($pdoEx->getTraceAsString(), $this->terminal_id);
      BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
      return $rsp;
    }

    /////////////////////////////////////////////////////
    // 応答を返す。
    /////////////////////////////////////////////////////

    $ret_trans = BizPayDBCommon::endTransaction ( $conn, $this->terminal_id );
    if (!$ret_tran) {
      $rsp = $this->editErrorResponse ( __d ( BizAgentConst::DEF_MSG_DOMAIN_DISPLAY, 'MSG_FAIL_END_TRANSACTION' ) );
      BizPayDBCommon::abortTransaction ( $conn, $this->terminal_id );
      return $rsp;
    }
    BizAgentLogUtil::logDebug ('REPLY From BizServer: '.$service_type, $this->terminal_id);
    BizAgentLogUtil::logInfo ('end BizPaySyschkStart'.$service_type, $this->terminal_id);

    return $service_type;

  }

  /**
   * 端末マスタのデータから
   * 返信するservice-typeの値を設定する。
   *
   * @param array $data 端末マスタからのデータ
   * @return string service-typeの文字列
   */
  private function getServiceType($data) {
    $slip = '0';
    $num_pay = '0';
    $prepaid = '0';

    if ($data[BizAgentTableConst::DEF_TERMINAL_SLIP_TYPE]) {
      $slip = '1';
    }

    if ($data[BizAgentTableConst::DEF_TERMINAL_NUM_TYPE]) {
      $num_pay = '1';
    }

    if ($data[BizAgentTableConst::DEF_TERMINAL_PREPAID_TYPE]) {
      $prepaid = '1';
    }

    $ret = 'service-type='.$slip.$num_pay.$prepaid;

    return $ret;

  }

  /**
   * エラー時の処理
   * @param string $message エラーログに表示するメッセージ
   * @return boolean 偽を返す。
   */
  private function editErrorResponse ($message) {
    BizAgentLogUtil::logError ( "ERROR: " . $message, $this->terminal_id );
    return false;
  }
}