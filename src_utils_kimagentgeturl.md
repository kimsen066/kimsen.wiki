<?php
/**
 * BizAgentGetURL class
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

use Cake\Core\Configure;
use Cake\View\Helper\UrlHelper;

/**
 * URL取得処理
 *
 * BizAgentサーバで使用する外部URLを取得
 */
class BizAgentGetURL {

	/**
	 * 注文照会URL取得
	 *
	 * @param string サービスID(プリペイド/収納代行)
	 * @param string トレーニングモード
	 * @return string UrlHelper
	 */
	public static function getOrderInquiryURL($serviceId, $training) {

		$url = '';

		if ($serviceId == BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
			switch ($training) {
				case BizAgentConst::DEF_TRAINING_MODE_NONE:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_PID_GET_ORDER_INFO );
						break;
					}
				default:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PID_ECON_GET_ORDER_INFO_TRAINING );
						break;
					}
			}
		}
		else { // BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT
			switch ($training) {
				case BizAgentConst::DEF_TRAINING_MODE_NONE:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_GET_ORDER_INFO );
						break;
					}
				case BizAgentConst::DEF_TRAINING_MODE_PPL_ECON:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_ECON_GET_ORDER_INFO_TRAINING );
						break;
					}
				default:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_DSK_GET_ORDER_INFO_TRAINING );
						break;
					}
			}
		}

		return $url;
	}

	/**
	 * 注文キャンセルURL取得
	 *
	 * @param string サービスID(プリペイド/収納代行)
	 * @param string トレーニングモード
	 * @return string UrlHelper
	 */
	public static function getOrderCancelURL($serviceId, $training) {

		$url = '';

		if ($serviceId == BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
			switch ($training) {
				case BizAgentConst::DEF_TRAINING_MODE_NONE:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_PID_ORDER_CANCEL );
						break;
					}
				default:
					{ // BizAgentConst::DEF_TRAINING_MODE_PID_ECON
						$url = Configure::read ( BizAgentConst::DEF_URL_PID_ECON_ORDER_CANCEL_TRAINING );
						break;
					}
			}
		}
		else { // BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT
			switch ($training) {
				case BizAgentConst::DEF_TRAINING_MODE_NONE:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_ORDER_CANCEL );
						break;
					}
				case BizAgentConst::DEF_TRAINING_MODE_PPL_ECON:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_ECON_ORDER_CANCEL_TRAINING );
						break;
					}
				default:
					{ // BizAgentConst::DEF_TRAINING_MODE_PPL_DSK
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_DSK_ORDER_CANCEL_TRAINING );
						break;
					}
			}
		}

		return $url;
	}

	/**
	 * 入金通知URL取得
	 *
	 * @param string サービスID(プリペイド/収納代行)
	 * @param string トレーニングモード
	 * @return string UrlHelper
	 */
	public static function getCashRegistURL($serviceId, $training) {

		$url = '';

		if ($serviceId == BizAgentConst::DEF_IF_CL_SERVICE_ID_PREPAID) {
			switch ($training) {
				case BizAgentConst::DEF_TRAINING_MODE_NONE:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_PID_CASH_REGIST );
						break;
					}
				default:
					{ // BizAgentConst::DEF_TRAINING_MODE_PPL_DSK
						$url = Configure::read ( BizAgentConst::DEF_URL_PID_ECON_CASH_REGIST_TRAINING );
						break;
					}
			}
		}
		else { // BizAgentConst::DEF_IF_CL_SERVICE_ID_RECEIVING_AGENT
			switch ($training) {
				case BizAgentConst::DEF_TRAINING_MODE_NONE:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_CASH_REGIST );
						break;
					}
				case BizAgentConst::DEF_TRAINING_MODE_PPL_ECON:
					{
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_ECON_CASH_REGIST_TRAINING );
						break;
					}
				default:
					{ // BizAgentConst::DEF_TRAINING_MODE_PPL_DSK
						$url = Configure::read ( BizAgentConst::DEF_URL_PPL_DSK_CASH_REGIST_TRAINING );
						break;
					}
			}
		}

		return $url;
	}

}