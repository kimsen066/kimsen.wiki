<?php
/**
 * BizAgentConst class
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
namespace App\Utils;

/**
 * 定数定義
 *
 * 使用方法:
 *      宣言: use App\Utils\BizAgentConst
 *
 *      使用: BizAgentConst::DEF_IF_CL_TERMINAL_ID
 */
class BizAgentConst {

  /*
   * インターフェース項目の定義
   */
  const DEF_IF_CL_RESPONSE = "Response";
  const DEF_IF_CL_REQUEST  = "Request";
  const DEF_IF_CL_ROOT     = "root";
  const DEF_IF_CL_PAYMENT_NODE  = "payment";
  const DEF_IF_CL_FORM_NODE  = "formdata";
  const DEF_IF_CL_RSP_DETAIL = "Result"; // 再印刷で使用

  /*
   * 端末からのインターフェース項目の定義(共通)
   */
  const DEF_IF_CL_TERMINAL_ID = "terminal-id";
  const DEF_IF_CL_SEND_TIME   = "send-time";
  const DEF_IF_CL_SERVICE_ID  = "service-id";
  const DEF_IF_CL_INPUT_NO1   = "input-no1";
  const DEF_IF_CL_INPUT_NO2   = "input-no2";
  const DEF_IF_CL_MESSAGE     = "message";
  const DEF_IF_CL_INFO_CODE   = "info-code";

  const DEF_IF_CL_REPLY_TIME   = "reply-time";
  const DEF_IF_CL_KIGYO_CODE   = "kigyo-code";
  const DEF_IF_CL_RECEIPT_NO   = "receipt-no";
  const DEF_IF_CL_AMOUNT       = "amount";
  const DEF_IF_CL_SHOHIN_MEI   = "shohin-mei";
  const DEF_IF_CL_STAMP        = "stamp";
  const DEF_IF_CL_ORDER_SERIAL = "order-serial";

  const DEF_IF_CL_TYPE_FLAG    = "type-flag";

  /*
   * 端末からのインターフェース項目値の定義(共通)
   */
  const DEF_IF_CL_SERVICE_ID_PREPAID  = "P";
  const DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT = "N";

  /*
   * 端末からのインターフェース項目の定義（支払番号問合せ、プリペイドID販売）
   */
  const DEF_IF_CL_PIN_NO      = "pin-no";

  /*
   * 端末への応答編集時の受け渡し項目の定義（共通）
   */
  const DEF_IF_CL_TOP_PAGE      = "toppage";
  const DEF_IF_CL_SYSTEM_ERROR  = "systemErrorMessage";
  const DEF_IF_CL_FATAL_ERROR   = "fatalError";

  /*
   * 端末へのインターフェース項目の定義（応答:収納代行票出力要求/領収書）
   */
  const DEF_IF_CL_LOGO  = "logo";
  const DEF_IF_CL_CHAIN_NAME  = "chainName";
  const DEF_IF_CL_SHOP_NAME  = "shopName";
  const DEF_IF_CL_SERVICE_NAME  = "serviceName";

  /*
   * 端末へのインターフェース項目の定義（収納代行票出力要求）
   */
  const DEF_IF_CL_TITLE  = "title";
  const DEF_IF_CL_STAFF_MESSAGE  = "staffMessage1";
  const DEF_IF_CL_REQUEST_TIME_CHAR  = "request-time-char";
  const DEF_IF_CL_REQUEST_TIME  = "request-time";
  const DEF_IF_CL_REQUEST_TIME1  = "requestTime1";
  const DEF_IF_CL_REQUEST_TIME2  = "requestTime2";
  const DEF_IF_CL_REQUEST_TIME3  = "requestTime3";
  const DEF_IF_CL_LIMIT_TIME_CHAR  = "limit-time-char";
  const DEF_IF_CL_LIMIT_TIME  = "limit-time";
  const DEF_IF_CL_LIMIT_TIME1  = "limitTime1";
  const DEF_IF_CL_LIMIT_TIME2  = "limitTime2";
  const DEF_IF_CL_LIMIT_TIME3  = "limitTime3";
  const DEF_IF_CL_EDIT_SITE_NAME = "editsiteName";
  const DEF_IF_CL_EDIT_SYOHIN_NAME = "editsyohinName";
  const DEF_IF_CL_G_SYOHIN_KINGAKU = "GsyohinKingaku";
  const DEF_IF_CL_STAMP_MESSAGE  = "stampMessage";
  const DEF_IF_CL_STAFF_MESSAGE1  = "staffMessage1";
  const DEF_IF_CL_STAFF_MESSAGE2  = "staffMessage2";
  const DEF_IF_CL_STAFF_MESSAGE3  = "staffMessage3";
  const DEF_IF_CL_STAFF_MESSAGE4  = "staffMessage4";
  const DEF_IF_CL_STAFF_MESSAGE5  = "staffMessage5";
  const DEF_IF_CL_BARCODE  = "barCode";

  /*
   * 端末へのインターフェース項目の定義（領収書印刷）
   */
  const DEF_IF_NODE_ORDER_SERIAL = "orderSerial";
  const DEF_IF_CL_SHOP_TEL = "shopTel";
  const DEF_IF_CL_RECEIPT_TITLE2 = "receiptTitle2";
  const DEF_IF_CL_TITLE1 = "title1";
  const DEF_IF_CL_TITLE2 = "title2";
  const DEF_IF_CL_TITLE3 = "kokyaku-name";
  const DEF_IF_CL_CUSTOMER_NAME = "customerName";
  const DEF_IF_CL_SYOHIN_NAME    = "syohinName";
  const DEF_IF_CL_SYOHIN_KINGAKU = "syohinKingaku";
  const DEF_IF_CL_R_SYOHIN_KINGAKU = "RsyohinKingaku";
  const DEF_IF_CL_AMOUNT_CHAR = "amount2";
  const DEF_IF_CL_EDIT_INPUT_NO1 = "editinputNo1";
  const DEF_IF_CL_EDIT_INPUT_NO2 = "editinputNo2";
  const DEF_IF_CL_NODE_INPUT_NO1 = "inputNo1";
  const DEF_IF_CL_NODE_INPUT_NO2 = "inputNo2";
  const DEF_IF_CL_JURYO_TEXT1 = "juryoText1";
  const DEF_IF_CL_JURYO_TEXT2 = "juryoText2";
  const DEF_IF_CL_JURYO_TEXT3 = "juryoText3";
  const DEF_IF_CL_JURYO_SIHARAI1 = "juryoSiharai1";
  const DEF_IF_CL_JURYO_SIHARAI2 = "juryoSiharai2";
  const DEF_IF_CL_EDIT_YOSHI_NUM = "edityoshiNum";
  const DEF_IF_CL_JURYO_PAPER    = "juryoPaper";
  const DEF_IF_CL_JURYO_DAIKO1   = "juryoDaiko1";
  const DEF_IF_CL_JURYO_DAIKO2   = "juryoDaiko2";
  const DEF_IF_CL_JURYO_DAIKO3   = "juryoDaiko3";
  const DEF_IF_CL_JURYO_LAST_MSG1 = "juryoLastmsg1";
  const DEF_IF_CL_JURYO_LAST_MSG2 = "juryoLastmsg2";
  const DEF_IF_CL_TORIHIKI1   = "juryoTorihiki1";
  const DEF_IF_CL_TORIHIKI2   = "qrcodeUrl";
  const DEF_IF_CL_YOSHI_NUM   = "yoshiNum";
  const DEF_IF_NODE_TORIHIKI_ID = "torihikiID";

  const DEF_IF_CL_RECEIPT_TITLE   = "receiptTitle";
  const DEF_IF_CL_RECEIPT_NAIYOU1 = "receiptNaiyou1";
  const DEF_IF_CL_RECEIPT_NAIYOU2 = "receiptNaiyou2";
  const DEF_IF_CL_RECEIPT_NAIYOU3 = "receiptNaiyou3";
  const DEF_IF_CL_RECEIPT_NAIYOU4 = "receiptNaiyou4";
  const DEF_IF_CL_RECEIPT_NAIYOU5 = "receiptNaiyou5";
  const DEF_IF_CL_RECEIPT_NAIYOU6 = "receiptNaiyou6";
  const DEF_IF_CL_RECEIPT_NAIYOU7 = "receiptNaiyou7";
  const DEF_IF_CL_RECEIPT_NAIYOU8 = "receiptNaiyou8";
  const DEF_IF_CL_RECEIPT_NAIYOU9 = "receiptNaiyou9";
  const DEF_IF_CL_RECEIPT_NAIYOU10 = "receiptNaiyou10";
  const DEF_IF_CL_RECEIPT_NAIYOU11 = "receiptNaiyou11";
  const DEF_IF_CL_RECEIPT_NAIYOU12 = "receiptNaiyou12";
  const DEF_IF_CL_RECEIPT_NAIYOU13 = "receiptNaiyou13";
  const DEF_IF_CL_RECEIPT_NAIYOU14 = "receiptNaiyou14";
  const DEF_IF_CL_RECEIPT_NAIYOU15 = "receiptNaiyou15";
  const DEF_IF_CL_RECEIPT_NAIYOU16 = "receiptNaiyou16";
  const DEF_IF_CL_RECEIPT_NAIYOU17 = "receiptNaiyou17";
  const DEF_IF_CL_RECEIPT_NAIYOU18 = "receiptNaiyou18";
  const DEF_IF_CL_RECEIPT_NAIYOU19 = "receiptNaiyou19";
  const DEF_IF_CL_RECEIPT_NAIYOU20 = "receiptNaiyou20";
  const DEF_IF_CL_RECEIPT_NAIYOU21 = "receiptNaiyou21";
  const DEF_IF_CL_RECEIPT_NAIYOU22 = "receiptNaiyou22";
  const DEF_IF_CL_RECEIPT_NAIYOU23 = "receiptNaiyou23";
  const DEF_IF_CL_RECEIPT_NAIYOU24 = "receiptNaiyou24";
  const DEF_IF_CL_RECEIPT_NAIYOU25 = "receiptNaiyou25";
  const DEF_IF_CL_RECEIPT_NAIYOU26 = "receiptNaiyou26";
  const DEF_IF_CL_RECEIPT_NAIYOU27 = "receiptNaiyou27";
  const DEF_IF_CL_RECEIPT_NAIYOU28 = "receiptNaiyou28";
  const DEF_IF_CL_RECEIPT_NAIYOU29 = "receiptNaiyou29";


  const DEF_IF_CL_RYOSYU_CHAR = "ryoshu-char";
  const DEF_IF_CL_UKETSUKE_NO = "uketsuke-no";
  const DEF_IF_CL_OKYAKU_NAME = "okyaku-name";
  const DEF_IF_CL_KOKYAKU_TEL = "kokyaku-tel";
  const DEF_IF_CL_SITE_INFO1 = "site-information1";
  const DEF_IF_CL_SITE_INFO2 = "site-information2";
  const DEF_IF_CL_UCHIWAKE = "uchiwake";
  const DEF_IF_CL_DAIKIN = "daikin";
  const DEF_IF_CL_TESURYO = "tesuryo";
  const DEF_IF_CL_SOTOZEI = "sotozei";
  const DEF_IF_CL_HASEN = "hasen";
  const DEF_IF_CL_TOTAL_AMOUNT = "total-amount";
  const DEF_IF_CL_TAX = "tax";
  const DEF_IF_CL_HAKKOSHA_CAPTION = "hakkosha-caption";
  const DEF_IF_CL_TOIAWASE_CAPTION = "toiawase-caption";
  const DEF_IF_CL_TOIAWASE = "toiawase";
  const DEF_IF_CL_TEL_CAPTION = "tel-caption";
  const DEF_IF_CL_UKETSUKE_CAPTION = "uketsuke-caption";
  const DEF_IF_CL_UKETSUKE_GIKAN = "uketsuke-gikan";
  const DEF_IF_CL_MAILADDRESS_CAPTION = "mailaddress-caption";
  const DEF_IF_CL_MAIL_ADDRESS = "mail-address";
  const DEF_IF_CL_HOMEPAGE_CAPTION = "homepage-caption";
  const DEF_IF_CL_HOMEPAGE = "homepage";
  const DEF_IF_CL_SIHARAI_KAKUNIN = "siharai-kakunin";
  const DEF_IF_CL_TORIHIKI_ID_CAPTION = "torihiki-id-caption";
  const DEF_IF_CL_TORIHIKI_ID = "torihiki-id";
  const DEF_IF_CL_STAMP_FLAG = "inshiFlg";
  const DEF_IF_CL_STAMP_URL = "juryoStampUrl";
  const DEF_IF_CL_PAPER_COUNT = "paper-count";
  const DEF_IF_CL_PAPERS = "papers";
  const DEF_IF_CL_DAIKOSHA = "daikosha";
  const DEF_IF_CL_DAIKOSHA_TEL = "daikosha-tel";
  const DEF_IF_CL_SAIFU = "saifu";
  const DEF_IF_CL_QRCODE_URL = "qrcode-url";
  const DEF_IF_CL_YOSI1_TITLE = "yosi1-title";
  const DEF_IF_CL_YOSI1_NAIYO1 = "yosi1-naiyo";
  const DEF_IF_CL_YOSI1_CHU1 = "yosi1-chui";

  const DEF_IF_CL_SITE_NAME = "siteName";
  const DEF_IF_CL_DAIRI_MONGON = "dairi-mongon";
  const DEF_IF_CL_SHOP_TEL2 = "shop-tel2";

  /*
   * 端末へのインターフェース項目の定義（清算情報出力）
   */

  const DEF_IF_CL_UKETSUKE_DATE = "uketsuke-date";
  const DEF_IF_CL_GYOSHA_CODE   = "gyosha-code";
  const DEF_IF_CL_GYOSHA_NAME   = "gyosha-name";
  const DEF_IF_CL_STAMP_FEE = '200';
  const DEF_IF_CL_NO_STAMP_FEE = '0';

  const DEF_IF_CL_XML_RETURN = "return";
  const DEF_IF_CL_XML_RES = "res";


  /*
   * Ajax通信の応答コード
   */
  const DEF_IF_CL_RETCODE = "retCode";
  const DEF_IF_CL_RETCODE_OK = "0000";
  const DEF_IF_CL_RETCODE_STATUS = "9998";
  const DEF_IF_CL_RETCODE_NG = "9999";

  // 収納ステータス（収納取引テーブル）
  const DEF_PAYMENT_STATUS_INQUIRY_CANCEL    = '0';// 照会取消
  const DEF_PAYMENT_STATUS_INQUIRY           = '1';// 照会
  const DEF_PAYMENT_STATUS_DURING_RECEIPT    = '2';// 入金中
//  const DEF_PAYMENT_STATUS_DURING_PRINT      = '3';// 印刷中
  const DEF_PAYMENT_STATUS_RECEIPT           = '3';// 入金済
  const DEF_PAYMENT_STATUS_FIX		         = '4';// 確定
  const DEF_PAYMENT_STATUS_RECEIPT_CANCEL    = '9';// 入金キャンセル
  // 印刷ステータス
  const DEF_PRINT_STATUS_OFF                 = '0';
  const DEF_PRINT_STATUS_ON                  = '1';
  // 印紙フラグ
  const DEF_STAMP_FLAG_ON                    = '1';
  const DEF_STAMP_FLAG_OFF                   = '0';

  // 端末状態
  const DEF_TERMINAL_STATUS_RUNNING          = '1';// 使用中

  /*
   * PPLサーバの応答XMLインターフェース
   * （要素名など）
   */
  const DEF_IF_PPL_XML_RESULT                = "result";


  /*
   * PPLサーバとのインターフェース(共通)
   */
  const DEF_IF_PPL_SERVICE_ID_PREPAID  = "1";
  const DEF_IF_PPL_SERVICE_ID_RECEIVING_AGENT = "0";
  const DEF_IF_PPL_TYPE_FLAG_TATE  = "1";
  const DEF_IF_PPL_TYPE_FLAG_YOKO  = "0";
  const DEF_IF_PPL_AGENT_CODE_DSK  = '000001';
  const DEF_IF_PPL_AGENT_CODE_ECON = '000002';

  const DEF_IF_PPL_RESPONSE_NORMAL  = "0000";

  const DEF_IF_PPL_REQUEST_STATUS_PAYMENT = '4';
  const DEF_IF_PPL_REQUEST_STATUS_FIX = '5';

  /*
   * PPLサーバとのインターフェース項目の定義
   */
  const DEF_IF_SYORI_KBN_RECEIVING_AGENT     = '0';
  const DEF_IF_SYORI_KBN_PREPAID             = '1';
  const DEF_IF_PPL_ECON_INFOCODE             = "infoCode";
  const DEF_IF_PPL_ECON_INFO                 = "info";
  const DEF_IF_PPL_TORIHIKI_ID               = "torihikiID";
  const DEF_IF_PPL_CHAIN_CODE                = "chainCode";
  const DEF_IF_PPL_TENPO_CODE                = "tenpoCode";
  const DEF_IF_PPL_TERMINAL_CODE             = "terminalCode";
  const DEF_IF_PPL_SYORI_KBN                 = "syoriKbn";
  const DEF_IF_PPL_ORDER_SERIAL              = "orderSerial";
  const DEF_IF_PPL_KSTN_TIME                 = "kstnTime";
  const DEF_IF_PPL_TYPE_FLAG                 = "typeFlg";
  const DEF_IF_PPL_AGENT_CODE                = "agentCode";
  const DEF_IF_PPL_INPUT_NO                  = "inputNo";
  const DEF_IF_PPL_CASH_STATUS               = "cashStatus";
  const DEF_IF_PPL_UNIT_CHARGE               = "unitCharge";

  const DEF_IF_PPL_ORDER_SERIAL_INQ              = "order_serial";


  /*
   * PPLサーバインターフェース BizServer←PPL (PID注文情報照会)
   */
  const DEF_IF_PPL_RESPONSE = "root";
  const DEF_IF_PPL_ECON_RESPONSE = "response";
  //const DEF_IF_PPL_RESPONSE = "response";
  //const DEF_IF_PPL_PPL_INFO = "PPLInfo";
  const DEF_IF_PPL_RET_CODE = "ppl_infocode";

  const DEF_IF_PPL_SELECT_INFO_OUTPUT = "SelectInfoOutput";
  const DEF_IF_PPL_PAYMENT_INFO_OUTPUT = "PaymentInfoOutput";
  const DEF_IF_PPL_CANCEL_INFO_OUTPUT = "CancelInfoOutput";

  const DEF_IF_PPL_SIHARAI = "siharai";
  const DEF_IF_PPL_KAKUNIN = "kakunin";
  const DEF_IF_PPL_PRIPAID = "pripaid";
  const DEF_IF_PPL_CUSTOM_NAME = "customerName";
  const DEF_IF_PPL_SITE_NAME = "siteName";
  const DEF_IF_PPL_SYOHIN_NAME = "syohinName";
  const DEF_IF_PPL_SYOHIN_KINGAKU = "syohinKingaku";
  const DEF_IF_PPL_REQUEST_TIME = "requestTime";
  const DEF_IF_PPL_LIMIT_TIME = "limitTime";
  const DEF_IF_PPL_INSHI_FLG = "inshiFlg";
  const DEF_IF_PPL_YOSHI_NUM = "yoshiNum";
  const DEF_IF_PPL_RECEIPT_TITLE = "receiptTitle";
  const DEF_IF_PPL_RECEIPT_NAIYOU1 = "receiptNaiyou1";
  const DEF_IF_PPL_RECEIPT_NAIYOU2 = "receiptNaiyou2";
  const DEF_IF_PPL_RECEIPT_NAIYOU3 = "receiptNaiyou3";
  const DEF_IF_PPL_RECEIPT_NAIYOU4 = "receiptNaiyou4";
  const DEF_IF_PPL_RECEIPT_NAIYOU5 = "receiptNaiyou5";
  const DEF_IF_PPL_RECEIPT_NAIYOU6 = "receiptNaiyou6";
  const DEF_IF_PPL_RECEIPT_NAIYOU7 = "receiptNaiyou7";
  const DEF_IF_PPL_RECEIPT_NAIYOU8 = "receiptNaiyou8";
  const DEF_IF_PPL_RECEIPT_NAIYOU9 = "receiptNaiyou9";
  const DEF_IF_PPL_RECEIPT_NAIYOU10 = "receiptNaiyou10";
  const DEF_IF_PPL_RECEIPT_NAIYOU11 = "receiptNaiyou11";
  const DEF_IF_PPL_RECEIPT_NAIYOU12 = "receiptNaiyou12";
  const DEF_IF_PPL_RECEIPT_NAIYOU13 = "receiptNaiyou13";
  const DEF_IF_PPL_RECEIPT_NAIYOU14 = "receiptNaiyou14";
  const DEF_IF_PPL_RECEIPT_NAIYOU15 = "receiptNaiyou15";
  const DEF_IF_PPL_RECEIPT_NAIYOU16 = "receiptNaiyou16";
  const DEF_IF_PPL_RECEIPT_NAIYOU17 = "receiptNaiyou17";
  const DEF_IF_PPL_RECEIPT_NAIYOU18 = "receiptNaiyou18";
  const DEF_IF_PPL_RECEIPT_NAIYOU19 = "receiptNaiyou19";
  const DEF_IF_PPL_RECEIPT_NAIYOU20 = "receiptNaiyou20";
  const DEF_IF_PPL_RECEIPT_NAIYOU21 = "receiptNaiyou21";
  const DEF_IF_PPL_RECEIPT_NAIYOU22 = "receiptNaiyou22";
  const DEF_IF_PPL_RECEIPT_NAIYOU23 = "receiptNaiyou23";
  const DEF_IF_PPL_RECEIPT_NAIYOU24 = "receiptNaiyou24";
  const DEF_IF_PPL_RECEIPT_NAIYOU25 = "receiptNaiyou25";
  const DEF_IF_PPL_RECEIPT_NAIYOU26 = "receiptNaiyou26";
  const DEF_IF_PPL_RECEIPT_NAIYOU27 = "receiptNaiyou27";
  const DEF_IF_PPL_RECEIPT_NAIYOU28 = "receiptNaiyou28";
  const DEF_IF_PPL_RECEIPT_NAIYOU29 = "receiptNaiyou29";
  const DEF_IF_PPL_YOSHI1_TITLE = "yoshi1Title";


  /*
   * 内部インターフェース用項目
   */
  const DEF_INTERNAL_RET_CODE = "modelResult";
  const DEF_INTERNAL_RET_CODE_OK = "0";
  const DEF_INTERNAL_RET_CODE_NG = "9";
  const DEF_INTERNAL_PPL_YOSHI = "yoshi";
  const DEF_INTERNAL_PPL_BARCODE = "Barcode";


  /*
   * メッセージファイル定数（domain）
   */
  const DEF_MSG_DOMAIN_VALIDATION = "validation";
  const DEF_MSG_DOMAIN_DISPLAY    = "display";
  const DEF_MSG_DOMAIN_LOG        = "log";

  /**
   * 桁数
   */
  const DEF_LENGTH_TERMINAL_ID  = 12;
  const DEF_LENGTH_ORDER_SERIAL = 18;
  const DEF_LENGTH_PIN_AUTO       = 7;
  const DEF_LENGTH_PIN_INPUT       = 5;
  const DEF_LENGTH_INPUT_NUMBER = 13;
  const DEF_LENGTH_TORIHIKI_ID  = 41;
  const DEF_LENGTH_SEND_TIME    = 14;

  /*
   * バーコード情報
   */
  /* econの受付番号バーコードの先頭文字 */
  const DEF_BARCODE_UKETSUKE_PREFIX_ECON = '2';
  /* DSKの受付番号文字列桁数 */
  const DEF_BARCODE_UKETSUKE_LENGTH_DSK  = 8;
  /* DSKの確認番号文字列桁数 */
  const DEF_BARCODE_KAKUNIN_LENGTH_DSK   = 9;

  /* DSKの受付番号文字列桁数(バーコードリーダーから読み取りの場合) */
  const DEF_BARCODE_UKETSUKE_LENGTH_READER_DSK  = 9;
  /* DSKの確認番号文字列桁数(バーコードリーダーから読み取りの場合) */
  const DEF_BARCODE_KAKUNIN_LENGTH_READER_DSK   = 10;


  /* econの受付番号文字列桁数 */
  const DEF_BARCODE_UKETSUKE_LENGTH_ECON = 6;

  /*
   * 精算情報出力 定数定義
   */
  /* 稼働日より何日前を対象とするかを決める日数 */
  const DEF_PAY_OFF_REPOST_INTERVAL_DAY = 2;

  /*
   * URL定数
   */
  /* MP80トップページ */
  const DEF_URL_MP80_TOP_PAGE = "DEF_URL_MP80_TOP_PAGE";
  /* 注文情報照会 */
  const DEF_URL_PPL_PID_GET_ORDER_INFO = "DEF_URL_PPL_PID_GET_ORDER_INFO";
  /* 支払要求取消 */
  const DEF_URL_PPL_PID_ORDER_CANCEL = "DEF_URL_PPL_PID_ORDER_CANCEL";
  /* 入金通知 */
  const DEF_URL_PPL_PID_CASH_REGIST = "DEF_URL_PPL_PID_CASH_REGIST";
  /* 注文情報照会（収納代行） */
  const DEF_URL_PPL_GET_ORDER_INFO = "DEF_URL_PPL_GET_ORDER_INFO";
  /* 入金通知 */
  const DEF_URL_PPL_CASH_REGIST = "DEF_URL_PPL_CASH_REGIST";
  /* 支払要求取消 */
  const DEF_URL_PPL_ORDER_CANCEL = "DEF_URL_PPL_ORDER_CANCEL";

  // トレーニング
  /* 注文情報照会 */
  const DEF_URL_PID_ECON_GET_ORDER_INFO_TRAINING = "DEF_URL_PID_ECON_GET_ORDER_INFO_TRAINING";
  /* 支払要求取消 */
  const DEF_URL_PID_ECON_ORDER_CANCEL_TRAINING = "DEF_URL_PID_ECON_ORDER_CANCEL_TRAINING";
  /* 入金通知 */
  const DEF_URL_PID_ECON_CASH_REGIST_TRAINING = "DEF_URL_PID_ECON_CASH_REGIST_TRAINING";
  /* 注文情報照会（収納代行）DSK */
  const DEF_URL_PPL_DSK_GET_ORDER_INFO_TRAINING = "DEF_URL_PPL_DSK_GET_ORDER_INFO_TRAINING";
  /* 入金通知 */
  const DEF_URL_PPL_DSK_CASH_REGIST_TRAINING = "DEF_URL_PPL_DSK_CASH_REGIST_TRAINING";
  /* 支払要求取消 */
  const DEF_URL_PPL_DSK_ORDER_CANCEL_TRAINING = "DEF_URL_PPL_DSK_ORDER_CANCEL_TRAINING";
  /* 注文情報照会（収納代行） ECON */
  const DEF_URL_PPL_ECON_GET_ORDER_INFO_TRAINING = "DEF_URL_PPL_ECON_GET_ORDER_INFO_TRAINING";
  /* 入金通知 */
  const DEF_URL_PPL_ECON_CASH_REGIST_TRAINING = "DEF_URL_PPL_ECON_CASH_REGIST_TRAINING";
  /* 支払要求取消 */
  const DEF_URL_PPL_ECON_ORDER_CANCEL_TRAINING = "DEF_URL_PPL_ECON_ORDER_CANCEL_TRAINING";

  /* トレーニングモード */
  const DEF_TRAINING_MODE_NONE = 0;
  const DEF_TRAINING_MODE_PID_ECON = 1;
  const DEF_TRAINING_MODE_PPL_ECON = 2;
  const DEF_TRAINING_MODE_PPL_DSK = 3;

  /* 印紙URL 印紙フラグ='1' */
  const DEF_URL_STAMP_FLG_ON = "DEF_URL_STAMP_FLG_ON";
  /* 印紙URL 印紙フラグ='0' */
  const DEF_URL_STAMP_FLG_OFF = "DEF_URL_STAMP_FLG_OFF";
  /* QRコード取得URL */
  const DEF_URL_QR_CODE = "DEF_URL_QR_CODE";

  /* 注文問い合わせでのＰＰＬからの戻り値詳細 */

  // infocode : DBエラー
  const DEF_INFOCODE_DB_ERROR = "1000";
  // infocode : アクセスエラー
  const DEF_INFOCODE_ACCESS_ERROR = "1001";
  // infocode : パラメータエラー
  const DEF_INFOCODE_PARAM_ERROR = "1002";
  // infocode : 該当注文データ無し
  const DEF_INFOCODE_NOT_EXISTS_ERROR = "1003";
  // infocode : 注文の支払期日の超過
  const DEF_INFOCODE_OVER_LIMITDATE_ERROR = "1004";
  // infocode : 注文が入金済みである
  const DEF_INFOCODE_ORDER_PAYMENTED_ERROR = "1005";
  // infocode : 注文がロックされている
  const DEF_INFOCODE_ORDER_LOCKED_ERROR = "1006";
  // infocode : 注文が未入金である
  const DEF_INFOCODE_PAYMENT_NOT_EXISTS_ERROR = "1007";
  // infocode : 注文が入金キャンセルされている
  const DEF_INFOCODE_CANCEL_PAYMENT_ERROR = "1008";
  // infocode : 注文が確定済
  const DEF_INFOCODE_FIX_PAYMENT_ERROR = "1009";

  // infocode : Econサーバ接続エラー
  const DEF_INFOCODE_ECON_NETWORK_ERROR = "2000";
  // infocode : Econサーバエラー
  const DEF_INFOCODE_ECON_ERROR = "2001";
  // infocode : Econ テナントIDエラー
  const DEF_INFOCODE_ECON_TENANTID_ERROR = "2002";

  // infocode : ローソンGW 接続エラー
  const DEF_INFOCODE_LOWSONGW_NETWORK_ERROR = "3000";
  // infocode : ローソンGW 注文ロック中
  const DEF_INFOCODE_LOWSONGW_ORDER_LOCKED_ERROR = "3001";


}
