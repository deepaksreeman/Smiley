# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 9-12-2026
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
smile.html
```
<html>
    <head>
        <title>SMILEY</title>
    </head>
    <body>
        <h1>DEEPAK SREEMAN S - 26003612</h1>
        <canvas id="smiley" width="800" height="600" style="border: 5px solid blue;"></canvas>

        <script>
            var c=document.getElementById("smiley");
            var ctx=c.getContext("2d");

            ctx.beginPath();
            ctx.arc(400, 300, 250, 0, 2*Math.PI);
            ctx.fillStyle="red";
            ctx.fill();
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(300, 270, 40, 0, 2*Math.PI);
            ctx.fillStyle="black";
            ctx.fill();

            ctx.beginPath();
            ctx.arc(500, 270, 40, 0, 2*Math.PI);
            ctx.fill();

            ctx.beginPath();
            ctx.arc(400, 350, 100, 0, Math.PI);
            ctx.lineWidth=15;
            ctx.stroke();
        </script>
    </body>
</html>
```

## OUTPUT
![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
