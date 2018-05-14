
/* エラーメッセージ定義 */
var systemErrorMsg = 'システム障害が発生しました。';
var systemErrorOpe = 'スタート画面に戻ってお問い合わせください。';
var printErrorMsg  = 'プリンタエラーです。プリンタ状態を確認して再試行してください。（４９）';

/* 通信中フラグ */
var asyncCommFlg = 0;

/* 印刷データ保存領域（サーバからの戻り値） */
  var savePrintData;
  //var retcodeX = -1;

/* 受付票データ印刷 */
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
      //alert(savePrintData);
      //alert(dom.parseError.reason);
      //alert(dom.parseError.line);
      document.getElementById("asyserrorf").value = "error xml load";

      document.formSystemErrorFatal.submit();
      return;
  }


  /* 印刷関数の呼び出し */
 //---------------- var ret = Biz_Pay_Print_Receipt.CheckPrint(dom);
  /* 結果判定 */
  //----------var retVBArray = new VBArray(ret);
  //------------var retcode = retVBArray.toArray();
  //alert("result=" + retcode[0] + " , msg=" + retcode[1]);

  //retcode[0] = -1;
  //retcode[1] = '指定されたレシートは、用紙がありません。';
	var retcode = 0;


	if (retcode == 0)  {
  //if (retcode[0] == 0)  {
    // 印刷OK
    // 入金処理の画面に遷移する。
        document.formReceiptAfter.submit();
  } else {
      // エラー リトライ可能
      // 印刷ボタンを表示
          document.getElementById("next").style.display="none";
          document.getElementById("reprint").style.display="block";
          // document.getElementById("cng").innerHTML = retcode[1];
          document.getElementById("cng").innerHTML = "プリンタエラーです。プリンタ状態を確認して再試行してください。";
  }
}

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

/* 受付票用の印刷データ取得(ajax) */

function getReceiptPrintData() {

$(function () {
// $('#next').click(function () {

       if (asyncCommFlg == 0) {
           asyncCommFlg = 1;
       } else {
           return;
       }

       // 送信データ編集(xml)
       var requestData = editAjaxRequest();

       var status;
       var error;
       var xhr;

		document.getElementById("cancelbtn").style.display="none";
        document.getElementById("processing").style.display="block";
        blink();

         // Ajax通信を開始する
        $.ajax({
            url: '<?php echo $this->Url->build(['controller'=>$printDataControllerName, 'action'=>$printDataActionName]); ?>',
            beforeSend: function( xhr ) {
             // xhr.overrideMimeType( "application/xml; charset=utf-8" );
             xhr.overrideMimeType( "multipart/form-data; charset=utf-8" );
            },
            async: true, // 非同期通信
            timeout: 120000, // タイムアウト 120秒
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
        		//setCurrentDatetimeStimeA();

                var replyTime = getValueOfResponse(response, "reply-time");
                setCurrentDatetimeStimeA(replyTime);
                setCurrentDatetimeStimeR(replyTime);

        		savePrintData = response;

        		// 受付票印刷を行う。
        		printReceiptForm();
       		} else
      		{
      		    // サーバ側でシステムエラーが発生している場合
      		   	var sysErrorMsg = getValueOfResponse(response, "systemErrorMessage");
      			if (sysErrorMsg) {
      				var fatal = getValueOfResponse(response, "fatalError");
      				if (fatal == '1') {
      					document.getElementById("semsyserrorf").value = sysErrorMsg;
      					document.formSystemErrorFatal.submit();
      				} else {
      				    document.getElementById("semsyserror").value = sysErrorMsg;
      					document.formSystemError.submit();
      				}
      				return;
      			}

      		   	var errorMsg = getValueOfResponse(response, "message");
      		   	if (errorMsg) {
            		document.getElementById("cng").innerHTML = errorMsg;
            	} else {
            		document.getElementById("cng").innerHTML = systemErrorMsg + '\n' + systemErrorOpe;
		        }
      		}

        })
        // ・サーバからステータスコード400以上が返ってきたとき
        // ・ステータスコードは正常だが、dataTypeで定義したようにパース出来なかったとき
        // ・通信に失敗したとき
        .fail(function (xhr, status, error) {
        	document.getElementById("asyserrorf").value = "error ajax";
         	document.getElementById("semsyserrorf").value = systemErrorMsg + '\n' + systemErrorOpe;
      		document.formSystemErrorFatal.submit();
     	})
     	.always(function(arg1, status, arg2) {
       		// 	status='success' : always(data, status, xhr)
       		//  上記以外 : always(xhr, status, error)

          	document.getElementById("processing").style.display="none";
          	document.getElementById("cancelbtn").style.display="block";
          	asyncCommFlg = 0;

         });
//  });
});

}


