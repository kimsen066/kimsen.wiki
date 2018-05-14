<!DOCTYPE html>

<script src="../js/jquery.min.js"></script>
<!-- <script src="//localhost/BizAgent/js/jquery.js"></script> -->

<html lang="ja">

<SCRIPT language="JavaScript">
<!--
resizeTo(800,600);
//-->
</SCRIPT>

  <head>
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">
    <meta charset="UTF-8">
    <title>受領確認</title>
    <link href="../css/default.css" rel="stylesheet" type="text/css">
    <style type="text/css"></style>
    <script type="text/javascript"><!--

/* ブリンク処理を展開 */
<?php echo $this->element('/BizAgent/blinkFunction') ?>

/* 受領証の印刷の処理を展開 */
<?php echo $this->element('/BizAgent/paymentagencyprint',
		array("printDataControllerName"=>'BizPayPIDOrder', "printDataActionName"=>'pidOrderPrint')) ?>


function setCurrentDatetimeStime() {
    obj = document.getElementById('stime');
        obj.value = getCurrentDateTime();
}

function setCurrentDatetimeStimeR(data) {
    obj = document.getElementById('stimer');
        //obj.value = getCurrentDateTime();
        obj.value = data;
}

function setCurrentDatetimeStimeA(data) {
    obj = document.getElementById('stimea');
    //    obj.value = getCurrentDateTime();
    obj.value = data;
}

function chkEnableCancel() {

	/* 通信処理中の場合は戻るボタンは不可とする。 */
    if (asyncCommFlg == 0) {
		setCurrentDatetimeStime();
		document.formCancel.submit();
	} else {
		return;
	}
}

/* 要求組立（Ajax） */
function editAjaxRequest() {
       // 送信データ編集(xml)
       var requestData = '<?xml version="1.0" encoding="UTF-8"?><Request>';

       //setCurrentDatetimeStimeR(data);
       var forms = document.formReceipt;

       for (var i = 0; i < forms.elements.length; i++) {
           var elem = forms.elements[i];
         requestData += '<' + elem.name + '>';
         requestData += escape(elem.value);
         requestData += '</' + elem.name + '>';
       }

       requestData += '</Request>';

       return requestData;
}



function initialGif() {
         document.getElementById("processing").style.display="none";
         document.getElementById("reprint").style.display="none";
         asyncCommFlg = 0;
}


// --></script>
  </head>
  <body class="pin" style="width:800px;" onload="initialGif()">

  <object id="Biz_Pay_Print_Receipt"
      classid="CLSID:997B99E9-3157-4FB4-9DDA-B821CC0CB6A7" height="60"></object>
<!--	  CODEBASE="C:\BizPrintDll\BizPPLPrint.dll#version=1,0,0,0"></object> -->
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
    <table style="width:780px;" id="resTBL" border="1" cellpadding="1" cellspacing="1">
      <tbody>
        <tr>
          <th style="width: 380px; text-align: center;">商品名
          </td>
          <th style="text-align: center;">収納企業
          </td>
          <th style="text-align: center;">金額
          </td>
          <th style="text-align: center;">印紙
          </td>
        </tr>
        <tr>
          <td class="odd1" style="width: 380px;"><?php echo h($res["Response"]["shohin-mei"]);?>
          </td>
          <td class="odd1" style="width: 140px;"><?php echo h($res["Response"]["receipt-no"]);?>
          </td>
          <td class="odd1" style="text-align: right; width: 100px;"><?php echo h($res["Response"]["amount"]);?>
          </td>
          <td class="odd1" style="width: 50px; text-align: center;"><?php echo h($res["Response"]["stamp"]);?>
          </td>
        </tr>
      </tbody>
    </table>
    <table style="width: 220px;">
      <tbody>
        <tr>
          <td style="vertical-align: top; width: 170px;">
          <font size="-1">番号</font>
          </td>
        </tr>
      </tbody>
    </table>
    <table style="height: 46px; width: 160px;" id="bcdTBL">
      <tbody>
        <tr>
          <td style="vertical-align: top; height: 40px; width: 152px;" class="td2"><?php echo $res["Response"]["pin-no"];?>
          </td>
         </tr>
      </tbody>
    </table>
        <table align="center" style="height: 46px; width: 400px;" id="imgTBL">
      <tbody>
          <tr>
            <td align="center" >
    <div>
        <span id="processing" style="color: red; font-size: 1cm; font-family: sans-serif; font-weight: bold;">
      通信中。。。</span>
 		</div>
             </td>
         </tr>
      </tbody>
    </table>
 <!--
        <table style="height: 46px; width: 750px;" id="imgTBL">
      <tbody>
          <tr>
            <td align="center" >
            <img id="loading" src="../img/gif-load.gif"  />
            </td>
         </tr>
      </tbody>
    </table>
 -->
    <br>

    <form name="formCancel" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidOrderCancel']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tid">
           <input type="hidden" name="send-time" class="example" " value="" id="stime">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sid">
            <input type="hidden" name="pin-no" class="example"  value="<?php echo $res["Response"]["pin-no"];?>"  id="pinno">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserial">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiid">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserial">
           <input type="hidden" name="shohin-mei" class="example"   value="<?php echo h($res["Response"]["shohin-mei"]);?>"  id="shohinmei">
           <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="kigyo-code">
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="amount">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="stamp">

    </form>

    <form name="formReceipt" action="" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidr">
           <input type="hidden" name="send-time" class="example" " value="<?php echo $res["Response"]["reply-time"];?>" id="stimer">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sidr">
            <input type="hidden" name="pin-no" class="example"  value="<?php echo $res["Response"]["pin-no"];?>"  id="pinnor">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserialr">
          <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiidr">
    </form>

    <form name="formReceiptAfter" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidDisplayCashRegist']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tida">
           <input type="hidden" name="send-time" class="example" " value="<?php echo $res["Response"]["reply-time"];?>" id="stimea">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sida">
            <input type="hidden" name="pin-no" class="example"  value="<?php echo $res["Response"]["pin-no"];?>"  id="pinnoa">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiida">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderseriala">
           <input type="hidden" name="shohin-mei" class="example"   value="<?php echo h($res["Response"]["shohin-mei"]);?>"  id="shohinmeia">
           <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="kigyo-codea">
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="amounta">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="stampa">
     </form>

     <form name="formSystemError" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidDisplaySystemError']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidsyserror">
           <input type="hidden" name="systemErrorMessage" class="example" value="" id="semsyserror">
		   <input type="hidden" name="toppage" class="example" value="" id="tpsyserror">
     </form>

     <form name="formSystemErrorFatal" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidDisplaySystemError']); ?>" method="post">
           <input type="hidden" name="systemErrorMessage" class="example" value="" id="semsyserrorf">
		   <input type="hidden" name="toppage" class="example" value="<?php echo h($res["Response"]["toppage"]);?>" id="tpsyserrorf">
		   <input type="hidden" name="fatalError" class="example" value="1" id="fesyserrorf">
		             <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidsyserror">
         <input type="hidden" name="addErrorMessage" class="example" value="" id="asyserrorf">
     </form>

     <input id="cancelbtn" onClick="chkEnableCancel()" value="取消" type="button"
          style="position: absolute; left: 280px; top: 360px; width: 248px; height: 75px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#66CC00;" >
     </input>


<!--    <div id="cancelbtn" style="text-align: center; position: absolute; left: 280px; top: 360px; display: block;">
<!--      <a href="javascript:chkEnableCancel()">
<!--        <img style="border: 0px solid ;width: 248px; height: 80px;" alt="" src="../img/btncancel.png">
<!--      </a> -->
<!--      <br> -->
<!--    </div> -->

    <table class="footTBL" style="width:800px;" border="0" bordercolor="#888888" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 130px; height: 110px;">

            <input id="back" onClick="chkEnableCancel()" value="戻る" type="button"
                 style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

<!--          <a href="javascript:chkEnableCancel()" id="back"> -->
<!--            <img id="bback" style="border: 0px none ; width: 124px; height: 110px;" alt="" src="../img/btnback.png"> -->
<!--          </a> -->

          </td>
          <td style="width: 520px; height: 110px;">
            <?php if ($res['Response']['message'] == '' ): ?>
               <div style="" class="message" id="cng">内容を確認し、完了ボタンを押してください。</div>
            <?php else: ?>
                <div style="" class="message" id="cng"><?php echo h($res['Response']['message']); ?> &nbsp; &nbsp; &nbsp;&nbsp; </div>
             <?php endif; ?>
          </td>
          <td style="width: 130px; height: 110px;">

            <input id="next" onClick="getReceiptPrintData()" value="完了" type="button"
                style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

            <input id="reprint" onClick="printReceiptForm()" value="印刷" type="button"
                style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

<!--            <a href="#" id="next"> -->
<!--              <img id="bnext" style="border: 0px none; width: 124px; height: 110px;" alt="" src="../img/btnfinish.png"> -->
<!--            </a> -->
<!--             <a href="javascript:printReceiptForm()" id="reprint"> -->
<!--              <img id="bprint" style="border: 0px none ; width: 124px; height: 110px;" alt="" src="../img/btnprint.png"> -->
<!--            </a> -->

          </td>
        </tr>
      </tbody>
    </table>
  </body>
</html>