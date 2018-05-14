<?php
/**
 * BizShopInfoMapSelectController class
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
use App\Model\BizShopInfoMapSelect;
use App\Utils\BizAgentStringUtil;
use Cake\Core\Exception\Exception;
use Cake\Core\Configure;
use Cake\Log\Log;
use App\Utils\BizAgentLogUtil;
use Cake\I18n\I18n;
use Cake\Network\Exception\NotFoundException;
use App\Utils\BizShopInfoMapSelectConst;


class BizShopInfoMapSelectController extends AppController {
  public function mapSelect() {
    // POSTのデータ取得
    $data = $this->request->data;

    // 応答を自動編集しない。デフォルトレイアウトを使用しないに設定
    $this->autoRender = false;
    $this->viewBuilder()->autoLayout(false);

    // モデルクラス生成
    $BizShopInfoMapSelect = new BizShopInfoMapSelect();

    // 検索処理実行
    $xmlString = $BizShopInfoMapSelect->mapSelect($data);

	//XML出力
    echo $xmlString;
  }

}