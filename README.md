EX-07 JavaScript Drawing Application

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM
smiley.html
```
<html>
<head>
    <title>Smiley</title>
    <style>
        canvas{
            border: 8px solid skyblue;
            border-radius: 15px;
        }
    </style>
</head>
<body>
    <canvas id="smily" height="600" width="600"></canvas>
    <script>
        var v= document.getElementById('smily');
        var ctr=v.getContext('2d');
        ctr.beginPath();
        ctr.arc(300,300,130,0,2*Math.PI);
        ctr.fillStyle="red";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(245,270,30,0,2*Math.PI);
        ctr.fillStyle="lightblue";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(355,270,30,0,2*Math.PI);
        ctr.fillStyle="lightblue";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(300,320,65,0,Math.PI);
        ctr.fillStyle="lightpink";
        ctr.fill();
        ctr.font = "bold 25px Arial";
        ctr.fillStyle = "pink";
        ctr.fillText("ANUKSHA S  - 26016254", 140, 520);
    </script>
</body>
</html>
```

OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ee95fc41-0283-43a5-a121-a84a0ea8b455" />


RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
