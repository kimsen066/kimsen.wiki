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
    <title>受領確認</title>
    <link href="../css/default.css" rel="stylesheet" type="text/css">
    <style type="text/css">
      #loading {
        position:fixed;
        top: 200px;
        left: 380px;
      }
    </style>
    <script type="text/javascript"><!--


/* ブリンク処理を展開 */
<?php echo $this->element('/BizAgent/blinkFunction') ?>

/* 受領証の印刷の処理を展開 */
<?php echo $this->element('/BizAgent/paymentagencyprint',
		array("printDataControllerName"=>'BizPayPPLOrder', "printDataActionName"=>'pplOrderPrint')) ?>


function setCurrentDatetimeStime() {
    obj = document.getElementById('cstime');
        obj.value = getCurrentDateTime();
}

function setCurrentDatetimeStimeR(data) {
    obj = document.getElementById('stime');
        //obj.value = getCurrentDateTime();
        obj.value = data;
}

function setCurrentDatetimeStimeA(data) {
    obj = document.getElementById('aftstime');
    //    obj.value = getCurrentDateTime();
    obj.value = data;
}

function setCurrentDatetimeStimeB() {
    obj = document.getElementById('bstime');
        obj.value = getCurrentDateTime();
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

function chkEnableBack() {

	/* 通信処理中の場合は戻るボタンは不可とする。 */
    if (asyncCommFlg == 0) {
		setCurrentDatetimeStimeB();
		document.formBack.submit();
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
  <body class="ppl" style="width: 800px;" onload="initialGif()">
  <object id="Biz_Pay_Print_Receipt"
    classid="CLSID:997B99E9-3157-4FB4-9DDA-B821CC0CB6A7" height="60"></object>
    <br>
    <br>
    <table class="headTBL" style="width: 800px;" border="1" cellpadding="0" cellspacing="0">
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
                <td style="width: 450px; vertical-align: bottom; height: 50px;">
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
    <table style="width:780px;" id="resTBL" border="1" cellpadding="1" cellspacing="1">
      <tbody>
        <tr>
          <th style="width: 380px; text-align: center;">企業名
          </td>
          <th style="text-align: center; width: 140px;">収納企業
          </td>
          <th style="text-align: center; width: 100px;">金額
          </td>
          <th style="text-align: center; width: 50px;">印紙
          </td>
        </tr>
        <tr>
          <td class="odd1" style="width: 380px;"><?php echo h($res["Response"]["kigyo-code"]);?>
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
    <table style="width: 220px;" id="numTBL">
      <tbody>
        <tr>
          <td style="width: 170px; vertical-align: top;">受付番号：
          </td>
        </tr>
        <tr>
          <td style="height: 46px; width: 152px;" class="td2">
          <?php echo h($res["Response"]["input-no1"]);?>
          </td>
        </tr>
        <tr>
          <td style="width: 170px; vertical-align: top;">確認番号/電話番号：
          </td>
        </tr>
        <tr>
          <td style="height: 46px; width: 152px;" class="td2">
          <?php echo h($res["Response"]["input-no2"]);?>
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
      処理中。。。</span>
 		</div>
             </td>
         </tr>
      </tbody>
    </table>

    <br>
    <br>
    <br>
    <br>
    <br>
    <form name="formCancel" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplOrderCancel']); ?>" method="post">
       <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="ctid">
       <input type="hidden" name="send-time" class="example"   value="" id="cstime">
       <input type="hidden" name="service-id" class="example"  value="N"  id="csid">
       <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="corderserial">
       <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="ctorihikiid">
       <input type="hidden" name="input-no1" class="example"   value="<?php echo h($res["Response"]["input-no1"]);?>"  id="cinput01">
       <input type="hidden" name="input-no2" class="example"   value="<?php echo h($res["Response"]["input-no2"]);?>"  id="cinput02">
       <input type="hidden" name="kigyo-code" class="example"   value="<?php echo h($res["Response"]["kigyo-code"]);?>"  id="ckigyo-code">
       <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="creceipt-no">
       <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"      id="camount">
       <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"      id="cstamp">
    </form>

    <form name="formBack" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplOrderCancel']); ?>" method="post">
       <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="btid">
       <input type="hidden" name="send-time" class="example"   value="<?php echo date('YmdHis'); ?>" id="bstime">
       <input type="hidden" name="service-id" class="example"  value="N"  id="bsid">
       <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="borderserial">
       <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="btorihikiid">
       <input type="hidden" name="input-no1" class="example"   value="<?php echo h($res["Response"]["input-no1"]);?>"  id="binput01">
       <input type="hidden" name="input-no2" class="example"   value="<?php echo h($res["Response"]["input-no2"]);?>"  id="binput02">
       <input type="hidden" name="kigyo-code" class="example"   value="<?php echo h($res["Response"]["kigyo-code"]);?>"  id="bkigyo-code">
       <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="breceipt-no">
       <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"      id="bamount">
       <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"      id="bstamp">
       <input type="hidden" name="back" class="example"   value="1"      id="bback">
    </form>

    <form name="formReceipt" action="" method="post">
       <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tid">
       <input type="hidden" name="send-time" class="example"   value="<?php echo $res["Response"]["reply-time"];?>" id="stime">
       <input type="hidden" name="service-id" class="example"  value="N"  id="sid">
       <input type="hidden" name="order-serial" class="example"  value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserial">
       <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiid">
       <input type="hidden" name="input-no1" class="example"   value="<?php echo h($res["Response"]["input-no1"]);?>"  id="input01">
       <input type="hidden" name="input-no2" class="example"   value="<?php echo h($res["Response"]["input-no2"]);?>"  id="input02">
       <input type="hidden" name="kigyo-code" class="example"   value="<?php echo h($res["Response"]["kigyo-code"]);?>"  id="kigyo-code">
       <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="receipt-no">
       <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"      id="amount">
       <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"      id="stamp">
    </form>

    <form name="formReceiptAfter" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplDisplayCashRegist']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="afttid">
           <input type="hidden" name="send-time" class="example" " value="<?php echo $res["Response"]["reply-time"];?>" id="aftstime">
           <input type="hidden" name="service-id" class="example"  value="N"  id="aftsid">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="aftorderserial">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="afttorihikiid">
           <input type="hidden" name="kigyo-code" class="example"   value="<?php echo h($res["Response"]["kigyo-code"]);?>"  id="aftkigyo-code"><!-- 企業名 -->
           <input type="hidden" name="receipt-no" class="example"  value="<?php echo h($res["Response"]["receipt-no"]);?>" id ="aftreceiptno"><!-- 収納企業 -->
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="aftamount">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="aftstamp">
           <input type="hidden" name="input-no1" class="example"   value="<?php echo h($res["Response"]["input-no1"]);?>"  id="aftinput01">
           <input type="hidden" name="input-no2" class="example"   value="<?php echo h($res["Response"]["input-no2"]);?>"  id="aftinput02">
    </form>

    <form name="formSystemError" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplDisplaySystemError']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidsyserror">
           <input type="hidden" name="systemErrorMessage" class="example" value="" id="semsyserror">
		   <input type="hidden" name="toppage" class="example" value="" id="tpsyserror">
     </form>

     <form name="formSystemErrorFatal" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplDisplaySystemError']); ?>" method="post">
           <input type="hidden" name="systemErrorMessage" class="example" value="" id="semsyserrorf">
		   <input type="hidden" name="toppage" class="example" value="<?php echo h($res["Response"]["toppage"]);?>" id="tpsyserrorf">
		   <input type="hidden" name="fatalError" class="example" value="1" id="fesyserrorf">
		             <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tidsyserror">
         <input type="hidden" name="addErrorMessage" class="example" value="" id="asyserrorf">
     </form>

     <input id="cancelbtn" onClick="chkEnableCancel()" value="取消" type="button"
          style="position: absolute; left: 280px; top: 360px; width: 248px; height: 75px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#66CC00;" >
     </input>

<!--    <div id="cancelbtn" style="text-align: center; position: absolute; left: 280px; top: 360px; display: block;"> -->
<!--      <a href="javascript:chkEnableCancel()"> -->
<!--        <img style="border: 0px solid ;width: 248px; height: 80px;" alt="" src="../img/btncancel.png"> -->
<!--      </a> -->

      <br>
    </div>
    <table class="footTBL" style="width:800px;" border="0" bordercolor="#888888" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 130px; height: 110px;">

            <input id="back" onClick="chkEnableCancel()" value="戻る" type="button"
                 style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

<!--          <a href="javascript:chkEnableBack()" id="back"> -->
<!--            <img id="bback" style="border: 0px none ; width: 124px; height: 110px;" alt="" src="../img/btnback.png"> -->
<!--          </a> -->

          </td>
          <td style="width: 520px; height: 110px;">
            <?php if ($res['Response']['message'] == '' ): ?>
               <div style="" class="message" id="cng">内容を確認し、完了ボタンを押してください。 </div>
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
<!--              <img id="bnext" style="border: 0px none ; width: 124px; height: 110px;" alt="" src="../img/btnfinish.png"> -->
<!--            </a> -->
<!--            <a href="javascript:printReceiptForm()" id="reprint"> -->
<!--              <img id="bprint" style="border: 0px none ; width: 124px; height: 110px;" alt="" src="../img/btnprint.png"> -->
<!--            </a> -->

          </td>
        </tr>
      </tbody>
    </table>
  </body>
</html>
