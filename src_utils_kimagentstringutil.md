<?php
/**
 * BizAgentStringUtil class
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
 * 文字列ユーティリティ
 *
*/
class BizAgentStringUtil {

  /**
   * 配列要素を文字列に変換
   * 区切りはカンマ
   *
   * array("1", "2", "3") ⇒ 1,2,3
   *
   * @param string $array
   * @return string 連結した配列の文字列
   */
  public static function	arrayToString($array) {


    if (!isset($array)) {
      return '';
    }
    return implode(',', $array);
  }

  /**
   * 連想配列を文字列に変換
   * 区切りはカンマ
   *
   * array('Tokyo' => '東京', 'Mie' => '三重') ⇒ Tokyo=東京,Mie=三重
   *
   * @param string $array
   * @return string 連結した配列の文字列
   */
  public static function	AssociateArrayToString($array) {

    if (!isset($array)) {
      return '';
    }


    $result = '';
    foreach ($array as $key => $value) {
      if (!empty($result)) {
        $result .= ' ,';
      }
      $result .= $key . '=' . $value;
    }
    return $result;
  }

  /**
   * 下記の２重連想配列を文字列に変換<br>
   * 変換前：<br>
   * array( '日本', array('Tokyo' => '東京', 'Mie' => '三重'), array('kanto' => '関東', 'kinki' => '近畿'))<br>
   * 変換後：<br>
   * [日本],[Tokyo=東京,Mie=三重],[kanto=関東,kinki=近畿]
   *
   * @param string $array
   * @return string 連結した配列の文字列
   */
  public static function	AssociateDuplicateArrayToString($array) {

    if (!isset($array)) {
      return '';
    }
    $list = array();
    foreach ($array as $key => $value) {
      if (!is_array($value)) {
        $list[] = $value;
      } else {
        $list[] = self::AssociateArrayToString($value);
      }
    }
    $result = '['. implode("]\r\n[", $list) . ']';
    return $result;
  }

  /**
   * ゼロサプレス
   *
   * @param string 対象文字列
   */
  public static function	zeroSuppress($value) {

    return ltrim($value,'0');
  }

  /**
   * 整数形式変換（3ケタ毎にカンマ付加）
   *
   * @param string 対象文字列
   */
  public static function	chgNumberFormat($value) {

    return number_format(intval($value));
  }

  /**
   * 整数形式変換（3ケタ毎のカンマと円文字削除）
   *
   * @param string 対象文字列
   */
  public static function	chgNumberUnFormat($value) {

    $search = array(',', '円');

    return str_replace($search, '', $value);
  }

  /**
   * レシート出力時に、項目と数値にスペースを入れるようにして整形する。
   * 出力イメージ：
   * 合計値：　　　　　216円（税込）
   * （実際には半角スペースでパディング）
   * @param string $head 「合計値：」部分のテキスト
   * @param string $text 「216」部分のテキスト
   * @param string $tail 「円（税込）」部分のテキスト
   * @return string 上記出力イメージ。幅が超えてしまう場合空文字を返す。
   */
  public static function receiptFormatBeforeVersion($head, $text, $tail) {

    // フォーマット用パディング指定（%10s等の形にする。）
    $format = "%' -10s%15s%s";

    //出力用テキスト生成
    $return = sprintf($format,$head,$text,$tail);


    return $return;
  }


  /**
   * １６文字へのデータ埋め込み
   *
   *
   * @param string ヘッダ 部分のテキスト
   * @param string 金額部分のテキスト
   * @param string トレーラ部分のテキスト
   * @return string 編集後データ
   */
  public static function receiptFormat($head, $text, $tail) {

  	$kingakulen = 4; // 固定4文字とする。
	$headlen = 0;
	$taillen = 0;

  	if (isset($headlen)) {
  		 $headlen = mb_strlen($head);
  	}
  	if (isset($taillen)) {
  		$taillen = mb_strlen($tail);
  	}

	$paddinglen = 16 - $headlen - $kingakulen - $taillen;
	if ($paddinglen < 0) {
		$paddinglen = 0;
	}

  	//出力用テキスト生成
  	$return = $head . str_repeat('　', $paddinglen) . $text . $tail;

  	return $return;
  }
}
