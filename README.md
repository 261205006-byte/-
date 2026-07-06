<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <title>同じ位置に画像を重ねる</title>
</head>
<body>

<div style="position: relative; width: 480px; height: 374px; font-family: sans-serif;">
  
  <img src="bg0.png" style="position: absolute; left: 0; top: 0;">

  <img src="butterfly.gif" style="position: absolute; left: 75%; top: 75%;">
  <img src="butterfly.gif" style="position: absolute; left: 40%; top: 60%;"> 
  <img src="butterfly.gif" style="position: absolute; left: 15%; top: 80%;"> 

  <div style="position: absolute; left: 20px; top: 20px; background-color: rgba(255, 255, 255, 0.75); padding: 10px 15px; border-radius: 4px; max-width: 80%;">
    <p style="margin: 0 0 6px 0; font-size: 16px; font-weight: bold; color: #c7254e;">ぽかぽか陽気の穏やかな朝</p>
    <p style="margin: 0; font-size: 16px; font-weight: bold; color: #c7254e;">花畑では、蝶々がのんびり飛んでいます</p>
  </div>

</div> </body>
</html>
