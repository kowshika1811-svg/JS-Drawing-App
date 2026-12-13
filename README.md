# Ex07 Smiley Drawing using HTML5 Canvas
## Date:13-12-2026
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
<html>
    <head>
        <title>My Smiley</title>
        <style>
            canvas
            {
                border:2px solid black;
                position: fixed;
                justify-content: center;
                top: 50%;
                left: 50%;
                transform: translate(-50%, -50%);
            }
        </style>
    </head>
    <body>
       
        <canvas id="graph" width="700" height="700"></canvas>

        <script>
            var c=document.getElementById("graph");
            var ctx=c.getContext("2d");

            
            ctx.beginPath();
            ctx.arc(350,300,200,0,2*Math.PI);
            ctx.fillStyle='yellow';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(435,280,20,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(285,280,20,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(435,273,10,0,2*Math.PI);
            ctx.fillStyle='white';
            ctx.fill();

            ctx.beginPath();
            ctx.arc(285,273,10,0,2*Math.PI);
            ctx.fillStyle='white';
            ctx.fill();


            ctx.beginPath();
            ctx.arc(358,355,60,0,Math.PI);
            ctx.fillStyle='Pink';
            ctx.fill();
            

            ctx.font='bold 70px Arial';
            ctx.strokeStyle='navyblue;
        </script>
    </body>
</html>
~~~



## OUTPUT
<img width="1447" height="822" alt="WhatsApp Image 2026-12-13 at 11 42 29 PM" src="https://github.com/user-attachments/assets/e5e696c4-5d66-4d4b-b098-eaa69a292d5b" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
