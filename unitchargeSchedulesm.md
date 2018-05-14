<?php
/**
 * UnitChargeSchedules class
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

/**
 * DBアクセス（手数料単価）
 *
 */
class UnitChargeSchedules extends BizAgentModel{
  /**
   * 指定した会社の有効な最新の手数料単価を取得
   * @param object $conn DBへの接続
   * @param string $company_id 会社コード
   * @return 指定した端末IDの端末情報
   */
  public function getUnitChargeByCompanyId($conn,$company_id){

    $sql  = "SELECT unit_charge ";
    $sql .= "FROM unit_charge_schedules ";
    $sql .= "WHERE company_id = :company_id ";
    $sql .= "AND current_date >= application_start_date ";
    $sql .= "AND current_date <= application_end_date ";

    $params = array(
        ':company_id' => $company_id
    );

    $result = BizPayDBCommon::selectQuery($conn, $sql, $params, $this->terminal_id);

    return $result;
  }

}
