<!DOCTYPE html>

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

function setCurrentDatetimeStime() {
    obj = document.getElementById('stime');
        obj.value = getCurrentDateTime();
}

function setCurrentDatetimeStimeA() {
    obj = document.getElementById('stimea');
        obj.value = getCurrentDateTime();
}

// --></script>
  </head>
  <body class="pin" style="width:800px;">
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
          <td class="odd1" style="width: 50px; text-align: center;" center><?php echo h($res["Response"]["stamp"]);?>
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
    <br>
    <br>
    <br>
    <br>
    <br>

    <form name="formCancel" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidOrderStop']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tid">
           <input type="hidden" name="send-time" class="example" " value="" id="stime">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sid">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderserial">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiid">
            <input type="hidden" name="pin-no" class="example"  value="<?php echo $res["Response"]["pin-no"];?>"  id="pinno">
           <input type="hidden" name="shohin-mei" class="example"   value="<?php echo h($res["Response"]["shohin-mei"]);?>"  id="shohinmeia">
           <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="kigyo-codea">
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="amounta">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="stampa">

    </form>

    <form name="formConfirmReceipt" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidConfirmCashRegist']); ?>" method="post">
           <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tida">
           <input type="hidden" name="send-time" class="example"  value="<?php echo h($res["Response"]["send-time"]);?>" id="stimea">
            <input type="hidden" name="service-id" class="example"  value="P"  id="sida">
           <input type="hidden" name="order-serial" class="example"   value="<?php echo h($res["Response"]["order-serial"]);?>"  id="orderseriala">
           <input type="hidden" name="torihiki-id" class="example"   value="<?php echo h($res["Response"]["torihiki-id"]);?>"  id="torihikiid">
            <input type="hidden" name="pin-no" class="example"  value="<?php echo $res["Response"]["pin-no"];?>"  id="pinnoa">
           <input type="hidden" name="shohin-mei" class="example"   value="<?php echo h($res["Response"]["shohin-mei"]);?>"  id="shohinmeia">
           <input type="hidden" name="receipt-no" class="example"   value="<?php echo h($res["Response"]["receipt-no"]);?>"  id="kigyo-codea">
           <input type="hidden" name="amount" class="example"   value="<?php echo h($res["Response"]["amount"]);?>"  id="amounta">
           <input type="hidden" name="stamp" class="example"   value="<?php echo h($res["Response"]["stamp"]);?>"  id="stampa">

     </form>

    <table class="footTBL" style="width:800px;" border="0" bordercolor="#888888" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 130px; height: 110px;">

            <input id="back" onClick="setCurrentDatetimeStime();formCancel.submit()" value="戻る" type="button"
                 style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

<!--          <a href="javascript:setCurrentDatetimeStime();formCancel.submit()" id="back"> -->
<!--            <img id="bback" style="border: 0px none ; width: 128px; height: 111px;" alt="" src="../img/btnstop.png"> -->
<!--          </a> -->

          </td>
          <td style="width: 520px; height: 110px;">
            <?php if ($res['Response']['message'] == '' ): ?>
              <div style="" class="message" id="cng">入金が完了したら、受領を押してください。 </div>
            <?php else: ?>
               <div style="" class="message" id="cng"><?php echo h($res['Response']['message']); ?> &nbsp; &nbsp; &nbsp;&nbsp; </div>
             <?php endif; ?>
          </td>
          <td style="width: 130px; height: 110px;">

            <input id="next" onClick="formConfirmReceipt.submit()" value="受領" type="button"
                style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

<!--          <a href="javascript:formConfirmReceipt.submit()" id="next"> -->
<!--            <img id="bnext" style="border: 0px none ; width: 128px; height: 111px;" alt="" src="../img/btnreceipt.png"> -->
<!--          </a> -->

          </td>
        </tr>
      </tbody>
    </table>
  </body>
</html>
