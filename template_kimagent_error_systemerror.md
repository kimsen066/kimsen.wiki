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
    <title>システム障害ダイアログ</title>
    <?php if ($this->request->action == 'index' ): ?>
          <link href="css/default.css" rel="stylesheet" type="text/css">
    <?php else: ?>
          <link href="../css/default.css" rel="stylesheet" type="text/css">
    <?php endif; ?>
    <style type="text/css"></style>
    <script type="text/javascript"><!--

function topPageReturn() {
	document.formTopPage.submit();
}
function indexReturn() {
	document.formIndex.submit();
}

// --></script>
  </head>
  <body class="pin" style="width:750px;" onload="">
    <br>
    <br>
    <table class="headTBL" style="width:750px;" border="1" cellpadding="0" cellspacing="0">
      <tbody>
        <tr>
          <td>
          <table style="text-align: left; background-color: rgb(204, 204, 204); width: 750px; height: 50px;" border="0" cellpadding="0" cellspacing="0">
            <tbody>
              <tr>
                <td style="width: 133px; height: 50px;">

                <?php if ($this->request->action == 'index' ): ?>
                	<img style="width: 133px; height: 47px;" alt="" src="img/bizicon.jpg">
     			<?php else: ?>
    				<img style="width: 133px; height: 47px;" alt="" src="../img/bizicon.jpg">
    			<?php endif; ?>

                </td>
                <td style="width: 174px; vertical-align: bottom; height: 50px;">
                <font style="font-weight: bold;" size="+3">Biz@gent</font>
                </td>
                <td style="width: 455px; vertical-align: bottom; height: 50px;">
                <font size="+2"></font>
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
          <font size="+2"><b>システム障害</b></font>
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
    <table style="border-color: rgb(255, 255, 255); border-width: 0px; border-collapse: collapse; width: 700px; height: 150px;" border="0" bordercolor="#888888" cellspacing="0">
      <tbody>
        <tr>
          <td style="width: 20px; height: 165px;">
            <br>
          </td>
          <td style="width: 570px; height: 165px;">
            <div class="message" id="cng" style="border: 3px groove rgb(111, 111, 111); padding: 5px; height: 145px; margin-left: 0px; width: 680px;"><?php echo h($res["Response"]["systemErrorMessage"]);?><br></div>
          </td>
          <td style="width: 20px; height: 165px;">
            <br>
          </td>
        </tr>
      </tbody>
    </table>

    <br>

    <form name="formTopPage" action="<?php echo h($res['Response']['toppage']) ?>" method="get">
     </form>
    <form name="formIndex" action="<?php echo $this->Url->build(['controller'=>$this->name, 'action'=>'index',  "?" => ["terminal-id" => h($res["Response"]["terminal-id"])]]); ?>" method="get">
         <input type="hidden" name="terminal-id" class="example" value="<?php echo h($res["Response"]["terminal-id"]);?>" >
     </form>

    <table class="footTBL" style="width:750px;" border="0" bordercolor="#888888" cellspacing="0">
      <tbody>
        <tr>
          <td style="text-align: center; width: 750px; height: 90px;">
          <?php if (isset($res["Response"]["fatalError"])): ?>
<!--              <a href="<?php echo h($res["Response"]["toppage"]); ?>" id="back"> -->
              <input id="back" onClick="topPageReturn()" value="戻る" type="button"
                style="width: 200px; height: 90px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
              </input>
          <?php else: ?>
<!--              <a href="<?php echo $this->Url->build(['controller'=>$this->name, 'action'=>'index',  "?" => ["terminal-id" => h($res["Response"]["terminal-id"])]]); ?>" id="back"> -->
              <input id="back" onClick="indexReturn()" value="戻る" type="button"
                style="width: 200px; height: 90px; font-size:30px;font-weight:bold; border-radius: 10px; background-color:#FF66FF;" >
              </input>
          <?php endif; ?>

<!--                <?php if ($this->request->action == 'index' ): ?> -->
<!--                	<img id="bback" style="text-align: center; border: 0px none ; width: 200px; height: 90px;" alt="" src="img/btndlgback.png"> -->
<!--     			<?php else: ?> -->
<!--     				<img id="bback" style="text-align: center; border: 0px none ; width: 200px; height: 90px;" alt="" src="../img/btndlgback.png"> -->
<!--       			<?php endif; ?> -->

<!--           </a> -->
          </td>
        </tr>
      </tbody>
    </table>
  </body>
</html>