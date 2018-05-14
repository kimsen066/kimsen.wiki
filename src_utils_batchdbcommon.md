<?php

/**
 * BizAgentDBCommon class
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
namespace App\Utils;

use Cake\Core\Configure;
use Cake\Datasource\ConnectionManager;
use Cake\Datasource\Exception\MissingDatasourceConfigException;
use Cake\Log\Log;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use Cake\Database\Cake\Database;

/**
 * DBアクセス（共通）
 */
class BatchDBCommon {

  /**
   * DBへの接続を実行
   *
   * @param string 端末ID 不要な場合は指定無 可能
   *
   * @return object DBへの接続オブジェクト,エラー発生時はfalse
   */
  public static function getConnection($userId = '') {
    // CakePHPでのDBへの接続名を指定
    $db_conn = 'default';
    $conn = null;
    // DBへの接続を実行
    BizAgentLogUtil::logDebug ( "start BatchBCommon.getConnection($db_conn)", $userId );
    try {
      $conn = ConnectionManager::get ( $db_conn );
      // 接続を確認
      $sql = "SELECT 1";
      $ret = $conn->execute ( $sql, [ ] )->fetch ( 'assoc' );
    } catch ( \PDOException $e ) {
      BizAgentLogUtil::logDebug ("BatchDBCommon.getConnection :" . $e->getMessage (), $userId );
      return false;
    }
    BizAgentLogUtil::logDebug ( "end BatchDBCommon.getConnection($db_conn)", $userId );

    // クエリログ出力準備
    // ---- ログ出力が膨大になるため削除
    //$conn->logQueries ( true );

    // DBへの接続を返す。
    return $conn;
  }

  /**
   * トランザクションの開始<BR>
   * 戻り値：成功した場合に TRUE を、失敗した場合に FALSE を返します。<BR>
   *
   * @param object コネクション
   * @param string 端末ID,指定無しも可能
   * @return boolean startTransactionの戻り値
   */
  public static function startTransaction($conn, $userId = '') {
    BizAgentLogUtil::logDebug ( "START BatchDBCommon.startTransaction", $userId);
    $result = true;
    try {
      if (! $conn->inTransaction ()) {
        $conn->begin ();
      } else {
        BizAgentLogUtil::logDebug ( "Transaction is already started...", $userId);
      }
    } catch ( \PDOException $e ) {
      BizAgentLogUtil::logError ("BatchDBCommon.startTransaction :" .  $e->getMessage (), $userId);
      $result = false;
    }
    BizAgentLogUtil::logDebug ( "END BatchDBCommon.startTransaction result=" . $result, $userId);
    return $result;
  }

  /**
   * トランザクションの終了処理<BR>
   * トランザクションをコミットする。<BR>
   * 戻り値：成功した場合に TRUE を、失敗した場合に FALSE を返します。<BR>
   *
   * @param object コネクション
   * @param string 端末ID, 指定無しも可能
   * @return boolean commitの戻り値
   */
  public static function endTransaction($conn, $userId = '') {
    BizAgentLogUtil::logDebug ( "START BatchDBCommon.endTransaction", $userId );

    $result = true;
    try {
      $result = $conn->commit ();
    } catch ( \PDOException $e ) {
      BizAgentLogUtil::logError ("BatchDBCommon.endTransaction :" .  $e->getMessage (), $userId);
      $result = false;
    }

    BizAgentLogUtil::logDebug ( "END BatchDBCommon.endTransaction result=" . $result, $userId );
    return $result;
  }

  /**
   * トランザクションの中断<BR>
   * トランザクションをロールバックする。<BR>
   * 戻り値：成功した場合に TRUE を、失敗した場合に FALSE を返します。<BR>
   *
   * @param object コネクション
   * @param string 端末ID,指定無しも可能
   * @return boolean commitの戻り値
   */
  public static function abortTransaction($conn, $userId = '') {
    BizAgentLogUtil::logDebug ( "START BatchDBCommon.abortTransaction", $userId);
    $result = true;
    try {
      $result = $conn->rollBack ();
      BizAgentLogUtil::logDebug ( "rollBack [" . $result . "]", $userId);
    } catch ( \PDOException $e ) {
      BizAgentLogUtil::logWarning ("BatchDBCommon.abortTransaction :" .  $e->getMessage (), $userId);
      $result = false;
    }

    BizAgentLogUtil::logDebug ( "END BatchDBCommon.abortTransaction result=" . $result, $userId);
    return $result;
  }

  /**
   * 参照実行(1件) <BR>
   * SQLのSELECT文を実行する。<BR>
   *
   * @param object コネクション
   * @param string SQL文
   * @param mixed パラメータ（連想配列）/文字列/無
   * @param string 端末ID, 指定無しも可能
   * @return 正常：参照結果の連想配列、異常（データ無）:false
   *
   */
  public static function selectQuery($conn, $sql, $params, $userId = '') {

    BizAgentLogUtil::logDebug ( "SQL   : " . $sql, $userId);
    if (isset($params)) {
   		BizAgentLogUtil::logDebug ( "PARAM : " . BizAgentStringUtil::AssociateArrayToString($params), $userId);
    }

    $result = $conn->execute($sql,$params)
    ->fetch('assoc');

    if ($result === false) {
      BizAgentLogUtil::logDebug ( "BatchDBCommon RESULT: []", $userId);
    } else {
      BizAgentLogUtil::logDebug ( "BatchDBCommon RESULT: " . BizAgentStringUtil::AssociateArrayToString($result), $userId);
    }

    return $result;
  }

  /**
   * 参照実行(全件) <BR>
   * SQLのSELECT文を実行する。<BR>
   *
   * @param object コネクション
   * @param string SQL文
   * @param array パラメータ（連想配列）
   * @param string 端末ID, 指定無しも可能
   * @return 正常：参照結果の連想配列、異常（データ無）:false
   *
   */
  public static function selectAllQuery($conn, $sql, $params, $userId = '') {

    BizAgentLogUtil::logDebug ( "BatchDBCommon SQL   : " . $sql, $userId);
    if (isset($params)) {
   		BizAgentLogUtil::logDebug ( "BatchDBCommon PARAM : " . BizAgentStringUtil::AssociateArrayToString($params), $userId);
    }

    $result = $conn->execute($sql,$params)
    ->fetchAll('assoc');

    if ($result === false) {
      BizAgentLogUtil::logDebug ( "BatchDBCommon RESULT: []", $userId);
    } else {
      BizAgentLogUtil::logDebug ( "BatchDBCommon RESULT: " . BizAgentStringUtil::AssociateDuplicateArrayToString($result), $userId);
    }

    return $result;
  }

  /**
   * 変更実行 <BR>
   * SQLのINSERT/UPDATE/DELETEの変更文を実行する。<BR>
   *
   * @param object コネクション
   * @param string SQL文
   * @param array パラメータ（連想配列）
   * @param string 端末ID, 指定無しも可能
   * @return 正常：参照結果の連想配列、異常（データ無）:false
   *
   */
  public static function executeQuery($conn, $sql, $params, $userId = '') {

    BizAgentLogUtil::logDebug ( "BatchDBCommon SQL   : " . $sql, $userId);
    if (isset($params)) {
   		BizAgentLogUtil::logDebug ( "BatchDBCommon PARAM : " . BizAgentStringUtil::AssociateArrayToString($params), $userId);
    }

    $result = $conn->execute($sql,$params);

    BizAgentLogUtil::logDebug ( "BatchDBCommon RESULT: " . $result->rowCount(), $userId);

    return $result;
  }

}
