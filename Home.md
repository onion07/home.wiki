<!DOCTYPE html>
<!--
Created using JS Bin
http://jsbin.com

Copyright (c) 2015 by anonymous (http://jsbin.com/hezijajane/1/edit)

Released under the MIT license: http://jsbin.mit-license.org
-->
<meta name="robots" content="noindex">
<html>
<head>
  <meta charset="utf-8">
  <title>JS Bin</title>
  <style type="text/css">
    .circle_process{
        position: relative;
        width: 199px;
        height : 200px;
    }
    .circle_process .wrapper{
        width: 100px;
        height: 200px;
        position: absolute;
        top:0;
        overflow: hidden;
    }
    .circle_process .right{
        right:0;
    }
    .circle_process .left{
        left:0;
    }
    .circle_process .circle{
        width: 160px;
        height: 160px;
        border:20px solid transparent;
        border-radius: 50%;
        position: absolute;
        top:0;
        transform : rotate(-135deg);
    }
    .circle_process .rightcircle{
        border-top:20px solid green;
        border-right:20px solid green;
        right:0;
    }
    .circle_process .leftcircle{
        border-bottom:20px solid green;
        border-left:20px solid green;
        left:0;
    }
    h2{
        position: absolute;
        top: 50%;
        margin:-15px 0 0 0 ;
        width:100%;
        height: 30px;
        line-height: 30px;
        text-align: center;
    }
</style>
</head>
<body>

<div class="circle_process">
    <h2 id="show"></h2>
    <div class="wrapper right">
        <div class="circle rightcircle" id="rightcircle"></div>
    </div>
    <div class="wrapper left">
        <div class="circle leftcircle" id="leftcircle"></div>
    </div>
</div>
<script type="text/javascript">
        var getTime = function (){
            var date = new Date();
            var second = date.getSeconds();

            var rightcircle = document.getElementById('rightcircle');
            var leftcircle = document.getElementById('leftcircle');
            var show = document.getElementById('show');

            show.innerHTML = second+'s';

            if(second<=30){
                rightcircle.style.cssText = "transform: rotate("+ (-135+6*second) +"deg)";
                leftcircle.style.cssText = "transform: rotate(-135deg)";
            }else{
                rightcircle.style.cssText = "transform: rotate(45deg)";
                leftcircle.style.cssText = "transform: rotate("+ (-135+6*(second-30)) +"deg)";
            }
        };
        setInterval(function(){
            getTime();
        }, 1000)
</script>
</body>
</html>