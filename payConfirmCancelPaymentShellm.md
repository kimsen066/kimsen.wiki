<?php

/**
 * CakePHP(tm) : Rapid Development Framework (http://cakephp.org)
 * Copyright (c) Cake Software Foundation, Inc. (http://cakefoundation.org)
 *
 * Licensed under The MIT License
 * For full copyright and license information, please see the LICENSE.txt
 * Redistributions of files must retain the above copyright notice.
 *
 * @copyright Copyright (c) Cake Software Foundation, Inc. (http://cakefoundation.org)
 * @link      http://cakephp.org CakePHP(tm) Project
 * @since     3.0.0
 * @license   http://www.opensource.org/licenses/mit-license.php MIT License
 */
namespace App\Shell;

use Cake\Console\ConsoleOptionParser;
use Cake\Console\Shell;
use Cake\Core\Configure;
use App\Utils\BizAgentConst;
use App\Utils\BizAgentLogUtil;
use App\Utils\BatchDBCommon;
use App\Model\PaymentTransactionInfo;
use App\Utils\BizAgentDateUtil;
use App\Utils\BatchCommunication;
use App\Utils\BizAgentTrainingMode;

/**
 * 入金キャンセル確認
 * 注文取消通知
 */
class BizPayConfirmCancelPaymentShell extends Shell {
	public $paytransaction = null;
	public $limitTime = "";

	/**
	 * メイン処理
	 *
	 * @return int|void
	 */
	public function main() {

		BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell] start" );

		if (! isset ( $this->args [0] )) {
			BizAgentLogUtil::logWarning ( "[BizPayConfirmCancelPaymentConsoleShell] no parameter" );
			exit ();
		}
		$this->limitTime = $this->args [0];

		$conn = BatchDBCommon::getConnection ();
		$this->paytransaction = new PaymentTransactionInfo ();

		// 入金キャンセル確認
		$this->checkCancelPayment ( $conn );
		// 注文キャンセル通知
		$this->forceOrderCancel ( $conn );

		BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell] end" );
	}
	public function checkCancelPayment($conn) {
		$ppl_request = null;

		$beforeDate = BizAgentDateUtil::getBeforeMinuteDate ( $this->limitTime );
		BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]入金キャンセル確認: 対象 > " . $beforeDate );

		$ret = $this->paytransaction->getDataByStatusBatch ( $conn, 1, $beforeDate );
		if ($ret === false) {
			BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]入金キャンセル確認： 対象データ無" );
			return;
		}
		BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]入金キャンセル確認： " . count ( $ret ) . "件"  );

		// トレーニングモード
		$trainingMode = false;

		foreach ( $ret as $key => $val ) {

			// トレーニングデータかを確認する。トレーニングの場合は処理は行わない。
			$trainingMode = BizAgentTrainingMode::isTrainingMode($val['payment_no'], $val['confirmation_no']);
			BizAgentLogUtil::logDebug ( "[BizPayConfirmCancelPaymentConsoleShell]training： " . $trainingMode );
			if ($trainingMode != BizAgentConst::DEF_TRAINING_MODE_NONE) {
				BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]入金キャンセル開始（トレーニングデータのため対象外）： [" . $val ['transaction_id'] . "]" );
				continue;
			}

			// リクエストを配列で取得する。
			$ppl_request = array (
					BizAgentConst::DEF_IF_PPL_TORIHIKI_ID => $val ['transaction_id'],
					BizAgentConst::DEF_IF_PPL_CHAIN_CODE => $val ['company_code'],
					BizAgentConst::DEF_IF_PPL_TENPO_CODE => $val ['store_code'],
					BizAgentConst::DEF_IF_PPL_TERMINAL_CODE => $val ['terminal_code'],
					BizAgentConst::DEF_IF_PPL_SYORI_KBN => $val ['service_type'],
					BizAgentConst::DEF_IF_PPL_ORDER_SERIAL => $val ['order_serial'],
					BizAgentConst::DEF_IF_PPL_KSTN_TIME => BizAgentDateUtil::getCurrentDateTime (),
					BizAgentConst::DEF_IF_PPL_AGENT_CODE => $val ['payment_agency_code']
			);

			$url = Configure::read ( 'DEF_URL_PPL_CHK_PAYMENT_CANCEL' );

			BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]入金キャンセル開始： [" . $val ['transaction_id'] . "]" );

			$communication = new BatchCommunication();
			$com_result = $communication->executeCommunication ( $url, $ppl_request );

			// ペーパーレス決済サーバとの接続が成功した場合は、応答をセットする。
			// 失敗したときにエラーを返して終了。
			$ppl_response = array ();
			if ($com_result) {
				$com_array = $communication->getXmlArray ();
				$ppl_response = $com_array [BizAgentConst::DEF_IF_PPL_RESPONSE];
			} else {
				continue;
			}

			// 入金キャンセル済の戻り値の場合は、ステータスを入金キャンセル(9)に更新する。
			if ($ppl_response [BizAgentConst::DEF_IF_PPL_RET_CODE] === BizAgentConst::DEF_INFOCODE_CANCEL_PAYMENT_ERROR) {

				// トランザクション開始
				$ret_tran = BatchDBCommon::startTransaction ( $conn );

				// 収納取引テーブルの収納状態を照会取消に設定
				try {
					$result_cancel = $this->paytransaction->updatePaymentStatusBatch ( $conn, $val ['transaction_id'], BizAgentConst::DEF_PAYMENT_STATUS_RECEIPT_CANCEL );
					$ret_trans = BatchDBCommon::endTransaction ( $conn );
					BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]入金キャンセル更新： [" . $val ['transaction_id'] . "]" );


				} catch ( \PDOException $pdoEx ) {
					BizAgentLogUtil::logError ( "[BizPayConfirmCancelPaymentConsoleShell]収納取引情報更新でエラー(updatePaymentStatus) " . $pdoEx->getMessage ());
					BatchDBCommon::abortTransaction ( $conn );
				}


			}
		}
	}

	public function forceOrderCancel($conn) {
		$ppl_request = null;

		$beforeDate = BizAgentDateUtil::getBeforeMinuteDate ( $this->limitTime );
		BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]注文キャンセル通知: 対象 > " . $beforeDate  );

		$ret = $this->paytransaction->getDataByStatusBatch ( $conn, 2, $beforeDate );
		if ($ret === false) {
			BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]注文キャンセル通知:データ無", "" );
			return;
		}
		BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]注文キャンセル通知： " . count ( $ret ) . "件" );

		// トレーニングモード
		$trainingMode = false;

		foreach ( $ret as $key => $val ) {

			// トレーニングデータかを確認する。トレーニングの場合は処理は行わない。
			$trainingMode = BizAgentTrainingMode::isTrainingMode($val['payment_no'], $val['confirmation_no']);
			BizAgentLogUtil::logDebug ( "[BizPayConfirmCancelPaymentConsoleShell]training： " . $trainingMode );
			if ($trainingMode == BizAgentConst::DEF_TRAINING_MODE_NONE) {
				// トレーニングデータは対象外（通知しない）

				// リクエストを配列で取得する。
				$ppl_request = array (
					BizAgentConst::DEF_IF_PPL_TORIHIKI_ID => $val ['transaction_id'],
					BizAgentConst::DEF_IF_PPL_CHAIN_CODE => $val ['company_code'],
					BizAgentConst::DEF_IF_PPL_TENPO_CODE => $val ['store_code'],
					BizAgentConst::DEF_IF_PPL_TERMINAL_CODE => $val ['terminal_code'],
					BizAgentConst::DEF_IF_PPL_SYORI_KBN => $val ['service_type'],
					BizAgentConst::DEF_IF_PPL_ORDER_SERIAL => $val ['order_serial'],
					BizAgentConst::DEF_IF_PPL_KSTN_TIME => BizAgentDateUtil::getCurrentDateTime (),
					BizAgentConst::DEF_IF_PPL_AGENT_CODE => $val ['payment_agency_code']
				);

				$url = Configure::read ( 'DEF_URL_PPL_ORDER_CANCEL' );

				BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]注文キャンセル開始： [" . $val ['transaction_id'] . "]" );


				$communication = new BatchCommunication ();
				$com_result = $communication->executeCommunication ( $url, $ppl_request );

				// ペーパーレス決済サーバとの接続が成功した場合は、応答をセットする。
				// 失敗したときにエラーを返して終了。
				$ppl_response = array ();
				if ($com_result) {
					$com_array = $communication->getXmlArray ();
					$ppl_response = $com_array [BizAgentConst::DEF_IF_PPL_RESPONSE];
				} else {
					continue;
				}
			}

			// 結果コードは確認せず注文取消の状態に更新する。

			// トランザクション開始
			$ret_tran = BatchDBCommon::startTransaction ( $conn );

			// 収納取引テーブルの収納状態を照会取消に設定
			try {
				$result_cancel = $this->paytransaction->updatePaymentStatusBatch ( $conn, $val ['transaction_id'], BizAgentConst::DEF_PAYMENT_STATUS_INQUIRY_CANCEL );
				$ret_trans = BatchDBCommon::endTransaction ( $conn );
				BizAgentLogUtil::logInfo ( "[BizPayConfirmCancelPaymentConsoleShell]注文キャンセル更新： [" . $val ['transaction_id'] . "]" );

			} catch ( \PDOException $pdoEx ) {
				BizAgentLogUtil::logError ( "[BizPayConfirmCancelPaymentConsoleShell]収納取引情報更新でエラー(updatePaymentStatus) " . $pdoEx->getMessage ());
				BatchDBCommon::abortTransaction ( $conn );
			}


		}
	}
}
