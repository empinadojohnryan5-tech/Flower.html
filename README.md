<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Valentine Sunflower</title>
<style>
body {
  margin: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(#ff9aa2, #ffdde1);
  overflow: hidden;
  font-family: Arial, sans-serif;
}

/* Floating hearts animation */
@keyframes floatHearts {
  0% { transform: translateY(0) scale(1); opacity: 1; }
  100% { transform: translateY(-600px) scale(1.5); opacity: 0; }
}

.heart {
  position: absolute;
  bottom: -20px;
  width: 20px;
  height: 20px;
  background: red;
  transform: rotate(45deg);
  animation: floatHearts 6s linear infinite;
}

.heart::before,
.heart::after {
  content: "";
  position: absolute;
  width: 20px;
  height: 20px;
  background: red;
  border-radius: 50%;
}

.heart::before { top: -10px; left: 0; }
.heart::after { left: -10px; top: 0; }

.heart:nth-child(1) { left: 20%; animation-delay: 0s; }
.heart:nth-child(2) { left: 40%; animation-delay: 2s; }
.heart:nth-child(3) { left: 60%; animation-delay: 4s; }
.heart:nth-child(4) { left: 80%; animation-delay: 1s; }

/* Sway animation */
@keyframes sway {
  0% { transform: rotate(-4deg); }
  50% { transform: rotate(4deg); }
  100% { transform: rotate(-4deg); }
}

.container {
  position: relative;
  text-align: center;
  animation: sway 3s ease-in-out infinite;
}

/* Text */
h1 {
  color: white;
  margin-bottom: 20px;
  text-shadow: 0 0 10px rgba(255,255,255,0.8);
}

/* Sunflower */
.flower {
  position: relative;
  width: 120px;
  height: 120px;
  margin: auto;
}

.petal {
  position: absolute;
  width: 40px;
  height: 80px;
  background: #fdd835;
  border-radius: 50%;
  top: 20px;
  left: 40px;
  transform-origin: 20px 60px;
}

.petal:nth-child(1)  { transform: rotate(0deg); }
.petal:nth-child(2)  { transform: rotate(30deg); }
.petal:nth-child(3)  { transform: rotate(60deg); }
.petal:nth-child(4)  { transform: rotate(90deg); }
.petal:nth-child(5)  { transform: rotate(120deg); }
.petal:nth-child(6)  { transform: rotate(150deg); }
.petal:nth-child(7)  { transform: rotate(180deg); }
.petal:nth-child(8)  { transform: rotate(210deg); }
.petal:nth-child(9)  { transform: rotate(240deg); }
.petal:nth-child(10) { transform: rotate(270deg); }
.petal:nth-child(11) { transform: rotate(300deg); }
.petal:nth-child(12) { transform: rotate(330deg); }

.center {
  position: absolute;
  top: 35px;
  left: 35px;
  width: 50px;
  height: 50px;
  background: radial-gradient(circle, #5d4037, #3e2723);
  border-radius: 50%;
  z-index: 2;
}

.stem {
  width: 6px;
  height: 200px;
  background: #2e7d32;
  margin: auto;
  border-radius: 3px;
}

</style>
</head>
<body>

<!-- Floating Hearts -->
<div class="heart"></div>
<div class="heart"></div>
<div class="heart"></div>
<div class="heart"></div>

<div class="container">
  <h1>❤️ Happy Valentine’s Day, langga mwaa i love you so muchh langga❤️</h1>

  <div class="flower">
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="petal"></div>
    <div class="center"></div>
  </div>

  <div class="stem"></div>
</div>

</body>
</html>
