<?php
/**
 * CheckDigit class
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
 * チェックデジット処理
 *
 */
class CheckDigit {

	/**
	 * モジュラス10のウェイト処理
	 *
	 * デフォルトは、ウェイト=3 で動作する。
	 *
	 * 1. データの最も右側にある桁を奇数とし、データ内の奇数位置の数学を3倍にして加算
	 * 2. データ内のの偶数位置の値を全部加算
	 * 3. 1+2 を計算
	 * 4. 10から3の1の位の数字を減算。この数字がチェックデジット。
	 *
	 * @param string $param
	 * @param number $weight (デフォルト値=3)
	 * @return number チェックデジット
	 */
	public static function mod10( $param, $weight = 3 )
	{
		$paramLen		 = strlen( $param );
		// 引数の対象データをリバースする。
		$paramReverse	 = strrev( $param );

		$sum = 0;

		for ($i = 0; $i < $paramLen; $i++)
		{
			// リバースし1桁毎に処理を進める

			if( $i % 2 == 0 ){
				// 奇数桁の場合は引数のウェィト分 掛け算。余り0が奇数桁になる。
				$oneNum = (int)$paramReverse[$i] * $weight;
			} else {
				// 偶数桁の場合はそのまま
				$oneNum = (int)$paramReverse[$i];
			}

			// 全体を加算
			$sum += $oneNum;
		}

		// 10 - 上記の合計の1桁目
		$return = 10 - ($sum % 10);
		if($return == 10 ){
			$return = 0;
		}

		// 計算したチェックデジットを返却
		return $return;

	}

}