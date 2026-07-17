<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bouncing Ball</title>

<style>
    *{
        margin:0;
        padding:0;
        box-sizing:border-box;
    }

    body{
        background:#111;
        overflow:hidden;
    }

    canvas{
        display:block;
    }

    .title{
        position:absolute;
        top:20px;
        width:100%;
        text-align:center;
        color:white;
        font-family:Arial, sans-serif;
        font-size:28px;
        font-weight:bold;
    }
</style>

</head>
<body>

<div class="title">🏀 Bouncing Ball</div>

<canvas id="canvas"></canvas>

<script>

const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let gravity = 0.5;
let friction = 0.8;

const ball = {
    x: canvas.width/2,
    y:100,
    radius:40,
    dx:5,
    dy:2,
    color:"#ff5722"
};

function drawBall(){

    let gradient = ctx.createRadialGradient(
        ball.x-10,
        ball.y-10,
        5,
        ball.x,
        ball.y,
        ball.radius
    );

    gradient.addColorStop(0,"#fff");
    gradient.addColorStop(1,ball.color);

    ctx.beginPath();
    ctx.arc(ball.x,ball.y,ball.radius,0,Math.PI*2);
    ctx.fillStyle=gradient;
    ctx.fill();
}

function animate(){

    requestAnimationFrame(animate);

    ctx.clearRect(0,0,canvas.width,canvas.height);

    // Gravity
    ball.dy += gravity;

    ball.x += ball.dx;
    ball.y += ball.dy;

    // Floor Bounce
    if(ball.y + ball.radius >= canvas.height){

        ball.y = canvas.height-ball.radius;
        ball.dy *= -friction;

    }

    // Left Wall
    if(ball.x-ball.radius<=0){

        ball.x=ball.radius;
        ball.dx*=-1;

    }

    // Right Wall
    if(ball.x+ball.radius>=canvas.width){

        ball.x=canvas.width-ball.radius;
        ball.dx*=-1;

    }

    drawBall();

}

animate();

window.addEventListener("resize",()=>{

canvas.width=window.innerWidth;
canvas.height=window.innerHeight;

});

</script>

</body>
</html>
