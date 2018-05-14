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
    <style type="text/css">
    input[disabled]{
        color: #000000;
        background-color: transparent;
        border: none;
        cursor:not-allowed; /* 禁止カーソル */
    }
    </style>
    <script type="text/javascript"><!--
    var bcdnum = ""; /* バーコード */
    var bcdflg = 0; /* 0：番号1入力、1：番号2入力 */
    var inputPlace = "";

    /* 通信中フラグ */
    var asyncCommFlg = 0;


/* ブリンク処理を展開 */
<?php echo $this->element('/BizAgent/blinkFunction') ?>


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

  function isNotNumber(chk) {
    if (chk.match(/[^0-9]+/)) {
      return true;
    } else {
      return false;
    }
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
        } else {
            obj.value += num;
        }
        obj.focus();
    }

    function onNum() {
        inputPlace = "num";
    }

    function onHidnum() {
        inputPlace = "hidnum";
    }

	function setFuriwake() {

	    var obj2 = document.getElementById("back");
    	if( obj2.addEventListener ) {
        	obj2.addEventListener( 'click', furiwake, false );
    	}
    	else if( obj2.attachEvent ) {
        	obj2.attachEvent( 'onclick',
            	function() { furiwake.apply( obj2, arguments ); } );
    	}
    	else {
        	// not support.
    	}
	}

	function furiwake() {
		if (bcdflg == 0) {
			returnTopPage();
			return;
		}
		if (bcdflg == 1) {
			checkNum('default');
			return;
		}
	}


	function furiwakeExecute() {
		if (bcdflg == 0) {
			checkNum('num1');
			return;
		}
		if (bcdflg == 1) {
			checkNum('num2');
			return;
		}
	}

    function checkNum(func) {
        var msg1 = "バーコードを読み込むか、テンキーで入力してください。";
        var err1 = "番号１が入力されていません。（５）";
        var err2 = "番号２が入力されていません。（７）";
        var errnum1 = "番号１は数字で入力してください。（６）";
        var errnum2 = "番号２は数字で入力してください。（８）";

        // 注文照会中の場合は、処理を行わない。
        if (asyncCommFlg == 1) {
            return;
        }

        var countnum = document.getElementById("num").value.length;
        var counthidnum = document.getElementById("hidnum").value.length;
        if (func == "default") {
            bcdnum = "";
            bcdflg = 0;
            <!-- document.getElementById("back").href = "<?php echo h($res['Response']['toppage']); ?>"; -->
            <!-- document.getElementById("next").href = "javascript:checkNum('num1')"; -->

            document.getElementById("num").value = "";
            document.getElementById("hidnum").value = "";
            document.getElementById("hidmsg").style.display = "none";
            document.getElementById("hidnum").style.display = "none";
            document.getElementById("cng").innerHTML = msg1;
            document.getElementById("num").disabled = false;
            document.getElementById("num").focus();
        } else if (func == "num1") {
            if (countnum == 0) {
                document.getElementById("cng").innerHTML = err1;
                document.getElementById("num").focus();
                return;
            }
            if (isNotNumber(document.getElementById("num").value)) {
                document.getElementById("num").value = "";
                document.getElementById("cng").innerHTML = errnum1;
                document.getElementById("num").focus();
                return;
            }

<!--            document.getElementById("back").href = "javascript:checkNum('default')"; -->
<!-- document.getElementById("back").onclick = checkNum('default'); -->
            <!-- document.getElementById("back").onclick = "javascript:checkNum('default')"; -->

            document.getElementById("next").href = "javascript:checkNum('num2')";

            bcdflg = 1;
            document.getElementById("hidmsg").style.display = "block";
            document.getElementById("hidnum").style.display = "block";
            document.getElementById("cng").innerHTML = msg1;
            document.getElementById("num").disabled = true;
            document.getElementById("hidnum").focus();

        } else if (func == "num2") {
            if (counthidnum == 0) {
                document.getElementById("cng").innerHTML = err2;
                document.getElementById("hidnum").focus();
                return;
            }
            if (isNotNumber(document.getElementById("hidnum").value)) {
              document.getElementById("hidnum").value = "";
                document.getElementById("cng").innerHTML = errnum2;
                document.getElementById("hidnum").focus();
                return;
            }
            bcdflg = 2;
            document.getElementById("num").disabled = false;
            setCurrentDatetime();

            document.getElementById("processing").style.display="block";
   			blink();

        	asyncCommFlg = 1;

            document.form01.submit();
        } else {

        }
    }


    document.onkeydown = keydown;

    function showPPLMessage() {
    <?php if (!empty($res['Response']['message'])): ?>
      var pplmsg = "<?php echo $res['Response']['message']; ?>";
      document.getElementById("cng").innerHTML = pplmsg;
    <?php endif; ?>
    }

    /* スキャナ読み取り（キーダウンイベント）を取る */
    function keydown() {

        if (event.keyCode == 13) {
            if (bcdflg == 0) {
                if (bcdnum == "") {
                    return;
                }
                document.getElementById("num").value = bcdnum;
                checkNum('num1');
                bcdnum = "";
            } else if (bcdflg == 1) {
                document.getElementById("hidnum").value = bcdnum;
                checkNum('num2');
                bcdnum = "";
            } else {
                return;
            }
        } else {
            if (bcdflg == 0) {
                bcdnum += String.fromCharCode(event.keyCode);
            } else if (bcdflg == 1) {
                bcdnum += String.fromCharCode(event.keyCode);
            } else {
                return;
            }

        }

    }

	function returnTopPage() {
		if (asyncCommFlg == 1) {
			return;
		} else {
			document.formTopPage.submit();
		}
	}

    function initialSetup() {
    	document.getElementById("processing").style.display="none";
    	asyncCommFlg = 0;

        setFuriwake();
    }


// --></script>
  </head>
  <body class="ppl" style="width:800px;" onload="initialSetup();checkNum('<?php if (empty($res['Response']['input-no2'])) echo h('default'); else echo h('num1');?>');showPPLMessage();">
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
                  <td style="width: 500px; vertical-align: bottom; height: 50px;">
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
    <table style="text-align: left; width: 800px; height: 220px;" border="0" cellpadding="0" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 220px; vertical-align: top;">
            <form name="form01" action="<?php echo $this->Url->build(['controller'=>'BizPayPPLOrder', 'action'=>'pplOrderInquiry']); ?>" method="post">
              <table style="width: 150px;">
                <tbody>
                  <tr>
                    <td style="vertical-align: top; width: 150px;">
                      <font size="-1">番号1：</font>
                    </td>
                  </tr>
                  <tr>
                    <td style="width: 150px;">
                      <input style="font-size:20px;" name="input-no1" class="example" onfocus="onNum()" value="<?php echo h($res['Response']['input-no1']); ?>" id="num">
                    </td>
                  </tr>
                  <tr>
                    <td style="width: 150px;">
                        <div id="hidmsg"><font size="-1">番号2：</font></div>
                    </td>
                  </tr>
                  <tr>
                    <td style="width: 150px;">
                      <input style="display: none; font-size:20px;" name="input-no2" class="example" onfocus="onHidnum()"
                             value="<?php echo h($res['Response']['input-no2']); ?>" id="hidnum" type="text">
                    </td>
                  </tr>
                  <tr>
                    <td style="width: 150px;">
                       <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" id="tid">
                       <input type="hidden" name="send-time" class="example"  value="" id="stime">
                       <input type="hidden" name="service-id" class="example"  value="N"  id="sid">
                    </td>
                  </tr>
                </tbody>
              </table>
            </form>
          </td>
      <div><p style="position: relative;">
          <td style="width: 410px; height: 220px;">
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
                    <input value="５" class="tenKey" onclick="onTenkey('5')" type="button">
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

          <td style="width: 120px; vertical-align: top;">
            <table style="text-align: left; width: 131px; height: 220px;" border="0" cellpadding="0" cellspacing="0">
              <tbody>
                <tr>
                  <td style="text-align: left;">
<!--                <input id="clearline" onClick="onTenkey('CL')" value="全消去" type="button" -->
<!--                       style="width: 118px; height: 167px; font-size:20px;font-weight:bold; border-radius: 10px"> -->
                    <BUTTON style="width: 118px; height: 167px; font-size:20px;font-weight:bold; border-radius: 10px" type="submit" onclick="onTenkey('CL')">全消去</BUTTON>
<!--                <a href="javascript:onTenkey('CL')"> -->
<!--                  <img style="border: 0px solid ; width: 118px; height: 167px;" alt="" -->
<!--                     <?php if ($this->request->action == 'index' ): ?> -->
<!--                        src="img/btnreset.png"> -->
<!--                     <?php else: ?> -->
<!--                        src="../img/btnreset.png"> -->
<!--                      <?php endif; ?> -->
<!--                </a> -->
                  </td>
                </tr>
                <tr>
                  <td style="text-align: left;">
<!--                <input id="backspace" onClick="onTenkey('BS')" value="一文字消去&#13;&#10;←" type="button" -->
<!--                       style="width: 118px; height: 167px; font-size:20px;font-weight:bold; border-radius: 10px"> -->
                    <BUTTON style="width: 118px; height: 167px; font-size:18px;font-weight:bold; border-radius: 10px" type="submit" onclick="onTenkey('BS')">一文字消去<br>←</BUTTON>
<!--                <a href="javascript:onTenkey('BS')"> -->
<!--                  <img style="border: 0px solid ; width: 118px; height: 167px;" alt="" -->
<!--                      <?php if ($this->request->action == 'index' ): ?> -->
<!--                          src="img/btnbs.png"> -->
<!--                      <?php else: ?> -->
<!--                          src="../img/btnbs.png"> -->
<!--                       <?php endif; ?> -->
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

    <table class="footTBL" style="width:800px;" border="0" bordercolor="#888888" cellspacing="1">
      <tbody>
        <tr>
          <td style="width: 130px; height: 110px;">
<!--            <a href="javascript:returnTopPage()" id="back"> -->
<!--              <button type="button" onclick="javascript:returnTopPage()" </button> -->

                  <input id="back" onClick="" value="戻る" type="button"
                      style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
                  </input>

<!--              <img style="border: 0px solid ; width: 124px; height: 110px;" alt="" -->
<!--                <?php if ($this->request->action == 'index' ): ?> -->
<!--                    src="img/btnback.png"> -->
<!--                <?php else: ?> -->
<!--                    src="../img/btnback.png"> -->
<!--                 <?php endif; ?>  -->
<!--                </a> -->
          </td>
          <td style="width: 520px; height: 110px;">
            <?php if ($this->request->action == 'index' ): ?>
               <div class="message" id="cng"><?php echo h($res['Response']['message']); ?></div>
            <?php elseif ($this->request->action == 'pplOrderCancel' ): ?>
               <div class="message" id="cng"><?php echo h($res['Response']['message']); ?></div>
            <?php else: ?>
                <div class="message" id="cng"><?php echo h($res['Response']['message']); ?></div>
             <?php endif; ?>
          </td>
          <td style="width: 130px; height: 110px;">

            <input id="next" onClick="furiwakeExecute()" value="次へ" type="button"
                style="width: 124px; height: 110px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
            </input>

 <!--           <a href="javascript:checkNum('num1')" id="next">  -->
 <!--             <img id="bnext" style="border: 0px solid ; width: 124px; height: 110px;" alt="" -->
 <!--                 <?php if ($this->request->action == 'index' ): ?> -->
 <!--                  src="img/btnnext.png"> -->
 <!--                 <?php else: ?> -->
 <!--                   src="../img/btnnext.png"> -->
 <!--                  <?php endif; ?> -->
 <!--            </a> -->
          </td>
        </tr>
      </tbody>
    </table>
  </body>
</html>