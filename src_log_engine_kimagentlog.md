<?php
/**
 * BizagentLog class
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
/**
 * BizAgent用ログ出力（log4phpラッパー）
 */

namespace App\Log\Engine;
use Cake\Log\Engine\BaseLog;
use Logger;
use Cake\Core\Configure;


//use App\Log\Engine\Log4php\Logger;
//require(ROOT . DS  . 'vendor' . DS  . 'log4php' . DS . 'Logger.php');

/**
 * BizAgent用ログ出力クラス（CakePHP2もこのログを使用）
 * 実際にはlog4phpをCakePHPが呼び出せるようにする。
 *
 */
class BizagentLog extends BaseLog {
  /**
   * log4php Loggerオブジェクト
   * @var Object
   */
  private  $logger;

  /**
   * コンストラクタ
   * @param unknown $options
   */
  public function __construct($options = []) {
    parent::__construct($options);
    // log4php設定ファイル指定

    $environment = Configure::read('developmentEnvironment');

    if (!isset($environment)) {
    	Logger::configure(ROOT . DS . 'config' . DS . 'log4php_config_development.xml');
    } elseif (empty($environment)) {
    	Logger::configure(ROOT . DS . 'config' . DS . 'log4php_config_development.xml');
    } elseif ($environment === 'integration') {
    	Logger::configure(ROOT . DS . 'config' . DS . 'log4php_config_integration.xml');
    } elseif ($environment === 'production') {
    	Logger::configure(ROOT . DS . 'config' . DS . 'log4php_config_production.xml');
    } else {
    	Logger::configure(ROOT . DS . 'config' . DS . 'log4php_config_development.xml');
    }

  }

  /**
   * 書き込み処理
   * @see \Psr\Log\LoggerInterface::log()
   */
  public function log($level, $message, array $context = []){
    switch ($level) {
      case 'debug':
        $this->logger = Logger::getLogger('BIZAGENT');
        $this->logger->debug($message);
        break;

      case 'notice':
        $this->logger = Logger::getLogger('BIZAGENT');
        $this->logger->info($message);
        break;

      case 'info':
        $this->logger = Logger::getLogger('BIZAGENT');
        $this->logger->info($message);
        break;

      case 'warning':
        $this->logger = Logger::getLogger('BIZAGENT');
        $this->logger->warn($message);
        break;

      case 'error':
        $this->logger = Logger::getLogger('BIZAGENT');
        $this->logger->error($message);
        break;

      default:
        $this->logger = Logger::getLogger('BIZAGENT');
        $this->logger->error($message);
        break;
    }
  }
}

