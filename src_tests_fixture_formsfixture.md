<?php
namespace App\Test\Fixture;

use Cake\TestSuite\Fixture\TestFixture;

/**
 * FormsFixture
 *
 */
class FormsFixture extends TestFixture
{

    /**
     * Fields
     *
     * @var array
     */
    // @codingStandardsIgnoreStart
    public $fields = [
        'order_serial' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => false, 'comment' => '注文管理ID', 'precision' => null, 'fixed' => null],
        'sequence_no' => ['type' => 'integer', 'length' => 10, 'default' => null, 'null' => false, 'comment' => '連番	 1からの連番', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'title' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => true, 'comment' => 'タイトル	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script01' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容01	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script02' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容02	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script03' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容03	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script04' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容04	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script05' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容05	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script06' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容06	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script07' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容07	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script08' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容08	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script09' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容09	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script10' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容10	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script11' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容11	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script12' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容12	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script13' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容13	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script14' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容14	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script15' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容15	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script16' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容16	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'script17' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容17	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script18' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容18	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script19' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容19	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script20' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容20	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script21' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容21	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script22' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容22	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script23' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容23	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script24' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容24	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script25' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容25	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script26' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容26	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script27' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容27	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script28' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容28	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script29' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容29	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script30' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容30	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script31' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容31	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script32' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容32	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script33' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容33	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script34' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容34	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script35' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容35	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script36' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容36	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script37' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容37	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script38' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容38	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script39' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容39	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script40' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容40	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script41' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容41	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script42' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容42	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script43' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容43	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script44' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容44	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script45' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容45	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script46' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容46	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script47' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容47	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script48' => ['type' => 'string', 'length' => 80, 'default' => null, 'null' => true, 'comment' => '内容48	 縦型のみ使用（32byteまで）', 'precision' => null, 'fixed' => null],
        'script_caution' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => true, 'comment' => '注意文言	 縦型の場合は32byteまで', 'precision' => null, 'fixed' => null],
        'barcode' => ['type' => 'string', 'length' => 221, 'default' => null, 'null' => true, 'comment' => 'バーコード', 'precision' => null, 'fixed' => null],
        'print_datetime' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => true, 'comment' => '印刷日時', 'precision' => null],
        'print_status' => ['type' => 'string', 'length' => 1, 'default' => null, 'null' => false, 'comment' => '印刷状態	 0:未印刷,1:正常,2:（エラーコード）', 'precision' => null, 'fixed' => null],
        'print_times' => ['type' => 'integer', 'length' => 10, 'default' => null, 'null' => false, 'comment' => '印刷回数', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'created' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '登録日時', 'precision' => null],
        'modified' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '更新日時', 'precision' => null],
        '_constraints' => [
            'primary' => ['type' => 'primary', 'columns' => ['order_serial', 'sequence_no'], 'length' => []],
            'forms_PKI' => ['type' => 'unique', 'columns' => ['order_serial', 'sequence_no'], 'length' => []],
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
            'order_serial' => '3018e43a-91d3-4dcd-bd94-36dd1d2f949b',
            'sequence_no' => 1,
            'title' => 'Lorem ipsum dolor sit amet',
            'script01' => 'Lorem ipsum dolor sit amet',
            'script02' => 'Lorem ipsum dolor sit amet',
            'script03' => 'Lorem ipsum dolor sit amet',
            'script04' => 'Lorem ipsum dolor sit amet',
            'script05' => 'Lorem ipsum dolor sit amet',
            'script06' => 'Lorem ipsum dolor sit amet',
            'script07' => 'Lorem ipsum dolor sit amet',
            'script08' => 'Lorem ipsum dolor sit amet',
            'script09' => 'Lorem ipsum dolor sit amet',
            'script10' => 'Lorem ipsum dolor sit amet',
            'script11' => 'Lorem ipsum dolor sit amet',
            'script12' => 'Lorem ipsum dolor sit amet',
            'script13' => 'Lorem ipsum dolor sit amet',
            'script14' => 'Lorem ipsum dolor sit amet',
            'script15' => 'Lorem ipsum dolor sit amet',
            'script16' => 'Lorem ipsum dolor sit amet',
            'script17' => 'Lorem ipsum dolor sit amet',
            'script18' => 'Lorem ipsum dolor sit amet',
            'script19' => 'Lorem ipsum dolor sit amet',
            'script20' => 'Lorem ipsum dolor sit amet',
            'script21' => 'Lorem ipsum dolor sit amet',
            'script22' => 'Lorem ipsum dolor sit amet',
            'script23' => 'Lorem ipsum dolor sit amet',
            'script24' => 'Lorem ipsum dolor sit amet',
            'script25' => 'Lorem ipsum dolor sit amet',
            'script26' => 'Lorem ipsum dolor sit amet',
            'script27' => 'Lorem ipsum dolor sit amet',
            'script28' => 'Lorem ipsum dolor sit amet',
            'script29' => 'Lorem ipsum dolor sit amet',
            'script30' => 'Lorem ipsum dolor sit amet',
            'script31' => 'Lorem ipsum dolor sit amet',
            'script32' => 'Lorem ipsum dolor sit amet',
            'script33' => 'Lorem ipsum dolor sit amet',
            'script34' => 'Lorem ipsum dolor sit amet',
            'script35' => 'Lorem ipsum dolor sit amet',
            'script36' => 'Lorem ipsum dolor sit amet',
            'script37' => 'Lorem ipsum dolor sit amet',
            'script38' => 'Lorem ipsum dolor sit amet',
            'script39' => 'Lorem ipsum dolor sit amet',
            'script40' => 'Lorem ipsum dolor sit amet',
            'script41' => 'Lorem ipsum dolor sit amet',
            'script42' => 'Lorem ipsum dolor sit amet',
            'script43' => 'Lorem ipsum dolor sit amet',
            'script44' => 'Lorem ipsum dolor sit amet',
            'script45' => 'Lorem ipsum dolor sit amet',
            'script46' => 'Lorem ipsum dolor sit amet',
            'script47' => 'Lorem ipsum dolor sit amet',
            'script48' => 'Lorem ipsum dolor sit amet',
            'script_caution' => 'Lorem ipsum dolor sit amet',
            'barcode' => 'Lorem ipsum dolor sit amet',
            'print_datetime' => 1455515937,
            'print_status' => 'Lorem ipsum dolor sit ame',
            'print_times' => 1,
            'created' => 1455515937,
            'modified' => 1455515937
        ],
    ];
}
