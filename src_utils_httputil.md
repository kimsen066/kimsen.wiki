<?php
/**
 * HttpUtil class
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

/**
 * HTTP POST通信ユーティリティ    app.Utils.HttpUtil
 *
 *
 * @copyright
 */
class HttpUtil {

	/**
	 * POSTでのURL接続を実施する。
	 *
	 * @throws none
	 * @param string $url
	 *        	接続先URL
	 * @param array $query_data
	 *        	送信するリクエストパラメータの連想配列。（key値とvalue値がそのまま使用されます。）
	 * @return 配列($contents コンテンツの戻り値（エラー発生時はNULL）, $statusCode ステータスコード（200、404 など）)
	 */
	public function connectToURLByPost($url, $query_data) {

		$http_response_header = null;

		$query_string = "";
		if (is_array ( $query_data )) {
			$query_string = http_build_query ( $query_data );
		} else {
			$query_string = $query_data;
		}

		$options = array (
				'http' => array (
						'method' => 'POST',
						'header' => 'Content-type: application/x-www-form-urlencoded',
						'content' => $query_string,
						'ignore_errors' => true
				)
		);
		$contents = @file_get_contents ( $url, false, stream_context_create ( $options ) );

		$statusCode = "";
		if ($contents !== false) {
			// preg_match('/HTTP\/1\.[0|1|x] ([0-9]{3})/', $http_response_header[0], $matches);
			preg_match ( "#HTTP/[0-9\.]+\s+([0-9]+)#", $http_response_header [0], $matches );
			$statusCode = $matches [1];
		}

		// コンテンツの戻り値（エラー発生時はNULL）
		if (preg_match ( "/^4\d\d/", $statusCode )) {
			// 4xx Client Error
			$contents = false;
		} elseif (preg_match ( '/^5\d\d/', $statusCode )) {
			// 5xx Server Error
			$contents = false;
		}

		return array (
				$contents,
				$statusCode
		);

	}
}