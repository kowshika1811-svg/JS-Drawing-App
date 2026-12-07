# Ex07 Smiley Drawing using HTML5 Canvas
## Date:07-12-2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
~~~
<!DOCTYPE html>
<html>
<head>
<style>
body{
  margin:0;
  background:#fff9c4;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}
.face{
  width:250px;
  height:250px;
  background:#FFEB3B;
  border-radius:50%;
  border:5px solid black;
  position:relative;
}
.eye{
  width:28px;
  height:35px;
  background:black;
  border-radius:50%;
  position:absolute;
  top:75px;
}
.eye.left{ left:60px; }
.eye.right{ right:60px; }
.eye::after{
  content:'';
  width:10px;
  height:10px;
  background:white;
  border-radius:50%;
  position:absolute;
  top:5px;
  left:5px;
}
.cheek{
  width:35px;
  height:20px;
  background:#ff9a9a;
  border-radius:50%;
  position:absolute;
  top:140px;
  opacity:0.7;
}
.cheek.left{ left:30px; }
.cheek.right{ right:30px; }
.smile{
  width:130px;
  height:65px;
  border:5px solid black;
  border-top:none;
  border-left:none;
  border-right:none;
  border-radius:0 0 100px 100px;
  position:absolute;
  bottom:45px;
  left:50%;
  transform:translateX(-50%);
}
</style>
</head>
<body>
<div class="face">
  <div class="eye left"></div>
  <div class="eye right"></div>
  <div class="cheek left"></div>
  <div class="cheek right"></div>
  <div class="smile"></div>
</div>
</body>
</html>
~~~



## OUTPUT
<img width="1841" height="1027" alt="Screenshot 2026-12-07 180906" src="https://github.com/user-attachments/assets/146cde32-1224-436f-a769-e662b4578e36" />




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
