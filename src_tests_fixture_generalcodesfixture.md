<?php
namespace App\Test\Fixture;

use Cake\TestSuite\Fixture\TestFixture;

/**
 * GeneralCodesFixture
 *
 */
class GeneralCodesFixture extends TestFixture
{

    /**
     * Fields
     *
     * @var array
     */
    // @codingStandardsIgnoreStart
    public $fields = [
        'id' => ['type' => 'integer', 'length' => 10, 'autoIncrement' => true, 'default' => null, 'null' => false, 'comment' => 'ID', 'precision' => null, 'unsigned' => null],
        'general_code_type_id' => ['type' => 'integer', 'length' => 10, 'default' => null, 'null' => false, 'comment' => '汎用コード種別', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'code' => ['type' => 'string', 'length' => 3, 'default' => null, 'null' => false, 'comment' => '汎用コード', 'precision' => null, 'fixed' => null],
        'name' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => false, 'comment' => '汎用コード名称', 'precision' => null, 'fixed' => null],
        'character_item1' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目1', 'precision' => null],
        'character_item2' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目2', 'precision' => null],
        'character_item3' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目3', 'precision' => null],
        'character_item4' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目4', 'precision' => null],
        'character_item5' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目5', 'precision' => null],
        'character_item6' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目6', 'precision' => null],
        'character_item7' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目7', 'precision' => null],
        'character_item8' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目8', 'precision' => null],
        'character_item9' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目9', 'precision' => null],
        'character_item10' => ['type' => 'text', 'length' => null, 'default' => null, 'null' => true, 'comment' => '文字項目10', 'precision' => null],
        'integer_item1' => ['type' => 'integer', 'length' => 10, 'default' => null, 'null' => true, 'comment' => '整数項目1', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'float_item1' => ['type' => 'float', 'length' => null, 'default' => null, 'null' => true, 'comment' => '数値項目1', 'precision' => null, 'unsigned' => null],
        'general_code_digit' => ['type' => 'integer', 'length' => 10, 'default' => '2', 'null' => false, 'comment' => '汎用コード桁数', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'character_item_digit' => ['type' => 'integer', 'length' => 10, 'default' => '255', 'null' => false, 'comment' => '文字項目桁数', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'changeable_class' => ['type' => 'string', 'length' => 1, 'default' => '1', 'null' => false, 'comment' => '変更可否区分	 0:変更不可,1:変更可,2:追加のみ', 'precision' => null, 'fixed' => null],
        'delete_flg' => ['type' => 'string', 'length' => 1, 'default' => '0', 'null' => false, 'comment' => '削除フラグ	 0:通常,1:削除', 'precision' => null, 'fixed' => null],
        'display_sequence' => ['type' => 'integer', 'length' => 10, 'default' => null, 'null' => true, 'comment' => '表示順', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'created' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '登録日時', 'precision' => null],
        'modified' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '更新日時', 'precision' => null],
        '_constraints' => [
            'primary' => ['type' => 'primary', 'columns' => ['id'], 'length' => []],
            'general_codes_IX1' => ['type' => 'unique', 'columns' => ['general_code_type_id', 'code'], 'length' => []],
            'general_codes_PKI' => ['type' => 'unique', 'columns' => ['id'], 'length' => []],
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
            'general_code_type_id' => 1,
            'code' => 'L',
            'name' => 'Lorem ipsum dolor sit amet',
            'character_item1' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item2' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item3' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item4' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item5' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item6' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item7' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item8' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item9' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'character_item10' => 'Lorem ipsum dolor sit amet, aliquet feugiat. Convallis morbi fringilla gravida, phasellus feugiat dapibus velit nunc, pulvinar eget sollicitudin venenatis cum nullam, vivamus ut a sed, mollitia lectus. Nulla vestibulum massa neque ut et, id hendrerit sit, feugiat in taciti enim proin nibh, tempor dignissim, rhoncus duis vestibulum nunc mattis convallis.',
            'integer_item1' => 1,
            'float_item1' => 1,
            'general_code_digit' => 1,
            'character_item_digit' => 1,
            'changeable_class' => 'Lorem ipsum dolor sit ame',
            'delete_flg' => 'Lorem ipsum dolor sit ame',
            'display_sequence' => 1,
            'created' => 1455515964,
            'modified' => 1455515964
        ],
    ];
}
