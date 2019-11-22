{{CCU Taiwan/nav}}
<html>
<head>
<style>
html {
  scroll-behavior: smooth;
}
#wrapper{
  min-height: 100%; 
  font-size:14pt;
  line-height:25px; 
}
#contentbig {
	width:60%;
        margin-left:20%;/*一個區域的外邊界距離*/
　      margin-right:10%;
        padding-left:3%;/* DIV的內部距離*/
        padding-right:3%;
        background-color:#f1e7dd;
        text-align:center;
	padding-bottom:20vh; 
}
#title01 {
	text-align: left;/*置中  */
	font-size: 30pt;      
       line-height:30px;  
}

#title2 {
	text-align: center;/*置中  */
	font-size: 30pt;  
       line-height:30pt;
}
.content01{
	text-align: left;
    text-align: justify;　/*　Firefox到此即可對齊　*/
    text-justify: auto;
    font-size: 20px;
    line-height:30px;
}
.img01 {
    margin-top: 100px;
	width: 80%;
    margin-left:10%;
}
.img02{
	width:13%;
	height:13%;
	float:right;
}

#mySidenav a{
  position: fixed;
  left: -80px;
  transition: 0.3s;
  padding: 15px;
  width: 280px;
  text-decoration: none;
  font-size: 20px;
  color: white;
  border-radius: 0 5px 5px 0;
  text-align:right;
}

#mySidenav a:hover {
  left: 0;
}
#abc0 {
  top: 20%;
  background-color:#886136;
}
#abc {
  top: 30%;
  background-color:#C69C6F;
}

#abc1 {
  top: 40%;
  background-color: #886136;;
}

#abc2 {
  top: 50%;
  background-color:#C69C6F;
}

#abc3 {
  top: 60%;
  background-color: #886136;;
filter:Alpha(opacity=95);
zoom:1;
}

#abc4 {
  top:70%;
  background-color: #C69C6F;
filter:Alpha(opacity=95);
zoom:1;
}
.vedio1{
height:50vh;
text-align:center;
}
/*collabsible */
.wrap-collabsible {
  margin-bottom: 1.2rem 0;
}

input[type='checkbox'] {
  display: none;
}

.lbl-toggle {
  display: block;
  font-weight: bold;
  font-size: 1.2rem;
  text-transform: uppercase;
  text-align: left;
  padding: 1rem;
  color: #362714;
  background: #b28141;
  cursor: pointer;
  border-radius: 7px;
  transition: all 0.25s ease-out;
}

.lbl-toggle:hover {
  color: #7C5A0B;
}

.lbl-toggle::before {
  content: ' ';
  display: inline-block;
  border-top: 5px solid transparent;
  border-bottom: 5px solid transparent;
  border-left: 5px solid currentColor;
  vertical-align: left;
  margin-right: .7rem;
  transform: translateY(-2px);

  transition: transform .2s ease-out;
}

.toggle:checked + .lbl-toggle::before {
  transform: rotate(90deg) translateX(-3px);
}

.collapsible-content {
  max-height: 0px;
  overflow: hidden;
  transition: max-height .25s ease-in-out;
}

.toggle:checked + .lbl-toggle + .collapsible-content {
  max-height: 350px;
}

.toggle:checked + .lbl-toggle {
  border-bottom-right-radius: 0;
  border-bottom-left-radius: 0;
}

.collapsible-content .content-inner {
  background:#fcf9f6;
  border-bottom: 1px solid rgba(250, 224, 66, .45);
  border-bottom-left-radius: 7px;
  border-bottom-right-radius: 7px;
  padding: .5rem 1rem;
  text-align: left;
}

/*FOOTER*/
#footer{
	padding-top:-20vh;
	clear:both;
	height:20vh;
	background-color:#caa57b;
	filter:Alpha(opacity=40);
	zoom:1;
	position: absolute;
	bottom: 0;
	width:63%;
	margin-left:20%;/*一個區域的外邊界距離*/
	margin-right:10%;
	padding-right:3%;
}
.ttf{
	width:15%;
	padding-top:7%;
	float:left;
	text-align: center;	       
}
.university{
	width:13vw;
	padding-top:6vh;
    padding-right:2%;
	float:left;
	text-align: center;     
}
.imgfo{
	width:9vw;
	padding-top:4vh;
	float:left;
}
.contactus{
	width:4vw;
	padding-top:7vh;
	float:left;
}
</style>
</head>

<body>
<div id="wrapper">
<div  id="mySidenav" class="sidenav">
  <a href="#Inspiration" id="abc0">Inspiration</a>
  <a href="#TheASFV" id="abc">The ASFV</a>
  <a href="#TheSpreadingofASFV" id="abc1">The spread of ASFV</a>
  <a href="#Detection of ASFV" id="abc2">Detection of ASFV</a>
  <a href="#CRISPR-Cas12a" id="abc3">CRISPR-Cas12a</a>
  <a href="#ASFAST" id="abc4">ASFAST</a>
</div>
<div id="contentbig"> 
<div id="header"><img src="https://2019.igem.org/wiki/images/a/a0/T--CCU_Taiwan--desbann.png"class="img01"></div>
<br>
<br>
<br>
 <video class="vedio1" controls> <source src="https://2019.igem.org/wiki/images/9/92/T--CCU_Taiwan--film1.mp4" type="video/mp4">
</video>	
<!----------------section------------->  
<section id="Inspiration">
<br>
<br>
<br><br>
	  <div id="title2"><b>Inspiration</b></div>
<br>
	  <div class="content01">
Outbreak of an epidemic disease may ruin a country, both economically and psychologically, even if the disease affects animals but not people. For example, Foot-and-Mouth Disease (FMD, Aphthous fever) was detected in Taiwan on 19 March 1997, resulting in culling of 3,850,536 pigs by July of the same year. This incident not only broke the hearts of pig farmers and agricultural workers but also become a nightmare for other Taiwanese, who witnessed on news reports the burial and incineration of thousands of pig carcasses. 
<br><br>
During the 20<sup>th</sup> century, many diseases have been spreading widely, causing devastation around the globe. During our brainstorming session in Dec 2018, numerous pig carcasses floated onto the coastline of Kinmen, Taiwan, and tested positive for African Swine Fever Virus (ASFV). This event serves as a reminder of the severity of the ASFV plague in the Asia continent. Since then, the plague has spread across East and Southeast Asia. 
<br><br>
In Taiwan, pork is an important part of the daily diet. Currently there are around 5.5 million pigs in Taiwan. If the plague were to spread to Taiwan, the effects on Taiwanese society and the domestic economy will be unmeasurable, considering the massive dependency of the population on pork products. Not only animal husbandry would be affected, but this would cause a chain reaction in animal fodder, transportation, food processing and even the meat export industries of the country. 
<br><br>
To prevent this tragedy, we decided to develop a device to prevent a widespread epidemic by early detection of ASFV. Thus, we have designed an automated, portable, user-friendly robotic testing instrument called ASFAST. ASFAST is capable of detecting ASFV on the spot and uploading the results immediately to an online database, to allow rapid containment of any outbreak. The machine provides a minilab employing the specialized functions of the CRISPR-Cas system and PicoGreen. The CRISPR-Cas system will allow viral DNA detection, while PicoGreen is an intercalating fluorochrome to amplify signal expression. 
<br><br>
Moreover, we hope to raise world awareness of the problem through this initiative. By showing bravery on the journey of overcoming obstacles while conducting the project, even though we are nobody, we hope to inspire others to do even more.</div>
</section>
<!----------------section------------->  
<section id="TheASFV">
<br>
<br>
<br><br>
	  <div id="title2"><b>African Swine Fever Virus</b></div><br>
<div class="content01">
In 1907, a fatal infectious disease struck swine in Kenya, Africa. The virus which causes this fatal disease was identified in 1921 and given the name African Swine Fever Virus (ASFV), based on the location of discovery and the host.  When ASFV infects swine, the virus will incubate inside the body of swine for 4-19 days. After incubation, the virus starts to attack leukocytes and paralyses the immune system, resulting in acute hemorrhagic disease. The mortality rate of the infected hosts is a staggering 100%. Unfortunately, authorities are able to take action only after they are notified by the pig farmers of a mass death of pigs. Due to the late response to the incident, the virus might have spread widely, leading to inefficient control of the epidemic.
</div>
</section>
<!----------------section------------->  
 <section id="TheSpreadingofASFV"> 
<br><br><br><br>
<div id="title2"><b>The spread of ASFV</b></div>
<br>
  <div class="content01">
In addition to the delayed response of swine to ASFV infection, the ASFV itself is highly infectious, partially based on the fact that ASFV is extremely stable and infects a new host through multiple ways. ASFV is highly resistant to low temperature, but may be inactivated by 56°C/70 minutes or 60°C/20 minutes. The virus can survive from pH 4 to pH 13. The paths of ASFV infection include all forms of discharge by the host, equipment and other objects including food that have come into contact with an infected host. Since 2005, a total of 50 countries have reported encountering ASFV, ranging from countries neighboring Kenya to some as far away as China. The spread of ASFV is mainly caused by the transportation of infected swine and its secretions, and also pork products.
  </div>
</section><section id="Detection of ASFV">
<!----------------section------------->  
<br><br><br><br>
<div id="title2"><b>Detection of ASFV</b></div>
<br>
  <div class="content01">
Currently, the common method for ASFV detection requires that a blood sample be sent to a lab to undergo an ELISA test or PCR. An ELISA test detects whether the blood contains antibodies to the ASF Virus, which means that infection can only be detected by this test after the incubation period. On the other hand, PCR is a time-consuming process which requires DNA of ASFV to be copied until there is enough of it for analysis and detection, usually by running on an agarose gel and comparison with a positive control. Importantly, the transport of blood samples may cause unnecessary risk of virus spread. Thus, we came up with a new idea of developing a rapid screening device, to allow epidemic prevention authorities to do rapid medical tests before the pigs show symptoms.
 </div>
</section>
<!----------------section------------->
<section id="CRISPR-Cas12a">
<br><br><br><br>
<div id="title2"><b>CRISPR-Cas12a</b></div>
<br>
  <div class="content01">
CRISPR technology has provided a quantum-leap in this new era of molecular biology as it is capable of removing, adding or altering genes within organisms. CRISPR-Cas system is a prokaryotic defense mechanism against foreign genetic elements, including double strand (dsDNA), single-stranded DNA (ssDNA), single-stranded RNA (ssRNA), and double-stranded RNA (dsRNA). Before target recognition, the Cas protein will bind with crRNA (CRISPR RNA), which contains the T-rich protospacer adjacent motif (PAM) sequence, to form a Cas-crRNA complex. Once the target recognition is completed under the guidance of the PAM sequence by Cas-crRNA complex, target editing or cleavage may occur. In our project design, we use CRISPR-Cas12a in our screening device to detect an ASFV sequence. CRISPR-Cas12a is a type V CRISPR protein that cleaves target DNA. The most significant aspect is that it also possesses discriminate single-stranded DNA threading activity. This specificity accesses our signal expression and amplifying protocol after detection of its target genome by using PicoGreen.
  </div>
</section>

<section id="ASFAST">
<br><br><br><br>
<div id="title2"><b>African Swine Fever Autonomous Screening Technology (ASFAST)</b></div> <br>
<br>
  <div class="content01">
To detect ASFV in an early phase of infection with high correctness and low risk, we decided to develop ASFAST (African Swine Fever Autonomous Screening Technology). ASFAST is based on CRISPR (Clustered Regularly Interspaced Short Palindromic Repeats) technology and PicoGreen fluorescent dyes. We plan to use a specialized member of CRISPR family, Cas12a, as the key component to detect the dsDNA sequences of ASFV genome.<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ASFAST will detect ASFV through a four steps process:
<ol>
 <li>In the first step, Cas12a protein will assemble with ASFV-specific crRNA to serve as an ASFV-specific detector. Once the Cas12a-crRNA complex recognizes the ASFV dsDNA sequences in samples, the trans-activity of Cas12a of ssDNA digestion will be activated. </li>
 <li>In the second step, the trans-activated Cas12a-crRNA complex will digest the ssDNA pre-conjugated on magnetic beads in the same solution. </li>
 <li>In the third step, the naked magnetic beads will be transfected to a new tube by an electromagnet. The PicoGreen fluorochrome and ssDNA complementary to the ssDNA pre-conjugated on magnetic beads will be added to solution.</li>
 <li>In the last step, the PicoGreen fluorescence signal will be measured by fluorometer, and the collected data will be analyzed and transferred to a server via wireless network. </li>
  </div>
<br>
</section>
<!-----------------------collabsible------------------>
<div class="wrap-collabsible">
  <input id="collapsible" class="toggle" type="checkbox">
  <label for="collapsible" class="lbl-toggle">References</label>
  <div class="collapsible-content">
    <div class="content-inner">
      <section id="re1"> 
      <ol>
       <li>Chen, J. S., Ma, E., Harrington, L. B., Da Costa, M., Tian, X., Palefsky, J. M., & Doudna, J. A. (2018). CRISPR-Cas12a target binding unleashes indiscriminate single-stranded DNase activity.<I> Science 360</I>, 436–439 (2018).</li>
      </ol>
      </section>
    </div>
  </div>
</div>
<br><br>
</div>
</div>
<!---------------------------footer----------------------->
<footer id="footer">
<div class="ttf"></div>
<div class="imgfo"><img src="https://2019.igem.org/wiki/images/8/8d/T--CCU_Taiwan--logo1.png"  style="height:70%;width:70%;"></div>
<div class="imgfo"><img src="https://2019.igem.org/wiki/images/2/2d/T--CCU_Taiwan--logofinal.png"  style="height:70%;width:70%;"></div>
<div class="university"><img src="https://2019.igem.org/wiki/images/c/ce/T--CCU_Taiwan--ccu.jpeg"  style="height:50%;width:80%;"></div>
<div class="contactus"><a href="https://www.facebook.com/ccuigemteam/" ><img src="https://2019.igem.org/wiki/images/7/76/T--CCU_Taiwan--face.png"  height=40 width=40></a></div>
<div class="contactus"><a href="https://www.instagram.com/ccuigem/" ><img src="https://2019.igem.org/wiki/images/3/3a/T--CCU_Taiwan--ins.png" height=40 width=40></a></div>
<div class="contactus"><a href="mailto:ccuigemteam@gmail.com" ><img src="https://2019.igem.org/wiki/images/5/5c/T--CCU_Taiwan--email.png" height=40  width=40></a></div>
</footer>
</div>
</body>
</html>
