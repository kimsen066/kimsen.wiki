<?php
namespace App\Test\Fixture;

use Cake\TestSuite\Fixture\TestFixture;

/**
 * ReceiptsFixture
 *
 */
class ReceiptsFixture extends TestFixture
{

    /**
     * Fields
     *
     * @var array
     */
    // @codingStandardsIgnoreStart
    public $fields = [
        'order_serial' => ['type' => 'string', 'length' => 20, 'default' => null, 'null' => false, 'comment' => '注文管理ID', 'precision' => null, 'fixed' => null],
        'chain_name' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => false, 'comment' => 'チェーン名', 'precision' => null, 'fixed' => null],
        'store_name' => ['type' => 'string', 'length' => 60, 'default' => null, 'null' => false, 'comment' => '印刷用店舗名', 'precision' => null, 'fixed' => null],
        'store_tel' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '店舗電話番号', 'precision' => null, 'fixed' => null],
        'service_type_name' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => 'サービス種別名', 'precision' => null, 'fixed' => null],
        'vertical_flg' => ['type' => 'string', 'length' => 1, 'default' => '1', 'null' => false, 'comment' => '縦型フラグ	 0:横型,1:縦型', 'precision' => null, 'fixed' => null],
        'tenant_customer' => ['type' => 'string', 'length' => 50, 'default' => null, 'null' => true, 'comment' => '顧客氏名	 I/Fのサイズ+10文字', 'precision' => null, 'fixed' => null],
        'tenant_name' => ['type' => 'string', 'length' => 40, 'default' => null, 'null' => true, 'comment' => 'テナント名	 I/Fのサイズ+10文字', 'precision' => null, 'fixed' => null],
        'goods_name' => ['type' => 'string', 'length' => 60, 'default' => null, 'null' => true, 'comment' => '商品名	 I/Fのサイズ+10文字', 'precision' => null, 'fixed' => null],
        'total_amount' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '合計金額', 'precision' => null, 'fixed' => null],
        'receipt_amount' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '領収金額', 'precision' => null, 'fixed' => null],
        'request_datetime' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '申込日時', 'precision' => null, 'fixed' => null],
        'limit_datetime' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '有効期限', 'precision' => null, 'fixed' => null],
        'ticket_barcode' => ['type' => 'string', 'length' => 13, 'default' => null, 'null' => false, 'comment' => '受付票バーコード	 インストアコード(6桁)+税込金額(6桁)+CD(1桁)', 'precision' => null, 'fixed' => null],
        'paper_count' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '用紙枚数', 'precision' => null, 'fixed' => null],
        'payment_agency' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '収納代行業者', 'precision' => null, 'fixed' => null],
        'title' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => 'タイトル', 'precision' => null, 'fixed' => null],
        'script01' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容01	 受付番号', 'precision' => null, 'fixed' => null],
        'script02' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容02	 お客様氏名1', 'precision' => null, 'fixed' => null],
        'script03' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容03	 お客様氏名2', 'precision' => null, 'fixed' => null],
        'script04' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容04	 電話番号', 'precision' => null, 'fixed' => null],
        'script05' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容05	 サイトインフォメーション1', 'precision' => null, 'fixed' => null],
        'script06' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容06	 サイトインフォメーション2', 'precision' => null, 'fixed' => null],
        'script07' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容07	 改行1', 'precision' => null, 'fixed' => null],
        'script08' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容08	 「内訳」キャプション', 'precision' => null, 'fixed' => null],
        'script09' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容09	 お申込み商品代金', 'precision' => null, 'fixed' => null],
        'script10' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容10	 外税', 'precision' => null, 'fixed' => null],
        'script11' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容11	 手数料', 'precision' => null, 'fixed' => null],
        'script12' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容12	 区分線', 'precision' => null, 'fixed' => null],
        'script13' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容13	 合計金額', 'precision' => null, 'fixed' => null],
        'script14' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容14	 内消費税', 'precision' => null, 'fixed' => null],
        'script15' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容15	 空白', 'precision' => null, 'fixed' => null],
        'script16' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容16	 「発行者」キャプション', 'precision' => null, 'fixed' => null],
        'script17' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容17	 「■お問合わせ先」キャプション', 'precision' => null, 'fixed' => null],
        'script18' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容18	 お問い合わせ先', 'precision' => null, 'fixed' => null],
        'script19' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容19	 「■電話番号」キャプション', 'precision' => null, 'fixed' => null],
        'script20' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容20	 電話番号', 'precision' => null, 'fixed' => null],
        'script21' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容21	 「■お問合わせ受付時間」キャプション', 'precision' => null, 'fixed' => null],
        'script22' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容22	 お問合わせ受付時間', 'precision' => null, 'fixed' => null],
        'script23' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容23	 「■メールアドレス」キャプション', 'precision' => null, 'fixed' => null],
        'script24' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容24	 メールアドレス', 'precision' => null, 'fixed' => null],
        'script25' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容25	 「■ホームページ」キャプション', 'precision' => null, 'fixed' => null],
        'script26' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容26	 ホームページアドレス', 'precision' => null, 'fixed' => null],
        'script27' => ['type' => 'string', 'length' => 32, 'default' => null, 'null' => true, 'comment' => '内容27	 空欄', 'precision' => null, 'fixed' => null],
        'ticket_print_datetime' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => true, 'comment' => '受付票印刷日時', 'precision' => null],
        'ticket_print_status' => ['type' => 'string', 'length' => 1, 'default' => '0', 'null' => false, 'comment' => '受付票印刷状態	 0:未印刷,1:正常,2:（エラーコード）', 'precision' => null, 'fixed' => null],
        'ticket_print_times' => ['type' => 'integer', 'length' => 10, 'default' => '0', 'null' => false, 'comment' => '受付票印刷回数', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'receipt_print_datetime' => ['type' => 'timestamp', 'length' => null, 'default' => null, 'null' => true, 'comment' => '領収書印刷日時', 'precision' => null],
        'receipt_print_status' => ['type' => 'string', 'length' => 1, 'default' => '0', 'null' => false, 'comment' => '領収書印刷状態	 0:未印刷,1:正常,2:（エラーコード）', 'precision' => null, 'fixed' => null],
        'receipt_print_times' => ['type' => 'integer', 'length' => 10, 'default' => '0', 'null' => false, 'comment' => '領収書印刷回数', 'precision' => null, 'unsigned' => null, 'autoIncrement' => null],
        'created' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '登録日時', 'precision' => null],
        'modified' => ['type' => 'timestamp', 'length' => null, 'default' => 'now()', 'null' => false, 'comment' => '更新日時', 'precision' => null],
        '_constraints' => [
            'primary' => ['type' => 'primary', 'columns' => ['order_serial'], 'length' => []],
            'receipts_PKI' => ['type' => 'unique', 'columns' => ['order_serial'], 'length' => []],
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
            'order_serial' => '5a190616-64cf-42f5-9f26-45d6605f5c40',
            'chain_name' => 'Lorem ipsum dolor sit amet',
            'store_name' => 'Lorem ipsum dolor sit amet',
            'store_tel' => 'Lorem ipsum dolor sit amet',
            'service_type_name' => 'Lorem ipsum dolor sit amet',
            'vertical_flg' => 'Lorem ipsum dolor sit ame',
            'tenant_customer' => 'Lorem ipsum dolor sit amet',
            'tenant_name' => 'Lorem ipsum dolor sit amet',
            'goods_name' => 'Lorem ipsum dolor sit amet',
            'total_amount' => 'Lorem ipsum dolor sit amet',
            'receipt_amount' => 'Lorem ipsum dolor sit amet',
            'request_datetime' => 'Lorem ipsum dolor sit amet',
            'limit_datetime' => 'Lorem ipsum dolor sit amet',
            'ticket_barcode' => 'Lorem ipsum',
            'paper_count' => 'Lorem ipsum dolor sit amet',
            'payment_agency' => 'Lorem ipsum dolor sit amet',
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
            'ticket_print_datetime' => 1455515998,
            'ticket_print_status' => 'Lorem ipsum dolor sit ame',
            'ticket_print_times' => 1,
            'receipt_print_datetime' => 1455515998,
            'receipt_print_status' => 'Lorem ipsum dolor sit ame',
            'receipt_print_times' => 1,
            'created' => 1455515998,
            'modified' => 1455515998
        ],
    ];
}
