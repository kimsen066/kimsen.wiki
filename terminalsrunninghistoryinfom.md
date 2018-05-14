<?php
/**
 * TerminalsRunningHistoryInfo class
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

use Cake\Core\Configure;
use Cake\Datasource\ConnectionManager;
use Cake\Log\Log;
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentTableConst;
use App\Utils\BizAgentDateUtil;


/**
 * 端末起動履歴
 *
 */
class TerminalsRunningHistoryInfo extends BizAgentModel{
  /**
   * 店舗端末接続登録
   * @param object $conn DBへの接続
   * @param array $data 端末マスタからのデータ
   * @param array $requestData リクエストデータ
   * @return true（成功） false（失敗）
   */
  public function insertStart($conn, $data, $requestData){
    $sql  = "INSERT ";
    $sql .= "INTO terminals_running_history(";
    $sql .= "terminal_code ";
    $sql .= ", store_code ";
    $sql .= ", power_on_datetime ";
    $sql .= ", power_off_datetime ";
    $sql .= ", terminal_status ";
    $sql .= ") ";
    $sql .= "VALUES ( ";
    $sql .= ":terminal_code ";
    $sql .= ", :store_code ";
    $sql .= ", :power_on_datetime ";
    $sql .= ", NULL ";
    $sql .= ", :terminal_status ";
    $sql .= ")";
    
    $params = array (
        ':terminal_code' => $this->terminal_id,
        ':store_code'    => $data[BizAgentTableConst::DEF_TERMINAL_STORE_ID],
        ':power_on_datetime' => BizAgentDateUtil::createTimeStamp($requestData[BizAgentConst::DEF_IF_CL_SEND_TIME]),
        ':terminal_status' => BizAgentConst::DEF_TERMINAL_STATUS_RUNNING
    );
    
    $result = BizPayDBCommon::executeQuery($conn, $sql, $params, $this->terminal_id);
    
    return $result;
     
  }


}
