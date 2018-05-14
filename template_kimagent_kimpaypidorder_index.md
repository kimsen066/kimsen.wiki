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
    <title>番号入力</title>
    <?php if ($this->request->action == 'index' ): ?>
          <link href="css/default.css" rel="stylesheet" type="text/css">
    <?php else: ?>
          <link href="../css/default.css" rel="stylesheet" type="text/css">
    <?php endif; ?>

    <script type="text/javascript"><!--
    var bcdnum = ""; /* バーコード */
    var inputPlace = "";

    /* 通信中フラグ */
    var asyncCommFlg = 0;

/* ブリンク処理を展開 */
<?php echo $this->element('/BizAgent/blinkFunction') ?>


  function chkInputAndCallOrderInquiry() {

         // 注文照会中の場合は、処理を行わない。
        if (asyncCommFlg == 1) {
            return;
        }

   		setCurrentDatetime();

        var err1 = "商品コードが指定されていません。（３）";
        var errnum1 = "商品コードは数字で入力してください。（４）";

        var len = document.getElementById('pinno').value.length;
        if (len == 0) {
           document.getElementById("cng").innerHTML = err1;
           document.getElementById("pinno").focus();
           return;
        }

    var num = document.getElementById('pinno').value;

    if (num.match(/[^0-9]+/)) {
      document.getElementById("cng").innerHTML = errnum1;
      document.getElementById("pinno").focus();
             return;
    }

   	document.getElementById("processing").style.display="block";
   	blink();

	 asyncCommFlg = 1;

     document.formPidOrderInquiry.submit();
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

  function setCurrentDatetime() {
    obj = document.getElementById('stime');
        obj.value = getCurrentDateTime();
  }

    function onTenkey(num) {
        if (inputPlace == "") {
            return;
        }
        var obj;
        obj = document.getElementById(inputPlace);
        var str = obj.value;
        if (num == "BS") {
            if (str.length > 0) {
                obj.value = str.substr(0, str.length - 1);
            }
        } else if (num == "CL") {
            obj.value = "";
            bcdnum = "";
        } else {
            obj.value += num;
        }
        obj.focus();
    }

    function onNum() {
        inputPlace = "pinno";
    }


    document.onkeydown = keydown;

    /* スキャナ読み取り（キーダウンイベント）を取る */
    function keydown() {
        if (event.keyCode == 13) {
            document.getElementById("pinno").value = bcdnum;
            chkInputAndCallOrderInquiry();
//            checkNum();
        } else {
            bcdnum += String.fromCharCode(event.keyCode);        }
    }

	function returnTopPage() {
		if (asyncCommFlg == 1) {
			return;
		} else {
			document.formTopPage.submit();
		}
	}

    function initial() {
    		document.formPidOrderInquiry.pinno.focus();
     		document.getElementById("processing").style.display="none";
     		asyncCommFlg = 0;
    }

// --></script>
  </head>
  <body class="pin" style="width:800px;" onload="initial()">
    <br>
    <br>
    <table class="headTBL" style="width:800px;" border="1" cellpadding="0" cellspacing="0">
      <tbody>
        <tr>
          <td>
            <table style="text-align: left; background-color: rgb(204,204, 204); width: 800px; height: 60px;" border="0" cellpadding="0" cellspacing="0">
              <tbody>
                <tr>
                  <td style="width: 133px; height: Z0px;">
                    <img style="width: 133px; height: 60px;" alt=""
                      <?php if ($this->request->action == 'index' ): ?>
                           src="img/bizicon.jpg">
                         <?php else: ?>
                           src="../img/bizicon.jpg">
                         <?php endif; ?>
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
    <table style="text-align: left; width: 800px; height: 220px;" border="0" cellpadding="0" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 220px; vertical-align: top;">
            <form name="formPidOrderInquiry" action="<?php echo $this->Url->build(['controller'=>'BizPayPIDOrder', 'action'=>'pidOrderInquiry']); ?>" method="post">
              <table style="width: 150px;">
                <tbody>
                  <tr>
                    <td style="vertical-align: top; width: 150px;"class="td1">
                      <font size="-1">番号</font>
                    </td>
                  </tr>
                  <tr>
                    <td style="width: 150px;">
                       <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res['Response']['terminal-id']); ?>" id="tid">
                       <input type="hidden" name="send-time" class="example" " value="" id="stime">
                       <input type="hidden" name="service-id" class="example"  value="P"  id="sid">
                       <input name="pin-no" style="font-size:20px;" class="example" onfocus="onNum()"  value="<?php echo h($res['Response']['pin-no']); ?>" id="pinno">
                     </td>
                  </tr>
                  <tr>
                    <td>
                      <input style="display: none;" >
                    </td>
                  </tr>
                </tbody>
              </table>
            </form>
          </td>
     <div><p style="position: relative;">
          <td style="left; width: 410px; height: 220px;">
            <table style="width: 410px; height: 220px;">
              <tbody>
                <tr>
                  <td class="td1">
                    <input value="７" class="tenKey" onclick="onTenkey('7')" type="button">
                  </td>
                  <td class="td1">
                    <input value="８" class="tenKey" onclick="onTenkey('8')" type="button">
                  </td>
                  <td class="td1">
                    <input value="９" class="tenKey" onclick="onTenkey('9')" type="button">
                  </td>
                </tr>
                <tr>
                  <td class="td1">
                    <input value="４" class="tenKey" onclick="onTenkey('4')" type="button">
                    </td>

                  <td class="td1">
                    <input value="５" class="tenKey" onclick="onTenkey('5')" id="button5" type="button">


                   </td>

                  <td class="td1">
                    <input value="６" class="tenKey" onclick="onTenkey('6')" type="button">
                  </td>
                </tr>
                <tr>
                  <td class="td1">
                    <input value="１" class="tenKey" onclick="onTenkey('1')" type="button">
                  </td>
                  <td class="td1">
                    <input value="２" class="tenKey" onclick="onTenkey('2')" type="button">
                  </td>
                  <td class="td1">
                    <input value="３" class="tenKey" onclick="onTenkey('3')" type="button">
                  </td>
                </tr>
                <tr>
                  <td class="td1">
                    <input value="０" class="tenKey" onclick="onTenkey('0')" type="button">
                  </td>
                  <td colspan="2" class="td1">
                    <br>
                  </td>
                </tr>
              </tbody>
            </table>
          </td>
          <span id="processing" style="position: absolute; top: 200px;left: 370px; color: red; font-size: 1cm; font-family: sans-serif; font-weight: bold;">
      通信中。。。</span>
     </p></div>

          <td style="left; width: 120px; vertical-align: top;">
            <table style="text-align: left; width: 131px; height: 220px;" border="0" cellpadding="0" cellspacing="0">
              <tbody>
                <tr>
                  <td style="text-align: left;">
                    <BUTTON style="width: 118px; height: 167px; font-size:20px;font-weight:bold; border-radius: 10px" type="submit" onclick="onTenkey('CL')">全消去</BUTTON>
<!--                <a href="javascript:onTenkey('CL')"> -->
<!--                  <img style="border: 0px solid ; width: 118px; height: 167px;" alt="" -->
<!--                      <?php if ($this->request->action == 'index' ): ?> -->
<!--                        src="img/btnreset.png"> -->
<!--                     <?php else: ?> -->
<!--                        src="../img/btnreset.png"> -->
<!--                      <?php endif; ?> -->
<!--                </a> -->
                  </td>
                </tr>
                <tr>
                  <td style="text-align: left;">
                    <BUTTON style="width: 118px; height: 167px; font-size:18px;font-weight:bold; border-radius: 10px" type="submit" onclick="onTenkey('BS')">一文字消去<br>←</BUTTON>
<!--                <a href="javascript:onTenkey('BS')"> -->
<!--                  <img style="border: 0px solid ; width: 118px; height: 167px;" alt="" -->
<!--                       <?php if ($this->request->action == 'index' ): ?> -->
<!--                          src="img/btnbs.png"> -->
<!--                       <?php else: ?> -->
<!--                          src="../img/btnbs.png"> -->
<!--                        <?php endif; ?> -->
<!--                </a> -->
                  </td>
                </tr>
              </tbody>
            </table>
          </td>
        </tr>
      </tbody>
    </table>

    <form name="formTopPage" action="<?php echo h($res['Response']['toppage']) ?>" method="get">
    </form>

    <table class="footTBL" style="width:800px;" border="0" bordercolor="#888888" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 130px; height: 110px;">

            <input id="back" onClick="returnTopPage()" value="戻る" type="button"
                 style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

<!--            <a href="javascript:returnTopPage()" id="back">  -->
<!--              <img style="border: 0px solid ; width: 124px; height: 110px;" alt="" -->
<!--                <?php if ($this->request->action == 'index' ): ?> -->
<!--                    src="img/btnback.png"> -->
<!--                <?php else: ?> -->
<!--                    src="../img/btnback.png"> -->
<!--                 <?php endif; ?> -->
<!--            </a> -->

          </td>
          <td style="center; width: 520px; height: 110px;">
            <?php if ($this->request->action == 'index' ): ?>
               <div class="message" id="cng"><?php echo h($res['Response']['message']); ?> </div>
            <?php elseif ($this->request->action == 'pidOrderCancel' ): ?>
               <div class="message" id="cng"><?php echo h($res['Response']['message']); ?> </div>
            <?php else: ?>
                <div class="message" id="cng"><?php echo h($res['Response']['message']); ?> </div>
            <?php endif; ?>
          </td>
          <td style="width: 130px; height: 110px;">

            <input id="next" onClick="chkInputAndCallOrderInquiry()" value="次へ" type="button"
                style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

<!--             <a href="javascript:chkInputAndCallOrderInquiry()" id="next"> -->
<!--              <img style="border: 0px solid ; width: 124px; height: 110px;" alt="" -->
<!--                <?php if ($this->request->action == 'index' ): ?> -->
<!--                    src="img/btnnext.png"> -->
<!--                <?php else: ?> -->
<!--                    src="../img/btnnext.png"> -->
<!--                <?php endif; ?> -->
<!--             </a> -->
           </td>
        </tr>
      </tbody>
    </table>
  </body>
</html>