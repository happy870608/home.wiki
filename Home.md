{{CCU Taiwan/nav}}
<html>
<head>
<script>
        $(function () {
            $("#gotop").click(function () {
                jQuery("html,body").animate({
                    scrollTop: 0
                }, 1000);
            });
            $(window).scroll(function () {
                if ($(this).scrollTop() > 300) {
                    $('#gotop').fadeIn("fast");
                } else {
                    $('#gotop').stop().fadeOut("fast");
                }
            });
        });

</script>
<style>
html {
  scroll-behavior: smooth;
}
/*first picture*/
.imgtop{
	position: relative;
	top: 0%;
	left: 0%;
	bottom:0%;
	width: 100%;
	height: 100%;
	object-fit: fill;
	z-index: 1;
}
#gotop
    {
        display: none;
        position: fixed;
        bottom: 20px;
	left:95%;
        cursor: pointer;
        z-index: 999;
    }
.container {
	  position: relative;
	  width: 100%;
	  height:100vh;
}
.container a {
  position: absolute;
  top: 85%;
  left: 60%;
  height: 2%;
  z-index: 3;
  transition: .5s ease;
}
.container a:hover {
 -moz-transform: scale(1.05);
-ms-transform: scale(1.05);
-o-transform: scale(1.05);
-webkit-transform: scale(1.05);
transform: scale(1.05);
opacity: .5;
}
.imggotop{
	width:70%;
	height:70%;
}
/*background*/
.background{
	height:100vh;
	background-color:#CFAD88;
	 font-size:14pt;
  line-height:25px;
}
.textbackground{
	width:30%;
	height:55vh;
	padding-top:15%;
	margin-left:10%;
        margin-right:5%;
	float:left;
	text-align: justify;　/*　Firefox到此即可對齊　*/
	text-justify: auto;
        font-size:120%;
}
.gifbackground{
	width:40%;
	margin-top:10%;
	margin-left:4%;
	float:left;
        border:2px black solid;
}
/*problem*/
.problem{
	height:100vh;
	background-color:#C69C6F;
	 font-size:14pt;
  line-height:25px;
}
.textproblem{
	width:30%;
	height:56vh;
	padding-top:13%;
	margin-right:13%;
        margin-left:2%;
	float:right;
	text-align: justify;　/*　Firefox到此即可對齊　*/
	text-justify: auto;
        font-size:120%;
}
.gifproblem{
	width:40%;
	margin-top:10%;
	margin-left:10%;
	float:left;
        border:2px black solid;
}
/*problem*/
.project{
	height:80vh;
	background-color:#CFAD88;
	 font-size:14pt;
  line-height:25px;
        padding-bottom:20vh; 
}
.textproject{
	width:30%;
	height:60vh;
	padding-top:12%;
	margin-left:10%;
        margin-right:5%;
	float:left;
	text-align: justify;　/*　Firefox到此即可對齊　*/
	text-justify: auto;
        font-size:120%;
}
.gifproject{
	width:40%;
	margin-top:10%;
	margin-left:4%;
	float:left;
        border:2px black solid;
}
/*scroll down button*/
.downbotton{
	clear:both;
	left:50%;
	text-align:center;
	color:black;
}
.downbotton a{
	padding-bottom:10%;
	position: static;
	margin-bottom:25%;
	color:black;
	text-decoration:none;
}
.downbotton a:hover{
-moz-transform: scale(1.15);
-ms-transform: scale(1.15);
-o-transform: scale(1.15);
-webkit-transform: scale(1.15);
transform: scale(1.15);
opacity: .5;
 }




/*FOOTER*/
#footer{
	padding-top:-20%;
	clear:both;
	height:20vh;
        width:100%;
	position: absolute;
	bottom: 0;
	background-color:#BDC0BF;
}
.ttf{
	width:25%;
	padding-top:7%;
	float:left;
	text-align: center;
	font-size:180%;
	line-height:5vh;      
}
.university{
	width:13vw;
	padding-top:6vh;
        padding-right:2%;
	float:left;
	text-align: center;     
}
.ttco{
	width:10vw;
	padding-top:4vh;
	float:left;
	text-align: left;
	font-size:20pt;
	line-height:40px;    
	padding-left:1vw; 
}
.ttfff{
margin-top:2vh;
padding-left:1vw;
float:left;
text-align: left; 
font-size:90%;    
width:50vw;
}
.imgfo{
width:9vw;
padding-top:4vh;
float:left;
}
.contactus{
width:4vw;
padding-top:6vh;
float:left;
}

</style>
</head>
<body>
<div id="wrapper">
<div id="gotop"><img src="https://2019.igem.org/wiki/images/b/b8/T--CCU_Taiwan--pig003.png" class="imggotop">
</div>
<div class="container">
<img src="https://2019.igem.org/wiki/images/b/b6/T--CCU_Taiwan--homeme.png" class="imgtop">
 <a href="#section1" id= ><img src="https://2019.igem.org/wiki/images/4/4f/T--CCU_Taiwan--down.png" width="60px" height="60px">
</a>
</div>

</div>
<!--------------------background------------------------>
<div class="background" id="section1">
<div class="textbackground">
During our brainstorming session in Dec 2018, numerous pig carcasses floated onto the coastline of Kinmen, Taiwan, and tested positive for African swine fever virus (ASFV). This event serves as a reminder of the severity of the ASFV plague in the Asia continent.
</div>
<div class="gifbackground">
<img src="https://2019.igem.org/wiki/images/6/62/T--CCU_Taiwan--first1.gif"  style="height:100%;width:100%;">
</div><br>
<div  class="downbotton"><a href="#section2" ><img src="https://2019.igem.org/wiki/images/4/4f/T--CCU_Taiwan--down.png" width="60" height="60" ></a></div>

</div>
<!--------------------problem------------------------>
<div class="problem" id="section2">
<div class="textproblem">
Currently there are around 5.5 million pigs in Taiwan. If the plague were spread to Taiwan, the effects on Taiwanese society and the domestic economy will be unmeasurable, considering the massive dependency of the population on pork products.
</div>
<div class="gifproblem">
<img src="https://2019.igem.org/wiki/images/9/9d/T--CCU_Taiwan--second.gif"  style="height:100%;width:100%;">
</div>
<div  class="downbotton"><a href="#section3" ><img src="https://2019.igem.org/wiki/images/4/4f/T--CCU_Taiwan--down.png" width="60" height="60" ></a></div>
</div>
<!--------------------project------------------------>
<div class="project" id="section3">
<div class="textproject">To prevent this tragedy, we decided to develop a device to prevent a widespread epidemic by early detection of ASFV. Thus, we have designed an automated, portable, user-friendly robotic testing instrument called ASFAST. The machine provides a minilab employing the specialized functions of the CRISPR-Cas system and  fluorescent dye, PicoGreen.
</div>
<div class="gifproject">
<img src="https://2019.igem.org/wiki/images/0/06/T--CCU_Taiwan--third1.gif" style="height:100%;width:100%;">
</div>
</div>
<!-----------------------------footer------------------------------------------------------>
<footer id="footer">
<div class="ttf"></div>
<div class="imgfo"><img src="https://2019.igem.org/wiki/images/8/8d/T--CCU_Taiwan--logo1.png"  style="height:70%;width:70%;"></div>
<div class="imgfo"><img src="https://2019.igem.org/wiki/images/2/2d/T--CCU_Taiwan--logofinal.png"  style="height:70%;width:70%;"></div>
<div class="university"><img src="https://2019.igem.org/wiki/images/c/ce/T--CCU_Taiwan--ccu.jpeg"  style="height:50%;width:80%;"></div>
<div class="contactus"><a href="https://www.facebook.com/ccuigemteam/" ><img src="https://2019.igem.org/wiki/images/7/76/T--CCU_Taiwan--face.png"  height=50 width=50></a></div>
<div class="contactus"><a href="https://www.instagram.com/ccuigem/" ><img src="https://2019.igem.org/wiki/images/3/3a/T--CCU_Taiwan--ins.png" height=50  width=50></a></div>
<div class="contactus"><a href="mailto:ccuigemteam@gmail.com" ><img src="https://2019.igem.org/wiki/images/5/5c/T--CCU_Taiwan--email.png" height=50  width=50></a></div>
</footer>
</div>
</body>
</html>

