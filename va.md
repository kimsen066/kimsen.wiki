<?php

/**
 * BizPayValidation class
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
use Cake\Validation\Validator;
use Cake\Log\Log;
use App\Utils\StringUtil;
use App\Utils\BizAgentStringUtil;
use App\Utils\BizAgentLogUtil;
use App\Utils\BizAgentConst;

/**
 * バリデーション処理
 */
class BizPayValidation extends BizAgentModel {

  /**
   * パラメータの必須項目のチェック
   *
   * @param array $data
   *        	チェックするパラメータ<br>
   *        	形式：<br>
   *        	array(パラメータ名 => パラメータ値, ...）
   *
   * @return bool 必須項目名のパラメータが存在し値が存在すればtrue、そうでない場合はfalseを返す。
   */
  public function chkRequire($data) {
    // ログ開始
    BizAgentLogUtil::logDebug ( 'start chkRequire', $this->terminal_id );
    BizAgentLogUtil::logDebug ( BizAgentStringUtil::AssociateArrayToString ( $data ), $this->terminal_id );

    $validator = new Validator ();
    $name = BizAgentConst::DEF_IF_CL_TERMINAL_ID;

    // エラーメッセージ一覧
    $NO_TERMINAL_ID = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_TERMINAL_ID' );
    $NO_TERMINAL_ID_VAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_TERMINAL_ID_VAL' );
    $INVALID_TERMINAL_ID_LENGTH = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'INVALID_TERMINAL_ID_LENGTH' );

    // 指定したパラメータが必ず存在し、値を持つことを確認する。
    $validator->requirePresence ( $name, true, $NO_TERMINAL_ID )
          ->notEmpty ( $name, $NO_TERMINAL_ID_VAL )
          ->add ( $name, 'valid_terminalid_length', [
            'rule' => [
            'lengthBetween',
            BizAgentConst::DEF_LENGTH_TERMINAL_ID,
            BizAgentConst::DEF_LENGTH_TERMINAL_ID
        ],
        'message' => $INVALID_TERMINAL_ID_LENGTH
    ] );

    // 発生したエラーメッセージの一覧を取得する。
    $result = $validator->errors ( $data );

    // 結果を返す
    BizAgentLogUtil::logDebug ( 'end chkRequire', $this->terminal_id );
    return $result;
  }

  /**
   * 渡されたリクエストパラメータのサービス識別、注文管理番号、取引IDのチェックを行う
   *
   * @param array array  	リクエストパラメータ
   * @param boolean サービス種別チェックの有無。デフォルト有
   * @return エラーメッセージ一覧。なければ正常
   */
  public function chkRequireMainParams($data, $needServiceId = true) {
    // ログ開始
    BizAgentLogUtil::logDebug ( 'start chkRequireMainParams', $this->terminal_id );
    BizAgentLogUtil::logDebug ( BizAgentStringUtil::AssociateArrayToString ( $data ), $this->terminal_id );

    // 項目名指定
    $service_id = BizAgentConst::DEF_IF_CL_SERVICE_ID;
    $order_serial = BizAgentConst::DEF_IF_CL_ORDER_SERIAL;
    $torihiki_id = BizAgentConst::DEF_IF_CL_TORIHIKI_ID;

    // サービス識別で許可する値の一覧を設定
    $service_id_list = array (
        BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID,
        BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT
    );

    // //////////////////////////////////////////////////
    // エラーメッセージ一覧
    // //////////////////////////////////////////////////
    // サービス識別
    $NO_SERVICE_ID = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_SERVICE_ID' );
    $NO_SERVICE_ID_VAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_SERVICE_ID_VAL' );
    $INVALID_SERVICE_ID = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'INVALID_SERVICE_ID' );

    // 注文管理番号
    $NO_ORDER_SERIAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_ORDER_SERIAL' );
    $NO_ORDER_SERIAL_VAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_ORDER_SERIAL_VAL' );
    $INVALID_ORDER_SERIAL_LENGTH = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'INVALID_ORDER_SERIAL_LENGTH' );
    $NOT_NUMERIC_ORDER_SERIAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NOT_NUMERIC_ORDER_SERIAL' );

    // 取引ID
    $NO_TORIHIKI_ID = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_TORIHIKI_ID' );
    $NO_TORIHIKI_ID_VAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_TORIHIKI_ID_VAL' );
    $INVALID_TORIHIKI_ID_LENGTH = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'INVALID_TORIHIKI_ID_LENGTH' );
    $INVALID_TORIHIKI_ID = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'INVALID_TORIHIKI_ID' );

    // //////////////////////////////////////////////////
    // バリデーションルール指定
    // //////////////////////////////////////////////////
    // 指定したパラメータが必ず存在し、値を持つことを確認する。
    $validator = new Validator ();

    if ($needServiceId) {
      $validator->requirePresence ( $service_id, true, $NO_SERVICE_ID )
          ->notEmpty ( $service_id, $NO_SERVICE_ID_VAL )
          // サービス識別が`PかNであること。
          ->add ( $service_id, 'valid_serviceid', [
            'rule' => [
            'inList',
            $service_id_list
            ],
            'message' => $INVALID_SERVICE_ID
          ] );
    }

    $validator->requirePresence ( $order_serial, true, $NO_ORDER_SERIAL )
          ->notEmpty ( $order_serial, $NO_ORDER_SERIAL_VAL )
          // 注文管理番号が18桁の数字であること
          ->add ( $order_serial, 'valid_orderserial_length', [
            'rule' => [
            'lengthBetween',
            BizAgentConst::DEF_LENGTH_ORDER_SERIAL,
            BizAgentConst::DEF_LENGTH_ORDER_SERIAL
            ],
            'message' => $INVALID_ORDER_SERIAL_LENGTH
          ] )
          ->add ( $order_serial, 'numeric_orderserial', [
            'rule' => [
            'numeric'
            ],
            'message' => $NOT_NUMERIC_ORDER_SERIAL
          ] )
          ->requirePresence ( $torihiki_id, true, $NO_TORIHIKI_ID )
          ->notEmpty ( $torihiki_id, $NO_TORIHIKI_ID )
          // 取引IDが41桁英数字であること
          ->add ( $torihiki_id, 'valid_torihiki_id', [
            'rule' => [
            'alphaNumeric'
            ],
            'message' => $INVALID_TORIHIKI_ID
          ] )
          ->add ( $torihiki_id, 'valid_torihiki_id_length', [
              'rule' => [
                  'lengthBetween',
                  BizAgentConst::DEF_LENGTH_TORIHIKI_ID,
                  BizAgentConst::DEF_LENGTH_TORIHIKI_ID
              ],
              'message' => $INVALID_ORDER_SERIAL_LENGTH
          ] );


    // //////////////////////////////////////////////////
    // バリデーション実行
    // //////////////////////////////////////////////////
    // 発生したエラーメッセージの一覧を取得する。
    $result = $validator->errors ( $data );

    // 結果を返す
    BizAgentLogUtil::logDebug ( 'end chkRequireMainParams', $this->terminal_id );
    return $result;
  }

  /**
   * PID（プリペイドIDのチェックを行う
   *
   * @param array $data
   *        	リクエストパラメータ
   * @return エラーメッセージ一覧。なければ正常
   */
  public function chkPIDOrderInquire($data) {
    // ログ開始
    BizAgentLogUtil::logDebug ( 'start chkPIDOrderInquire', $this->terminal_id );
    BizAgentLogUtil::logDebug ( BizAgentStringUtil::AssociateArrayToString ( $data ), $this->terminal_id );

    // 項目名指定
    $pinno = BizAgentConst::DEF_IF_CL_PIN_NO;

    $NO_PIN_NO = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_PIN_NO' ) . "（３）";
    $NO_PIN_NO_VAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_PIN_NO_VAL' ) . "（３）";
    $NO_PIN_NO_MAXLEN = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_PIN_NO_MAXLEN' ) . "（１１）";
    $NO_PIN_NO_NUMERIC = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_PIN_NO_NUMERIC' ) . "（０４）";

    // ルール設定
    $validator = new Validator ();
    $validator->requirePresence ( $pinno, true, $NO_PIN_NO )
      ->notEmpty ( $pinno, $NO_PIN_NO_VAL )
      ->add ( $pinno, [
        // 最大6文字
/*
      		'maxLen' => [
            'rule' => [
                'maxLength',
                BizAgentConst::DEF_LENGTH_PIN
            ],
            'message' => $NO_PIN_NO_MAXLEN
        ],
        // 最小6文字
        'minLen' => [
            'rule' => [
                'minLength',
                BizAgentConst::DEF_LENGTH_PIN
            ],
            'message' => $NO_PIN_NO_MAXLEN
        ],
*/
        // numeric？
        'num' => [
            'rule' => [
                'numeric'
            ],
            'message' => $NO_PIN_NO_NUMERIC
        ]
    ] )

    ;

    // バリデーション実行
    // 発生したエラーメッセージの一覧を取得する。
    $result = $validator->errors ( $data );

    // 結果を返す
    BizAgentLogUtil::logDebug ( 'end   chkPIDOrderInquire', $this->terminal_id );

    return $result;
  }

  /**
   * INPUT_NO1のチェックを行う
   *
   * @param array $data
   *        	リクエストパラメータ
   * @return エラーメッセージ一覧。なければ正常
   */
  public function chkPPLInputNo1($data) {
    // ログ開始
    BizAgentLogUtil::logDebug ( 'start chkPPLInputNo1', $this->terminal_id );

    // 項目名指定
    $input_no1 = BizAgentConst::DEF_IF_CL_INPUT_NO1;

    $NO_INPUT_NO1 = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_INPUT_NO1' ) . "（０５）";
    $NO_INPUT_NO1_VAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_INPUT_NO1_VAL' ) . "（０５）";
    $NO_INPUT_NO1_MAXLEN = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_INPUT_NO1_MAXLEN' ) . "（１２）";
    $NO_INPUT_NO1_NUMERIC = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_INPUT_NO1_NUMERIC' ) . "（０６）";

    // ルール設定
    $validator = new Validator ();
    $validator->requirePresence ( $input_no1, true, $NO_INPUT_NO1 )
      ->notEmpty ( $input_no1, $NO_INPUT_NO1_VAL )
      ->add ( $input_no1, [
        // 最大13文字
        'maxLen' => [
            'rule' => [
                'maxLength',
                BizAgentConst::DEF_LENGTH_INPUT_NUMBER
            ],
            'message' => $NO_INPUT_NO1_MAXLEN
        ],
        // 数字のみ
        'num' => [
            'rule' => [
                'numeric'
            ],
            'message' => $NO_INPUT_NO1_NUMERIC
        ]
      ] );

    // バリデーション実行
    // 発生したエラーメッセージの一覧を取得する。
    $result = $validator->errors ( $data );

    // 結果を返す
    BizAgentLogUtil::logDebug ( 'end   chkPPLInputNo1', $this->terminal_id );

    return $result;
  }
  /**
   * INPUT_NO2のチェックを行う
   *
   * @param array $data
   *        	リクエストパラメータ
   * @return エラーメッセージ一覧。なければ正常
   */
  public function chkPPLInputNo2($data) {
    // ログ開始
    BizAgentLogUtil::logDebug ( 'start chkPPLInputNo2', $this->terminal_id );

    // 項目名指定
    $input_no2 = BizAgentConst::DEF_IF_CL_INPUT_NO2;

    $NO_INPUT_NO2 = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_INPUT_NO2' ) . "（０７）";
    $NO_INPUT_NO2_VAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_INPUT_NO2_VAL' ) . "（０７）";
    $NO_INPUT_NO2_MAXLEN = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_INPUT_NO2_MAXLEN' ) . "（１３）";
    $NO_INPUT_NO2_NUMERIC = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_INPUT_NO2_NUMERIC' ) . "（０８）";

    // ルール設定
    $validator = new Validator ();
    $validator->requirePresence ( $input_no2, true, $NO_INPUT_NO2 )
        ->notEmpty ( $input_no2, $NO_INPUT_NO2_VAL )
        ->add ( $input_no2, [
        // 最大13文字
        'maxLen' => [
            'rule' => [
                'maxLength',
                BizAgentConst::DEF_LENGTH_INPUT_NUMBER
            ],
            'message' => $NO_INPUT_NO2_MAXLEN
        ],
        // 数字のみ
        'num' => [
            'rule' => [
                'numeric'
            ],
            'message' => $NO_INPUT_NO2_NUMERIC
        ]
    ] );

    // バリデーション実行
    // 発生したエラーメッセージの一覧を取得する。
    $result = $validator->errors ( $data );

    // 結果を返す
    BizAgentLogUtil::logDebug ( 'end   chkPPLInputNo2', $this->terminal_id );

    return $result;
  }

  /**
   * 送信時間のチェック
   * @param array リクエストパラメータ
   */
  public function chkSendTime ($data) {
    // ログ開始
    BizAgentLogUtil::logDebug ( 'start chkSendTime', $this->terminal_id );

    // 項目名指定
    $send_time = BizAgentConst::DEF_IF_CL_SEND_TIME;

    $NO_SEND_TIME = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_SEND_TIME' );
    $NO_SEND_TIME_VAL = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_SEND_TIME_VAL' );
    $NO_SEND_TIME_MAXLEN = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_SEND_TIME_MAXLEN' );
    $NO_SEND_TIME_NUMERIC = __d ( BizAgentConst::DEF_MSG_DOMAIN_VALIDATION, 'NO_SEND_TIME_NUMERIC' );

    // ルール設定
    $validator = new Validator ();
    $validator->requirePresence ( $send_time, true, $NO_SEND_TIME )
    ->notEmpty ( $send_time, $NO_SEND_TIME_VAL )
    ->add ( $send_time, [
        // 最大14文字
        'maxLen' => [
            'rule' => [
                'maxLength',
                BizAgentConst::DEF_LENGTH_SEND_TIME
            ],
            'message' => $NO_SEND_TIME_MAXLEN
        ],
        // 数字のみ
        'num' => [
            'rule' => [
                'numeric'
            ],
            'message' => $NO_SEND_TIME_NUMERIC
        ]
    ] );

    // バリデーション実行
    // 発生したエラーメッセージの一覧を取得する。
    $result = $validator->errors ( $data );

    // 結果を返す
    BizAgentLogUtil::logDebug ( 'end   chkSendTime', $this->terminal_id );

    return $result;
  }
}
