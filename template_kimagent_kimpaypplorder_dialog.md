<!DOCTYPE html>

<script src="../js/jquery.min.js"></script>

<html lang="ja">

<SCRIPT language="JavaScript">
<!--
resizeTo(800,600);
//-->
</SCRIPT>

  <head>
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">
    <meta charset="UTF-8">
    <title>受領確認ダイアログ</title>
    <link href="../css/default.css" rel="stylesheet" type="text/css">
    <style type="text/css"></style>
    <script type="text/javascript"><!--

/* ブリンク処理を展開 */
<?php echo $this->element('/BizAgent/blinkFunction') ?>

/* 受領証の印刷の処理を展開 */
<?php echo $this->element('/BizAgent/receiptprint',
			 array("printDataControllerName"=>'BizPayPPLOrder', "printDataActionName"=>'pplCashRegist'
					, "printCompControllerName"=>'BizPayPPLOrder', "printCompActionName"=>'pplPrintCompleted')) ?>

function setCurrentDatetimeStimeAjax() {
    obj = document.getElementById('stimeajax');
    obj.value = getCurrentDateTime();
}

function setCurrentDatetimeStime() {
    obj = document.getElementById('astime');
    obj.value = getCurrentDateTime();
}

function setCurrentDatetimeStimeA() {
    obj = document.getElementById('stimea');
    obj.value = getCurrentDateTime();
}

function chkEnableCancel() {

	/* 通信処理中の場合は戻るボタンは不可とする。 */
    if (asyncCommFlg == 0) {
		//setCurrentDatetimeStime();
		document.formCancel.submit();
	} else {
		return;
	}
}

function topPageReturn() {
	document.formTopPage.submit();
}

function initialButton() {
    document.getElementById("processing").style.display="none";
    document.getElementById("reprint").style.display="none";
    document.getElementById("home").style.display="none";
    asyncCommFlg = 0;
}

/* 要求組立（Ajax） */
function editAjaxRequest() {
       // 送信データ編集(xml)
       var requestData = '<?xml version="1.0" encoding="UTF-8"?><Request>';
       //setCurrentDatetimeStimeAjax();
    var forms = document.formAjax;

       for (var i = 0; i < forms.elements.length; i++) {
           var elem = forms.elements[i];
         requestData += '<' + elem.name + '>';
         requestData += escape(elem.value);
         requestData += '</' + elem.name + '>';
       }

       requestData += '</Request>';

       return requestData;
}


// --></script>
  </head>
  <body class="ppl" style="width:800px;" onload="initialButton()">

  <object id="Biz_Pay_Print_Receipt"
    classid="CLSID:997B99E9-3157-4FB4-9DDA-B821CC0CB6A7"></object>
    <br>
    <br>
    <table class="headTBL" style="width:800px;" border="1" cellpadding="0" cellspacing="0">
      <tbody>
        <tr>
          <td>
          <table style="text-align: left; background-color: rgb(204, 204, 204); width: 800px; height: 60px;" border="0" cellpadding="0" cellspacing="0">
            <tbody>
              <tr>
                <td style="width: 133px; height: 60px;">
                <img style="width: 133px; height: 60px;" alt="" src="../img/bizicon.jpg">
                </td>
                <td style="width: 174px; vertical-align: bottom; height: 50px;">
                <font style="font-weight: bold;" size="+3">Biz@gent</font>
                </td>
                <td style="width: 455px; vertical-align: bottom; height: 50px;">
                <font size="+2">番号支払</font>
                </td>
              </tr>
            </tbody>
          </table>
          </td>
        </tr>
      </tbody>
    </table>
    <br>
    <table style="width: 200px;">
      <tbody>
        <tr>
          <td style="vertical-align: top; width: 170px;">
          <font size="+2"><b>受領確認</b></font>
          </td>
        </tr>
      </tbody>
    </table>
    <table style="width: 100%;">
      <tbody>
        <tr>
          <td>
            <HR>
          </td>
        </tr>
      </tbody>
    </table>
    <br>
  <div><p style="position: relative;">
    <table style="border-color: rgb(255, 255, 255); border-width: 0px; border-collapse: collapse; width: 700px; height: 150px;" border="0" bordercolor="#888888" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 20px; height: 165px;">
            <br>
          </td>
          <td style="width: 570px; height: 165px;">
            <div class="message" id="cng" style="border: 3px groove rgb(111, 111, 111); padding: 5px; height: 145px; margin-left: 0px; width: 680px;">
            「 <?php echo h($res["Response"]["kigyo-code"]);?>」「<?php echo h($res["Response"]["amount"]);?>円」を受領します。宜しいですか？<BR>受付内容に間違いないかご確認ください。
             <BR><BR><font color="red">この操作以降は、お客様都合及び店舗都合の取消処理はできません。</font>
            </div>
          </td>
          <td style="width: 20px; height: 165px;">
               <div><p><span id="processing" style="position: absolute;top: 200px;left: 300px; color: red; font-size: 1cm; font-family: sans-serif; font-weight: bold;">
    通信中。。。</span></p></div>
            <br>
          </td>
        </tr>
      </tbody>
    </table>
  </p></div>
    <br>

    <form name="formAjax" action="" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidajax">
           <input type="hidden" name="send-time" class="example" " value="<?php echo h($res["Response"]["send-time"]);?>" id="stimeajax">
            <input type="hidden" name="service-id" class="example"  value="N"  id="sidajax">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserialajax">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiidajax">
            <input type="hidden" name="kigyo-code" class="example"   value="<?php echo h($res["Response"]["kigyo-code"]);?>"  id="kigyocodeajax">
           <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="receiptnoajax">
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="amountajax">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="stampajax">
      <input type="hidden" name="input-no1" class="example"   value="<?php echo h($res['Response']["input-no1"]);?>"  id="inputnoajax1">
            <input type="hidden" name="input-no2" class="example"   value="<?php echo h($res['Response']["input-no2"]);?>"  id="inputnoajax2">
      <input type="hidden" name="message" class="example"   id="msgajax">
    </form>

    <form name="formCancel" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplDisplayCashRegist']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="atid">
           <input type="hidden" name="send-time" class="example"  value="<?php echo h($res["Response"]["send-time"]);?>" id="astime">
           <input type="hidden" name="service-id" class="example"  value="N"  id="asid">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="aorderserial">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="atorihikiid">
           <input type="hidden" name="kigyo-code" class="example"   value="<?php echo h($res["Response"]["kigyo-code"]);?>"  id="akigyocode">
           <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="areceiptno">
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="aamount">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="astampa">
           <input type="hidden" name="input-no1" class="example"   value="<?php echo h($res['Response']["input-no1"]);?>"  id="ainputno1">
           <input type="hidden" name="input-no2" class="example"   value="<?php echo h($res['Response']["input-no2"]);?>"  id="ainputno2">
           <input type="hidden" name="message" class="example" id="amsg">
    </form>

        <form name="formNumber" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'index']); ?>" method="get">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="atid">
           <input type="hidden" name="send-time" class="example"  value="" id="astime">
           <input type="hidden" name="service-id" class="example"  value="N"  id="asid">
            <input type="hidden" name="message" class="example" id="amsg">
    </form>

    <form name="formConfirmReceiptAfter" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplFinish']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tid">
           <input type="hidden" name="send-time" class="example" " value="" id="stimea">
           <input type="hidden" name="service-id" class="example"  value="N"  id="sid">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserial">
           <input type="hidden" name="input-no1" class="example"   value="<?php echo h($res['Response']["input-no1"]);?>"  id="inputno1">
           <input type="hidden" name="input-no2" class="example"   value="<?php echo h($res['Response']["input-no2"]);?>"  id="inputno2">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiid">
     </form>


     <form name="formSystemError" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplDisplaySystemError']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidsyserror">
           <input type="hidden" name="systemErrorMessage" class="example" value="" id="semsyserror">
		   <input type="hidden" name="toppage" class="example" value="" id="tpsyserror">
     </form>

     <form name="formSystemErrorFatal" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplDisplaySystemError']); ?>" method="post">
           <input type="hidden" name="systemErrorMessage" class="example" " value="" id="semsyserrorf">
		   <input type="hidden" name="toppage" class="example" value="<?php echo h($res["Response"]["toppage"]);?>" id="tpsyserrorf">
		   <input type="hidden" name="fatalError" class="example" value="1" id="fesyserrorf">
		             <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidsyserror">
          <input type="hidden" name="addErrorMessage" class="example" value="" id="asyserrorf">
     </form>

     <form name="formTopPage" action="<?php echo h($res['Response']['toppage']) ?>" method="get">
     </form>


    <table class="footTBL" style="width:800px;" border="0" bordercolor="#888888" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 130px; height: 110px;">

            <input id="execute" onClick="getPrintReceiptData()" value="実行" type="button"
                style="width: 248px; height: 80px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

            <input id="reprint" onClick="printReceiptForm(); printStopProcess();" value="印刷" type="button"
                style="width: 248px; height: 80px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>


<!--          <a href="#" id="execute"> -->
<!--            <img id="bback" style="border: 0px none ; width: 248px; height: 80px;" alt="" src="../img/btndlgexecute.png"> -->
<!--          <a href="javascript:printReceiptForm(); printStopProcess();" id="reprint"> -->
<!--            <img id="bprint" style="border: 0px none ; width: 248px; height: 80px;" alt="" src="../img/btnreprint.png"> -->
<!--          </a> -->
<!--          </a> -->

          </td>
          <td style="width: 250px; height: 90px;">
          </td>
          <td style="width: 250px; height: 90px;">

            <input id="back" onClick="chkEnableCancel()" value="キャンセル" type="button"
                style="width: 248px; height: 80px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>
            <input id="home" onClick="topPageReturn()" value="キャンセル" type="button"
                style="width: 248px; height: 80px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

<!--          <a href="javascript:chkEnableCancel()" id="back"> -->
<!--            <img id="bnext" style="border: 0px none ; width: 248px; height: 80px;" alt="" src="../img/btndlgcan.png"> -->
<!--          </a> -->
<!--          <a href="<?php echo h($res["Response"]["toppage"]);?>" id="home"> -->
<!--            <img id="bhome" style="border: 0px none ; width: 248px; height: 80px;" alt="" src="../img/btndlgcan.png"> -->
<!--          </a> -->

          </td>
        </tr>
      </tbody>
    </table>
  </body>
</html>
