<?php
namespace App\Test\Fixture;

use Cake\TestSuite\Fixture\TestFixture;

/**
 * GeneralCodeTypesFixture
 *
 */
class GeneralCodeTypesFixture extends TestFixture
{

    /**
     * Fields
     *
     * @var array
     */
    // @codingStandardsIgnoreStart
    public $fields = [
        'id' => ['type' => 'integer', 'length' => 10, 'autoIncrement' => true, 'default' => null, 'null' => false, 'comment' => 'ID', 'precision' => null, 'unsigned' => null],
        'type' => ['type' => 'string', 'length' => 3, 'default' => null, 'null' => false, 'comment' => '汎用コード種別', 'precision' => null, 'fixed' => null],
        'name' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => false, 'comment' => '汎用コード種別名称', 'precision' => null, 'fixed' => null],
        'remarks' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '備考', 'precision' => null],
        'created' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '登録日時', 'precision' => null],
        'modified' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '更新日時', 'precision' => null],
        '_constraints' => [
            'primary' => ['type' => 'primary', 'columns' => ['id'], 'length' => []],
            'general_code_types_IX1' => ['type' => 'unique', 'columns' => ['type'], 'length' => []],
            'general_code_types_PKI' => ['type' => 'unique', 'columns' => ['id'], 'length' => []],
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
            'type' => 'L',
            'name' => 'Lorem ipsum dolor sit amet',
            'remarks' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'created' => 1455515951,
            'modified' => 1455515951
        ],
    ];
}
