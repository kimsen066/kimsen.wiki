<?php
namespace App\Test\Fixture;

use Cake\TestSuite\Fixture\TestFixture;

/**
 * StoresFixture
 *
 */
class StoresFixture extends TestFixture
{

    /**
     * Fields
     *
     * @var array
     */
    // @codingStandardsIgnoreStart
    public $fields = [
        'id' => ['type' => 'integer', 'length' => 10, 'autoIncrement' => true, 'default' => null, 'null' => false, 'comment' => 'ID', 'precision' => null, 'unsigned' => null],
        'code' => ['type' => 'string', 'length' => 11, 'default' => null, 'null' => false, 'comment' => '店舗コード', 'precision' => null, 'fixed' => null],
        'name' => ['type' => 'string', 'length' => 60, 'default' => null, 'null' => false, 'comment' => '店舗名', 'precision' => null, 'fixed' => null],
        'store_name_kana' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '店舗名カナ', 'precision' => null, 'fixed' => null],
        'chain_name' => ['type' => 'string', 'length' => 60, 'default' => null, 'null' => false, 'comment' => 'チェーン名', 'precision' => null, 'fixed' => null],
        'print_store_name' => ['type' => 'string', 'length' => 60, 'default' => null, 'null' => false, 'comment' => '印刷用店舗名', 'precision' => null, 'fixed' => null],
        'zip_code' => ['type' => 'string', 'length' => 7, 'default' => null, 'null' => true, 'comment' => '郵便番号', 'precision' => null, 'fixed' => null],
        'prefecture_code' => ['type' => 'string', 'length' => 2, 'default' => null, 'null' => true, 'comment' => '都道府県コード', 'precision' => null, 'fixed' => null],
        'address' => ['type' => 'string', 'length' => 100, 'default' => null, 'null' => true, 'comment' => '住所', 'precision' => null, 'fixed' => null],
        'tel' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => '電話番号', 'precision' => null, 'fixed' => null],
        'fax' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => 'FAX番号', 'precision' => null, 'fixed' => null],
        'business_hours' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => '営業時間', 'precision' => null, 'fixed' => null],
        'manager' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => true, 'comment' => '責任者', 'precision' => null, 'fixed' => null],
        'store_info' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '店舗情報', 'precision' => null],
        'latitude' => ['type' => 'integer', 'length' => 10, 'default' => null, 'null' => true, 'comment' => '緯度', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'longitude' => ['type' => 'integer', 'length' => 10, 'default' => null, 'null' => true, 'comment' => '経度', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'geocode_kml' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '地図情報', 'precision' => null],
        'instore_code' => ['type' => 'string', 'length' => 6, 'default' => null, 'null' => true, 'comment' => 'インストアコード', 'precision' => null, 'fixed' => null],
        'instore_code_print_flg' => ['type' => 'string', 'length' => 1, 'default' => null, 'null' => true, 'comment' => 'インストアコード印字フラグ', 'precision' => null, 'fixed' => null],
        'company_id' => ['type' => 'integer', 'length' => 10, 'default' => null, 'null' => false, 'comment' => '会社ID', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'remarks' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '備考', 'precision' => null],
        'delete_flg' => ['type' => 'boolean', 'length' => null, 'default' => 0, 'null' => false, 'comment' => '削除フラグ	 false:通常,true:削除', 'precision' => null],
        'delete_datetime' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => true, 'comment' => '削除日時', 'precision' => null],
        'created' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => false, 'comment' => '登録日時', 'precision' => null],
        'modified' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => false, 'comment' => '更新日時', 'precision' => null],
        '_constraints' => [
            'primary' => ['type' => 'primary', 'columns' => ['id'], 'length' => []],
            'stores_IX1' => ['type' => 'unique', 'columns' => ['code', 'company_id'], 'length' => []],
            'stores_PKI' => ['type' => 'unique', 'columns' => ['id'], 'length' => []],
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
            'code' => 'Lorem ips',
            'name' => 'Lorem ipsum dolor sit amet',
            'store_name_kana' => 'Lorem ipsum dolor sit amet',
            'chain_name' => 'Lorem ipsum dolor sit amet',
            'print_store_name' => 'Lorem ipsum dolor sit amet',
            'zip_code' => 'Lorem',
            'prefecture_code' => '',
            'address' => 'Lorem ipsum dolor sit amet',
            'tel' => 'Lorem ipsum dolor ',
            'fax' => 'Lorem ipsum dolor ',
            'business_hours' => 'Lorem ipsum dolor ',
            'manager' => 'Lorem ipsum dolor ',
            'store_info' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'latitude' => 1,
            'longitude' => 1,
            'geocode_kml' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'instore_code' => 'Lore',
            'instore_code_print_flg' => 'Lorem ipsum dolor sit ame',
            'company_id' => 1,
            'remarks' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'delete_flg' => 1,
            'delete_datetime' => 1455516014,
            'created' => 1455516014,
            'modified' => 1455516014
        ],
    ];
}
