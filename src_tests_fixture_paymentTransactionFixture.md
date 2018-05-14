<?php
namespace App\Test\Fixture;

use Cake\TestSuite\Fixture\TestFixture;

/**
 * PaymentTransactionFixture
 *
 */
class PaymentTransactionFixture extends TestFixture
{

    /**
     * Table name
     *
     * @var string
     */
    public $table = 'payment_transaction';

    /**
     * Fields
     *
     * @var array
     */
    // @codingStandardsIgnoreStart
    public $fields = [
        'transaction_id' => ['type' => 'string', 'length' => 29, 'default' => null, 'null' => false, 'comment' => '取引ID', 'precision' => null, 'fixed' => null],
        'company_code' => ['type' => 'string', 'length' => 6, 'default' => null, 'null' => false, 'comment' => '会社コード', 'precision' => null, 'fixed' => null],
        'store_code' => ['type' => 'string', 'length' => 11, 'default' => null, 'null' => false, 'comment' => '店舗コード', 'precision' => null, 'fixed' => null],
        'terminal_code' => ['type' => 'string', 'length' => 6, 'default' => null, 'null' => false, 'comment' => '端末コード', 'precision' => null, 'fixed' => null],
        'service_type' => ['type' => 'string', 'length' => 1, 'default' => null, 'null' => false, 'comment' => 'サービス種別	 0:収納代行,1:プリペイド', 'precision' => null, 'fixed' => null],
        'amount_include_tax' => ['type' => 'string', 'length' => null, 'default' => '0', 'null' => false, 'comment' => '税込金額', 'precision' => null, 'fixed' => null],
        'stamp_flg' => ['type' => 'string', 'length' => 1, 'default' => '0', 'null' => false, 'comment' => '印紙フラグ	 0:不要,1:必要', 'precision' => null, 'fixed' => null],
        'payment_agency_code' => ['type' => 'string', 'length' => 6, 'default' => null, 'null' => false, 'comment' => '収納代行業者コード	 01:電算システム,02:イーコンテクスト', 'precision' => null, 'fixed' => null],
        'order_serial' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => false, 'comment' => '注文管理ID', 'precision' => null, 'fixed' => null],
        'payment_no' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => false, 'comment' => '支払番号', 'precision' => null, 'fixed' => null],
        'confirmation_no' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => false, 'comment' => '確認番号', 'precision' => null, 'fixed' => null],
        'payment_status' => ['type' => 'string', 'length' => 1, 'default' => '1', 'null' => false, 'comment' => '収納状態	 1:照会,2:入金中,3:入金済,4:確定,9:取消', 'precision' => null, 'fixed' => null],
        'created' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '登録日時', 'precision' => null],
        'modified' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '更新日時', 'precision' => null],
        '_constraints' => [
            'primary' => ['type' => 'primary', 'columns' => ['transaction_id'], 'length' => []],
            'payment_transaction_PKI' => ['type' => 'unique', 'columns' => ['transaction_id'], 'length' => []],
        ],
    ];
    // @codingStandardsIgnoreEnd

    /**
     * Records
     *
     * @var array
     */
    public $records = [
        [
            'transaction_id' => 'e2a55c1f-1155-46db-9676-d8e6de665cbf',
            'company_code' => 'Lore',
            'store_code' => 'Lorem ips',
            'terminal_code' => 'Lore',
            'service_type' => 'Lorem ipsum dolor sit ame',
            'amount_include_tax' => 'Lorem ipsum dolor sit amet',
            'stamp_flg' => 'Lorem ipsum dolor sit ame',
            'payment_agency_code' => 'Lore',
            'order_serial' => 'Lorem ipsum dolor ',
            'payment_no' => 'Lorem ipsum dolor ',
            'confirmation_no' => 'Lorem ipsum dolor ',
            'payment_status' => 'Lorem ipsum dolor sit ame',
            'created' => 1455515986,
            'modified' => 1455515986
        ],
    ];
}
