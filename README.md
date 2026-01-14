# CSS-Day-11
<!DOCTYPE html>
<html>
<head>
  <title>CSS Grid Layout</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      padding: 40px;
      display: flex;
      justify-content: center;
    }

    .grid-container {
      display: grid;
      grid-template-columns: repeat(2, 200px);
      grid-template-rows: repeat(2, 150px);
      gap: 20px; /* space between boxes */
    }

    .box {
      display: grid;
      place-items: center; /* center text horizontally & vertically */
      font-size: 24px;
      color: white;
      font-weight: bold;
    }

    .box1 {
      background: #e91e63;
      grid-column: 1 / 3; /* BONUS: span two columns */
    }

    .box2 { background: #3f51b5; }
    .box3 { background: #4caf50; }
    .box4 { background: #ff9800; }

  </style>
</head>

<body>

  <div class="grid-container">
    <div class="box box1">1</div>
    <div class="box box2">2</div>
    <div class="box box3">3</div>
    <div class="box box4">4</div>
  </div>

</body>
</html>
