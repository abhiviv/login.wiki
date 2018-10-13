<html>
<head>
	<title>  Mk techinical</title>
	<link href="https://fonts.googleapis.com/css?family=Flamenco" rel="stylesheet">
	
<style>

*{


margin:0px;
padding:0px;
box-sizing:border-box;

}
header{
			background-image:linear-gradient(rgba(0,0,0,0.3),rgba(0,0,0,0.5)),url('C:/Users/HP/Desktop/Manjit/kk.jpg');
			height:100vh;
			background-repeat:no-repeat;
			background-size:cover;
			
}
.raw{
		max-width:1180px;
		margin: 0 auto;
}
.logo{

		height:180px;
		width:auto;
		float:left;
		margin-top:80px;
		}
		
	h1{
	
	color:#ff;
	font-size:240%;
	word-spacing:5px;
	letter-spacing:3px;
	margin-bottom:20px;	
   text-transform:uppercase;
	
	}

.main-nav{

			float:right;
			margin-top:60px;
		}
.main-nav li{
				display:inline-block;
				list-style:	none;
				margin-left:40px;
				border-radius:2px;
			}
			
.main-nav li a{
				color:#fff;
				text-decoration:none;
				text-transform:uppercase;
				font-size:90%;
				font-weight:100;
				
				
}
.main-nav li:hover{
					
				border:2px solid red;
}
body{
		font-size:20px;
		overflow-x:hidden;
		font-family: 'Flamenco', cursive;
		

}
.clearfix:after{
			content:".";
			visibility:hidden;
			display:block;
			height:0px;
			clear:both;
}
.main-content-header{
					
					position:absolute;
					top:50%;
					left:50%;
					transform:translate(-50%,-50%);
					color:white;
					}
	.btn{
			display:inline-block;
			padding:10px 30px;
			font-weight:lighter;
			text-decoration:none;
			text-transform:uppercase;
			border-radius:200px;
			transition:background-color 0.2s,border 0.2s,color0.2s;
			
								
					}				
.btn-full{
			background-color:transparnent;
			color:#bf55ec;
			margin-right:15px;
			border:1px solid black;
			
					
					
					}
	.btn-nav{
			background-color:transparnent;
			color:#fff;
			margin-right:15px;
			border:1px solid white;
			
	}
.btn-full:hover{
     background-color:white;
}
.btn-nav:hover{
     background-color:purple;
}
.colorchange{
   animation: colorchangemy 1s infinite;
}
@keyframes colorchangemy{
   0%{color:red;}
   25%{color: #bf55es;}
   50%{color:white;}
   100%{color: #bf55es;}
}
@media screen nad (max-width:998px){
.main-content-header{
	width:100%;
	padding:0 2%;
}
}
</style>
</head>
<body>
	  <header>
		<nav>
			<div class="raw clearfix">
					<img src="C:/Users/HP/Desktop/Manjit/lg.png" class="logo">
			
			
				<ul class="main-nav">
					<li> <a href="#" > Home</a></li>
					<li> <a href="#" > Videos</a></li>
					<li> <a href="#" > Contact Us</a></li>
					<li> <a href="#" > About Us</a></li>
				</ul>
				</div>
		
		
		</nav>
		<div class="main-content-header">
	  
	  <h1> Welcome To  this is site for <span class="colorchange"> Mk Techinical </span><br>videos for mobiles</h1>
	  <a href="#" class="btn btn-full" > Click To See </a> 
	  <a href="#" class="btn btn-nav" >  Show me more</a>
	  <div>
	  </header>




</body>
</html>
