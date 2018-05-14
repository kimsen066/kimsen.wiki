<?php
/**
 * BizAgentDateUtil class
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
 * 日付ユーティリティ
 *
*/
class BizAgentDateUtil {

  /**
   * 日付形式変換
   *  yyyy/mm/dd hh:mm:ss → yyyy年mm月dd日(曜)  hh時mm分に変換する。
   *
   * @param string 対象日付
   * @return string 形式変換後の日付
   */
  public static function	chgDateTime($value) {

    if (!isset($value)) {
      return '';
    }

    $week = array("日", "月", "火", "水", "木", "金", "土");

    $dateString  = date('Y年m月d日(', strtotime($value));
    $dateString .= $week[date('w', strtotime($value))];
    $dateString .= date(')  G時 i分', strtotime($value));

    return $dateString;

  }

  /**
   * 現在日時取得
   *  形式：yyyymmddhhmmss
   *
   * @return string 現在日時
   */
  public static function	getCurrentDateTime() {

    return date('YmdGis');

  }

  /**
   * 日付形式変換
   *  yyyymmddhhmmss → yyyy-mm-dd hh:mm:ssに変換する。
   * @param string $timestamp 時間（yyyymmddhhmmss）
   * @return 時間テキスト（YYYY-MM-DD HH:MM:SS）の形式
   */
  public static function createTimeStamp($timestamp) {
    $year   = substr($timestamp,0,4);
    $month  = substr($timestamp,4,2);
    $day    = substr($timestamp,6,2);
    $hour   = substr($timestamp,8,2);
    $min    = substr($timestamp,10,2);
    $sec    = substr($timestamp,12,2);

    $iso8601 = "{$year}-{$month}-{$day} {$hour}:{$min}:{$sec}";

    return $iso8601;
  }

  # 指定X日前の日付を[YYYYMMDD]形式の文字列にする
  public static function getBeforeDate($before_day) {

  	if ($before_day === '') {
  		$before_day = 0;
  	} elseif (preg_match('/[^0-9]/',$before_day)) {
  		$before_day = 0;
  	}

  	$arrTime = localtime(time() - 86400 * $before_day,TRUE);
  	$sec = $arrTime["tm_sec"];
  	$min = $arrTime["tm_min"];
  	$hour = $arrTime["tm_hour"];
  	$mday = $arrTime["tm_mday"];
  	$mon = $arrTime["tm_mon"];
  	$year = $arrTime["tm_year"];
  	$wday = $arrTime["tm_wday"];
  	$yday = $arrTime["tm_yday"];
  	$isdst = $arrTime["tm_isdst"];

  	return sprintf("%04d", $year + 1900)
  	. sprintf("%02d", $mon + 1)
  	. sprintf("%02d", $mday);
  }

  # 指定X分前の日付を[YYYYMMDDHHMMSS]形式の文字列にする
  public static function getBeforeMinuteDate($beforeMinute) {

  	if (empty($beforeMinute)) {
  		return false;
  	}
  	if (preg_match('/[^0-9]/',$beforeMinute)) {
  		return false;
  	}

  	$arrTime = localtime(time() - 60 * $beforeMinute,TRUE);
  	$sec = $arrTime["tm_sec"];
  	$min = $arrTime["tm_min"];
  	$hour = $arrTime["tm_hour"];
  	$mday = $arrTime["tm_mday"];
  	$mon = $arrTime["tm_mon"];
  	$year = $arrTime["tm_year"];
  	$wday = $arrTime["tm_wday"];
  	$yday = $arrTime["tm_yday"];
  	$isdst = $arrTime["tm_isdst"];

  	return sprintf("%04d", $year + 1900)
  	. sprintf("%02d", $mon + 1)
  	. sprintf("%02d", $mday)
  	. sprintf("%02d", $hour)
  	. sprintf("%02d", $min)
  	. sprintf("%02d", $sec);
  }

}