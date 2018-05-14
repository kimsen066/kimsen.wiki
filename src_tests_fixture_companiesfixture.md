<?php
namespace App\Test\Fixture;

use Cake\TestSuite\Fixture\TestFixture;

/**
 * CompaniesFixture
 *
 */
class CompaniesFixture extends TestFixture
{

    /**
     * Fields
     *
     * @var array
     */
    // @codingStandardsIgnoreStart
    public $fields = [
        'id' => ['type' => 'integer', 'length' => 10, 'autoIncrement' => true, 'default' => null, 'null' => false, 'comment' => 'ID', 'precision' => null, 'unsigned' => null],
        'code' => ['type' => 'string', 'length' => 6, 'default' => null, 'null' => false, 'comment' => '会社コード', 'precision' => null, 'fixed' => null],
        'name' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => false, 'comment' => '会社名', 'precision' => null, 'fixed' => null],
        'zip_code' => ['type' => 'string', 'length' => 7, 'default' => null, 'null' => true, 'comment' => '郵便番号', 'precision' => null, 'fixed' => null],
        'address' => ['type' => 'string', 'length' => 100, 'default' => null, 'null' => true, 'comment' => '住所', 'precision' => null, 'fixed' => null],
        'tel' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => '電話番号', 'precision' => null, 'fixed' => null],
        'fax' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => 'FAX番号', 'precision' => null, 'fixed' => null],
        'introduce_pattern' => ['type' => 'string', 'length' => 1, 'default' => null, 'null' => true, 'comment' => '導入パターン	 1:DDパターン,2:SDパターン', 'precision' => null, 'fixed' => null],
        'bank' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => true, 'comment' => '銀行名', 'precision' => null, 'fixed' => null],
        'bank_branch' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => true, 'comment' => '支店名', 'precision' => null, 'fixed' => null],
        'account_type' => ['type' => 'string', 'length' => 1, 'default' => null, 'null' => true, 'comment' => '預金種別	 1:普通,2:当座', 'precision' => null, 'fixed' => null],
        'account_number' => ['type' => 'string', 'length' => 7, 'default' => null, 'null' => true, 'comment' => '口座番号', 'precision' => null, 'fixed' => null],
        'holder' => ['type' => 'string', 'length' => 60, 'default' => null, 'null' => true, 'comment' => '名義人', 'precision' => null, 'fixed' => null],
        'holder_kana' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '名義人カナ', 'precision' => null, 'fixed' => null],
        'virtual_account' => ['type' => 'string', 'length' => 7, 'default' => null, 'null' => true, 'comment' => 'バーチャル口座', 'precision' => null, 'fixed' => null],
        'head_office_email' => ['type' => 'string', 'length' => 128, 'default' => null, 'null' => true, 'comment' => '本部受信メールアドレス', 'precision' => null, 'fixed' => null],
        'main_branch_staff' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => '主管担当者名', 'precision' => null, 'fixed' => null],
        'main_branch_zip_code' => ['type' => 'string', 'length' => 7, 'default' => null, 'null' => true, 'comment' => '主管郵便番号', 'precision' => null, 'fixed' => null],
        'main_branch_address' => ['type' => 'string', 'length' => 100, 'default' => null, 'null' => true, 'comment' => '主管住所', 'precision' => null, 'fixed' => null],
        'main_branch_tel' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => '主管電話番号', 'precision' => null, 'fixed' => null],
        'main_branch_fax' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => '主管FAX番号', 'precision' => null, 'fixed' => null],
        'remarks' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '備考', 'precision' => null],
        'delete_flg' => ['type' => 'boolean', 'length' => null, 'default' => 0, 'null' => false, 'comment' => '削除フラグ	 false:通常,true:削除', 'precision' => null],
        'delete_datetime' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => true, 'comment' => '削除日時', 'precision' => null],
        'created' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => false, 'comment' => '登録日時', 'precision' => null],
        'modified' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => false, 'comment' => '更新日時', 'precision' => null],
        '_constraints' => [
            'primary' => ['type' => 'primary', 'columns' => ['id'], 'length' => []],
            'companies_IX1' => ['type' => 'unique', 'columns' => ['code'], 'length' => []],
            'companies_PKI' => ['type' => 'unique', 'columns' => ['id'], 'length' => []],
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
            'id' => 1,
            'code' => 'Lore',
            'name' => 'Lorem ipsum dolor sit amet',
            'zip_code' => 'Lorem',
            'address' => 'Lorem ipsum dolor sit amet',
            'tel' => 'Lorem ipsum dolor ',
            'fax' => 'Lorem ipsum dolor ',
            'introduce_pattern' => 'Lorem ipsum dolor sit ame',
            'bank' => 'Lorem ipsum dolor sit amet',
            'bank_branch' => 'Lorem ipsum dolor sit amet',
            'account_type' => 'Lorem ipsum dolor sit ame',
            'account_number' => 'Lorem',
            'holder' => 'Lorem ipsum dolor sit amet',
            'holder_kana' => 'Lorem ipsum dolor sit amet',
            'virtual_account' => 'Lorem',
            'head_office_email' => 'Lorem ipsum dolor sit amet',
            'main_branch_staff' => 'Lorem ipsum dolor ',
            'main_branch_zip_code' => 'Lorem',
            'main_branch_address' => 'Lorem ipsum dolor sit amet',
            'main_branch_tel' => 'Lorem ipsum dolor ',
            'main_branch_fax' => 'Lorem ipsum dolor ',
            'remarks' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'delete_flg' => 1,
            'delete_datetime' => 1455515882,
            'created' => 1455515882,
            'modified' => 1455515882
        ],
    ];
}
