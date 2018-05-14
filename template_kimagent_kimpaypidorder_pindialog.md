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
    array("printDataControllerName"=>'BizPayPIDOrder', "printDataActionName"=>'pidCashRegist'
        , "printCompControllerName"=>'BizPayPIDOrder', "printCompActionName"=>'pidPrintCompleted')) ?>

function setCurrentDatetimeStimeAjax() {
    obj = document.getElementById('stimeajax');
        obj.value = getCurrentDateTime();
}

function setCurrentDatetimeStime() {
    obj = document.getElementById('stime');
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
         document.getElementById("reprint").style.display="none";
         document.getElementById("home").style.display="none";
         document.getElementById("processing").style.display="none";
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
  <body class="pin" style="width:800px;" onload="initialButton()">

  <object id="Biz_Pay_Print_Receipt"
    classid="CLSID:997B99E9-3157-4FB4-9DDA-B821CC0CB6A7"></object>
<!--	  CODEBASE="C:\Biz_Pay_Print_Receipt.ocx#version=1,0,0,0"></object> -->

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
                <font size="+2">ＩＤチャージ</font>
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
                 「 <?php echo h($res["Response"]["shohin-mei"]);?>」「<?php echo h($res["Response"]["amount"]);?>円」を受領します。宜しいですか？<BR>受付内容に間違いないかご確認ください。
                  <BR><BR><font color="red">この操作以降は、お客様都合及び店舗都合の取消処理はできません。</font></div>
          </td>
          <td style="width: 20px; height: 165px;">
              <div><p>       <span id="processing" style="position: absolute;top: 200px;left: 300px; color: red; font-size: 1cm; font-family: sans-serif; font-weight: bold;">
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
           <input type="hidden" name="send-time" class="example" value="<?php echo h($res["Response"]["send-time"]);?>" id="stimeajax">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sidajax">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserialajax">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiidajax">
            <input type="hidden" name="pin-no" class="example"  value="<?php echo $res["Response"]["pin-no"];?>"  id="pinnoajax">
           <input type="hidden" name="shohin-mei" class="example"   value="<?php echo h($res["Response"]["shohin-mei"]);?>"  id="shohinmeiajax">
           <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="kigyocodeajax">
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="amountajax">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="stampajax">
      <input type="hidden" name="message" class="example"   id="msgajax">
    </form>

    <form name="formCancel" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidDisplayCashRegist']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tid">
           <input type="hidden" name="send-time" class="example" value="<?php echo h($res["Response"]["send-time"]);?>" id="stime">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sid">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserial">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiid">
            <input type="hidden" name="pin-no" class="example"  value="<?php echo $res["Response"]["pin-no"];?>"  id="pinno">
           <input type="hidden" name="shohin-mei" class="example"   value="<?php echo h($res["Response"]["shohin-mei"]);?>"  id="shohinmei">
           <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="kigyocode">
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="amount">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="stamp">
      <input type="hidden" name="message" class="example"   id="msg">
    </form>

    <form name="formNumber" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'index']); ?>" method="get">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tid">
           <input type="hidden" name="send-time" class="example" value="" id="stime">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sid">
          <input type="hidden" name="message" class="example"   id="msg">
    </form>

    <form name="formConfirmReceiptAfter" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidFinish']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tida">
           <input type="hidden" name="send-time" class="example" value="" id="stimea">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sida">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderseriala">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiid">
            <input type="hidden" name="pin-no" class="example"  value="<?php echo $res["Response"]["pin-no"];?>"  id="pinnoa">

     </form>


     <form name="formSystemError" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidDisplaySystemError']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidsyserror">
           <input type="hidden" name="systemErrorMessage" class="example" value="" id="semsyserror">
       <input type="hidden" name="toppage" class="example" alue="" id="tpsyserror">
     </form>

     <form name="formSystemErrorFatal" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidDisplaySystemError']); ?>" method="post">
           <input type="hidden" name="systemErrorMessage" class="example" value="" id="semsyserrorf">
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
<!--          </a> -->
<!--          <a href="javascript:printReceiptForm(); printStopProcess();" id="reprint"> -->
<!--            <img id="bprint" style="border: 0px none ; width: 248px; height: 80px;" alt="" src="../img/btnreprint.png"> -->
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
