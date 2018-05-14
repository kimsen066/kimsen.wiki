<?php
/**
 * BizAgentLogUtil class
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

use Cake\Log\Log;
use Cake\Core\Configure;

/**
 *
 *
*/
class BizAgentLogUtil {

	private static $logDefine = array();
	private static $logLevels = array();

	public static function	logDebug($message, $terminalid = null, $context = [] ) {

		if (! BizAgentLogUtil::levelSelect('debug')) {
			return;
		}

		Log::debug(BizAgentLogUtil::getInfo() . BizAgentLogUtil::setTerminalId($terminalid) . $message, 'BIZAGENT');
	}

	public static function	logError($message, $terminalid = null, $context = [] ) {

		if (! BizAgentLogUtil::levelSelect('error')) {
			return;
		}
		Log::error(BizAgentLogUtil::setTerminalId($terminalid) . $message, 'BIZAGENT');
	}

	public static function	logWarning($message, $terminalid = null, $context = [] ) {

		if (! BizAgentLogUtil::levelSelect('warning')) {
			return;
		}
		Log::warning(BizAgentLogUtil::setTerminalId($terminalid) . $message, 'BIZAGENT');
	}

	public static function	logInfo($message, $terminalid = null, $context = [] ) {

		if (! BizAgentLogUtil::levelSelect('info')) {
			return;
		}
		Log::info(BizAgentLogUtil::setTerminalId($terminalid) . $message, 'BIZAGENT');
	}

	public static function	logNotice($message, $terminalid = null, $context = [] ) {

		if (! BizAgentLogUtil::levelSelect('notice')) {
			return;
		}
		Log::notice(BizAgentLogUtil::setTerminalId($terminalid) . $message, 'BIZAGENT');
	}

	private static function setTerminalId($terminalid) {
		if (isset($terminalid)) {
			return "[" . $terminalid . "]";
		} else {
			return "[]";
		}

	}

	private static function getInfo() {

		$var = debug_backtrace();

		$ret = "[]";

		foreach ($var as $value) {
			if (isset($value['class'])) {
				$className = $value['class'];
				$classArray = explode("\\", $className);
				if ((strstr($classArray[count($classArray)-1], "Controller"))
				    && (strlen($className) != strlen("Controller")))  {
					$ret = "[" . $classArray[count($classArray)-1] . "." . $value['function'] . "]";
					break;
				}
			}
		}

		return $ret;

	}

	public static function setLevel($logs) {

		BizAgentLogUtil::$logDefine = $logs;

		$bizlog = $logs['biz_log'];
		BizAgentLogUtil::$logLevels = $bizlog['levels'];
	}

	private static function levelSelect($level) {

		foreach (BizAgentLogUtil::$logLevels as $val) {
			if ($val == $level) {
				return true;
			}
		}

		return false;
	}
}
