<?php
/**
 * BizAgentTrainingMode class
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
 * トレーニングモード処理ユーティリティ
 *
 */
class BizAgentTrainingMode {

	/**
	 * トレーニングモード確認
	 *
	 * パラメータがトレーニング用のデータを確認し、結果を返却
	 *
	 * @param string 受付番号
	 * @param string 確認番号
	 * @return integer
	 *                   BizAgentConst::DEF_TRAINING_MODE_NONE
	 *                   BizAgentConst::DEF_TRAINING_MODE_PPL_DSK
	 *                   BizAgentConst::DEF_TRAINING_MODE_PPL_ECON
	 *                   BizAgentConst::DEF_TRAINING_MODE_PID_ECON
	 */
	public static function	isTrainingMode($no1, $no2) {


		require __DIR__ . '/BizAgentTrainingData.php';
		//global $ppl_dsk_training_data;
		//global $ppl_econ_training_data;
		//global $pid_econ_training_data;

		$param2 = '';
		$confirmNo = '';

		if (!isset($no1)) {
			return BizAgentConst::DEF_TRAINING_MODE_NONE;
		}

		if (isset($no2)) {
			$param2 = $no2;
		}

		if (isset($biz_ppl_training_data[$no1])) {
		    $confirmNo = $biz_ppl_training_data[$no1];
		    if (isset($confirmNo) && ($confirmNo == $param2)) {
		    	$no1len = strlen($no1);
		    	if ($no1len == BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_DSK) {
			    	return BizAgentConst::DEF_TRAINING_MODE_PPL_DSK;
		    	} else if ($no1len == BizAgentConst::DEF_BARCODE_UKETSUKE_LENGTH_ECON) {
		    		return BizAgentConst::DEF_TRAINING_MODE_PPL_ECON;
		    	} else {
		    		return BizAgentConst::DEF_TRAINING_MODE_PID_ECON;
		    	}
		    }
		}
/*
		if (isset($ppl_econ_training_data[$no1])) {
		    $confirmNo = $ppl_econ_training_data[$no1];
		    if (isset($confirmNo) && ($confirmNo == $param2)) {
			    return BizAgentConst::DEF_TRAINING_MODE_PPL_ECON;
		    }
		}

		if (isset($pid_econ_training_data[$no1])) {
		    $confirmNo = $pid_econ_training_data[$no1];
		    if (isset($confirmNo) && ($confirmNo == $param2)) {
			    return BizAgentConst::DEF_TRAINING_MODE_PID_ECON;
		    }
		}
*/
		return BizAgentConst::DEF_TRAINING_MODE_NONE;
	}
}