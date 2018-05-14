
/* エラーメッセージ定義 */
var systemErrorMsg = 'システム障害が発生しました。';
var systemErrorOpe = 'スタート画面に戻ってお問い合わせください。';
var printErrorMsg  = 'プリンタエラーです。プリンタ状態を確認して再試行してください。';

/* 通信中フラグ */
var asyncCommFlg = 0;

/* 印刷データ保存領域（サーバからの戻り値） */
  var savePrintData;
/* 再印刷時の開始位置 0:お客様控え 1:店舗控え 2:ご案内 */
  var rePos = 0;
/* 再印刷時の開始位置（ご案内のページ位置） */
  var rePage = 1;
/* ご案内の総ページ数 */
  var pageCount = 0;
/* 印刷方向（デフォルト縦） */
  var typeFlg = '1';
/* QRコード取得URL */
  var qrCodeUrl = '';

/* 印刷状況   0:印刷エラー（初期値） 1:印刷完了 */
  var printStatus = 0;

/* 再印刷用変数。現在の選択行のTRオブジェクト */
  var currentObject;
  var saveBgColor;
  var trRowCount;

/* 受領票データ印刷 */
function printReceiptForm() {

  //var retcode2 = new Array(2);
  //retcode2[0] = retcodeX;
  //retcodeX = retcodeX - 1;
  //retcode2[1] = "印刷に失敗しました。 (" + retcodeX + ")";

  // DOMオブジェクト生成
  var dom = new ActiveXObject("Msxml2.DOMDocument");
  // 同期化
  dom.async = false;
  // パース
  dom.loadXML(savePrintData);

  if (dom.parseError.errorCode != 0) {
      document.getElementById("semsyserrorf").value = systemErrorMsg + '\n' + systemErrorOpe;
      //alert(dom.parseError.srcText);
      //alert(dom.parseError.reason);
      //alert(dom.parseError.line);
      document.getElementById("asyserrorf").value = "error xml load";

      document.formSystemErrorFatal.submit();
      return;
  }

/* 受領票レシートお客様控え出力 */
  /* 印刷関数の呼び出し */
  if (rePos == 0) {

    /* 印刷関数の呼び出し */
    var ret = Biz_Pay_Print_Receipt.CustomerReceiptPrint(typeFlg, dom);
    /* 結果判定 */
    var retVBArray = new VBArray(ret);
    var retcode = retVBArray.toArray();

    //alert("お客様控え result=" + retcode[0] + " , msg=" + retcode[1]);

    if (retcode[0] == 0)  {
    // 印刷OK
      rePos = 1;
    } else {
        // エラー リトライ可能
             <?php if ($this->name == 'BizPayReceiptReprint'): ?>
            	document.getElementById("cng").innerHTML = "プリンタエラーです。プリンタ状態を確認して再試行してください。";
 				rePos = 0;
				rePage = 1;
				pageCount = 0;
				qrCodeUrl = '';
				printStatus = 0;
 		     <?php else: ?>

            	document.getElementById("execute").style.display="none";
            	document.getElementById("reprint").style.display="block";
            	document.getElementById("back").style.display="none";
            	document.getElementById("home").style.display="block";
            	// document.getElementById("cng").innerHTML = retcode[1] + " （お客様控え出力）";
            	document.getElementById("cng").innerHTML = "プリンタエラーです。プリンタ状態を確認して再試行してください。";

		    <?php endif; ?>
            return;
    }
  }

  /* 受領票レシート店舗控え出力 */
  /* 印刷関数の呼び出し */
  if (rePos == 1) {
    /* 印刷関数の呼び出し */
    var ret = Biz_Pay_Print_Receipt.ShopReceiptPrint(typeFlg, dom);
    /* 結果判定 */
    var retVBArray = new VBArray(ret);
    var retcode = retVBArray.toArray();

    //alert("店舗控え result=" + retcode[0] + " , msg=" + retcode[1]);

    if (retcode[0] == 0)  {
    // 印刷OK
      rePos = 2;
    } else {
         // エラー リトライ可能
         <?php if ($this->name == 'BizPayReceiptReprint'): ?>
            	document.getElementById("cng").innerHTML = "プリンタエラーです。プリンタ状態を確認して再試行してください。";
  				rePos = 0;
				rePage = 1;
				pageCount = 0;
				qrCodeUrl = '';
				printStatus = 0;
 		 <?php else: ?>

            	document.getElementById("execute").style.display="none";
            	document.getElementById("reprint").style.display="block";
            	document.getElementById("back").style.display="none";
            	document.getElementById("home").style.display="block";
            	// document.getElementById("cng").innerHTML = retcode[1] + " （お客様控え出力）";
            	document.getElementById("cng").innerHTML = "プリンタエラーです。プリンタ状態を確認して再試行してください。";

		 <?php endif; ?>

         return;
    }
  }


  /* ご案内出力 */
  /* 印刷関数の呼び出し */
      /* 印刷関数の呼び出し */
  if (pageCount > 0) {

    while (rePage <= pageCount) {

      var ret = Biz_Pay_Print_Receipt.InformationPrint(typeFlg, dom, rePage.toString(10), qrCodeUrl);
      /* 結果判定 */
      var retVBArray = new VBArray(ret);
      var retcode = retVBArray.toArray();

      //alert("ご案内出力 ページ=" + rePage.toString(10)  + ", result=" + retcode[0] + " , msg=" + retcode[1]);

      if (retcode[0] == 0)  {
        // 印刷OK
        rePage = rePage + 1;
      } else {
          // エラー リトライ可能
          <?php if ($this->name == 'BizPayReceiptReprint'): ?>
            	document.getElementById("cng").innerHTML = "プリンタエラーです。プリンタ状態を確認して再試行してください。";
 				rePos = 0;
				rePage = 1;
				pageCount = 0;
				qrCodeUrl = '';
				printStatus = 0;
 		  <?php else: ?>

            	document.getElementById("execute").style.display="none";
            	document.getElementById("reprint").style.display="block";
            	document.getElementById("back").style.display="none";
            	document.getElementById("home").style.display="block";
            	// document.getElementById("cng").innerHTML = retcode[1] + " （お客様控え出力）";
            	document.getElementById("cng").innerHTML = "プリンタエラーです。プリンタ状態を確認して再試行してください。";

		  <?php endif; ?>

          return;
      }
    }
  }

  /* 印刷完了 */
  printStatus = 1;

}

/* 現在日時取得 YYYYMMDDHHmmss形式 */
function getCurrentDateTime() {

    var nowDate = new Date();
    var yyyymmddhhmmss = nowDate.getFullYear() +
      ( "0"+( nowDate.getMonth()+1 ) ).slice(-2) +
      ( "0"+nowDate.getDate() ).slice(-2) +
      ( "0"+nowDate.getHours() ).slice(-2) +
      ( "0"+nowDate.getMinutes() ).slice(-2) +
      ( "0"+nowDate.getSeconds() ).slice(-2);

    return yyyymmddhhmmss;
}


/* 応答データから指定項目の値を取得 */
function getValueOfResponse(result, item) {

  var len = item.length;
     var posStart = result.indexOf("<" + item + ">" );
  var posEnd   = result.indexOf("</" + item + ">", posStart + len + 2);
     var value  = result.substr(posStart + len + 2, posEnd - (posStart + len + 2));

     return value;
}

function displayProgress() {
        document.getElementById("processing").style.display="block";
     	blink();
}

function getPrintReceiptData() {

$(function () {
// $('#execute').click(function () {

       if (asyncCommFlg == 0) {
           asyncCommFlg = 1;
       } else {
           return;
       }

     /* 再印刷の場合、印刷対象が選択されているかを確認する */
     <?php if ($this->name == 'BizPayReceiptReprint'): ?>
         <?php if ($this->request->action == 'index'): ?>
             if (trRowCount < 1 ) {
               asyncCommFlg = 0;
               return;
             }
             if (currentObject == '') {
               asyncCommFlg = 0;
               return;
             }
            <?php endif; ?>
      <?php else: ?>
			displayProgress();
      <?php endif; ?>

       // 送信データ編集(xml)
      var requestData = editAjaxRequest();

      var status;
      var error;
      var xhr;



      // Ajax通信を開始する
      // 受領票の印刷データを取得する。
      $.ajax({
          url: '<?php echo $this->Url->build(['controller'=>$printDataControllerName, 'action'=>$printDataActionName]); ?>',
            beforeSend: function( xhr ) {
            // xhr.overrideMimeType( "application/xml; charset=utf-8" );
            xhr.overrideMimeType( "multipart/form-data; charset=utf-8" );
      },
          async: true, // 同期通信
            type: 'post', // getかpostを指定(デフォルトは前者)
            scriptCharset: 'utf-8',
            timeout: 120000,  // タイムアウト120秒
            cache: false,
            dataType: 'text', // 「json」を指定するとresponseがJSONとしてパースされたオブジェクトになる
            data:  // 送信データを指定(getの場合は自動的にurlの後ろにクエリとして付加される)
                requestData

      })

        // ・ステータスコードは正常で、dataTypeで定義したようにパース出来たとき
        .done(function (response) {

          var retcode = getValueOfResponse(response, "retCode");

          if (retcode == '0000') {

      <?php if ($this->request->action == 'pidConfirmCashRegist'): ?>
              setCurrentDatetimeStimeA();
            <?php elseif ($this->request->action == 'pplConfirmCashRegist'): ?>
              setCurrentDatetimeStimeA();
            <?php endif; ?>

            var pageCountStr = getValueOfResponse(response, "yoshiNum");
            pageCount = Number(pageCountStr);

          qrCodeUrtl = getValueOfResponse(response, "qrcodeUrl");

           typeFlg = getValueOfResponse(response, "type-flag");

            // 領収書印刷を行う。
          	savePrintData = response;
          	printReceiptForm();
          	// 再印刷はメッセージを表示し終了
          	<?php if ($this->name == 'BizPayReceiptReprint'): ?>
          	    document.getElementById("cng").innerHTML = "印刷が完了しました。";
          	    rePos = 0;
				rePage = 1;
				pageCount = 0;
				qrCodeUrl = '';
				printStatus = 0;
				asyncCommFlg = 0;
          	<?php else: ?>
          		// 他はステータス変更の終了処理を行う。
        		printStopProcess();
        	<?php endif; ?>
          } else if ( retcode == '9000') {
          		return;
          } else
          {

           <?php if ($this->name == 'BizPayReceiptReprint'): ?>
              <?php if ($this->request->action == 'index'): ?>
                 if (retcode != '9999') {
                  document.getElementById("tidrelist").value = getValueOfResponse(response, "terminal-id");
            document.formReList.submit();
            return;
                }
             <?php endif; ?>
           <?php endif; ?>


      // サーバ側でシステムエラーが発生している場合
          var sysErrorMsg = getValueOfResponse(response, "systemErrorMessage");
          if (sysErrorMsg) {

        <?php if ($this->name == 'BizPayReceiptReprint'): ?>
                 document.getElementById("cng").innerHTML = sysErrorMsg;
        <?php else: ?>
               var fatal = getValueOfResponse(response, "fatalError");
              if (fatal == '1') {
                document.getElementById("semsyserrorf").value = sysErrorMsg;
                document.formSystemErrorFatal.submit();
              } else {
                  document.getElementById("semsyserror").value = sysErrorMsg;
                document.formSystemError.submit();
              }
            <?php endif; ?>

            return;
          }

            var errorMsg = getValueOfResponse(response, "message");
       if (errorMsg == '') {
         errorMsg = systemErrorMsg + '\n' + systemErrorOpe;
       }
           <?php if ($this->request->action == 'pidConfirmCashRegist'): ?>
           		if (retcode == '9990') {
           		    document.formNumber.message.value = errorMsg;
                 	document.formNumber.submit();
           		} else {
               document.formCancel.message.value = errorMsg;
                 document.formCancel.submit();
                 }
           <?php elseif ($this->request->action == 'pplConfirmCashRegist'): ?>
                if (retcode == '9990') {
           		    document.formNumber.message.value = errorMsg;
                 	document.formNumber.submit();
           		} else {
                    document.formCancel.message.value = errorMsg;
                 document.formCancel.submit();
                 }
            <?php else: ?>
                 document.getElementById("cng").innerHTML = errorMsg;

           <?php endif; ?>
         }

        })
        // ・サーバからステータスコード400以上が返ってきたとき
        // ・ステータスコードは正常だが、dataTypeで定義したようにパース出来なかったとき
        // ・通信に失敗したとき
        .fail(function (xhr, status, error) {
             	<?php if ($this->name == 'BizPayReceiptReprint'): ?>
          		          document.getElementById("cng").innerHTML = systemErrorMsg + systemErrorOpe;
                <?php else: ?>
                    document.getElementById("asyserrorf").value = "error ajax";
             		document.getElementById("semsyserrorf").value = systemErrorMsg + '\n' + systemErrorOpe;
            		document.formSystemErrorFatal.submit();
            	<?php endif; ?>

     })
     .always(function(arg1, status, arg2) {
       // 	status='success' : always(data, status, xhr)
       //  上記以外 : always(xhr, status, error)
            <?php if ($this->name != 'BizPayReceiptReprint'): ?>
				document.getElementById("processing").style.display="none";
			<?php endif; ?>
			//asyncCommFlg = 0;
     });

//  });
});

}


function printStopProcess() {

     if (printStatus != 0) {
      // 印刷が完了したので完了通知を送信し、該当の収納ステータスを入金済に変更する。
      var requestData = editAjaxRequest();

      // Ajax通信を開始する
      // 印刷完了を通知する
      $.ajax({
              url: '<?php echo $this->Url->build(['controller'=>$printCompControllerName, 'action'=>$printCompActionName]); ?>',
              beforeSend: function( xhr ) {
              // xhr.overrideMimeType( "application/xml; charset=utf-8" );
              xhr.overrideMimeType( "multipart/form-data; charset=utf-8" );
          },
          async: false, // 同期通信
              type: 'post', // getかpostを指定(デフォルトは前者)
                scriptCharset: 'utf-8',
        cache: false,
              dataType: 'text', // 「json」を指定するとresponseがJSONとしてパースされたオブジェクトになる
              data:  // 送信データを指定(getの場合は自動的にurlの後ろにクエリとして付加される)
                  requestData
          })

          // ・ステータスコードは正常で、dataTypeで定義したようにパース出来たとき
          .done(function (response) {

        var retcode = getValueOfResponse(response, "retCode");

            if (retcode == '0000') {

              // 印刷情報リセット
              savePrintData = '';
        rePos = 0;
        rePage = 1;
        pageCount = 0;

                // トップページに戻る。印刷終了
              <?php if ($this->request->action == 'pidConfirmCashRegist'): ?>
                document.formConfirmReceiptAfter.submit();
               <?php elseif ($this->request->action == 'pplConfirmCashRegist'): ?>
                document.formConfirmReceiptAfter.submit();
              <?php else: ?>
                 document.getElementById("cng").innerHTML = "印刷が完了しました。";
              <?php endif; ?>

          } else
          {
            // サーバ側でシステムエラーが発生している場合
            var sysErrorMsg = getValueOfResponse(response, "systemErrorMessage");
            if (sysErrorMsg) {

              <?php if ($this->name == 'BizPayReceiptReprint'): ?>
                   document.getElementById("cng").innerHTML = systemErrorMsg + systemErrorOpe;;
          <?php else: ?>
                var fatal = getValueOfResponse(response, "fatalerror");
                if (fatal == '1') {
                  document.getElementById("semsyserrorf").innerHTML = systemErrorMsg;
                  document.formSystemErrorFatal.submit();
                } else {
                    document.getElementById("semsyserror").innerHTML = systemErrorMsg;
                  document.formSystemError.submit();
                }
              <?php endif; ?>
              return;
            }


              var errorMsg = getValueOfResponse(response, "message");
              document.formTopPage.submit();

          }

          })
          // ・サーバからステータスコード400以上が返ってきたとき
          // ・ステータスコードは正常だが、dataTypeで定義したようにパース出来なかったとき
          // ・通信に失敗したとき
          .fail(function (xhr, status, error) {
          		<?php if ($this->name == 'BizPayReceiptReprint'): ?>
          		          document.getElementById("cng").innerHTML = systemErrorMsg + systemErrorOpe;
                <?php else: ?>
             		document.getElementById("semsyserrorf").value = systemErrorMsg + '\n' + systemErrorOpe;
            		document.formSystemErrorFatal.submit();
            	<?php endif; ?>
       })
       .always(function(arg1, status, arg2) {
         // 	status='success' : always(data, status, xhr)
         //  上記以外 : always(xhr, status, error)
         asyncCommFlg = 0;
       });
     }




}

