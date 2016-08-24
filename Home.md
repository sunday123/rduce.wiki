<html lang='en'>
	<head>
		<meta charset='utf-8'/>
		<title>demo</title>
		<style type="text/css">
		.sr { width: 400px; height: 200px; padding: 5px; outline: none; border: 1px solid #D4D4D4; 

background-color: #E4DEE1; }
        </style>
		<script>
		  function textLimitCheck(thisArea, maxLength){
			if (thisArea.value.length > maxLength){ 
			 alert('超过了'+maxLength + ' 个字限制.');   
		   thisArea.value = thisArea.value.substring(0, 10); 
			 thisArea.focus();    }   
		  messageCount.innerText = thisArea.value.length; 
		 }
		</script>
	</head>
	<body>
    <textarea name="sca" class="sr" cols=45 rows=10 onkeyUp="textLimitCheck(this, 10);"></textarea>
        <br>
		 <font color=#666666>限 10 个字符  已输入 <font color="#C305A1"><span 

id="messageCount">0</span></font> 个字</font>
	</body>
</html>