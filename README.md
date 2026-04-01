# ingresso-gratis
ingresso-gratis
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Sympla - Carregando ingresso</title>
  <style>
    body {
      text-align: center;
      font-family: Arial;
      background-color: #f4f4f4;
    }
    .box {
      margin-top: 100px;
    }
  </style>
</head>
<body>
  <div class="box">
    <h2>🎟️ Carregando seu ingresso gratuito...</h2>
    <p>Aguarde alguns segundos</p>
  </div>

  <script>
    setTimeout(() => {
      document.body.innerHTML = `
        <h1>😂 CAIU NA PEGADINHA!</h1>
        <img src="https://i.imgur.com/3ZQ3Z4L.jpeg" width="300">
        <p>Feliz 1º de Abril 😎</p>
      `;
    }, 3000);
  </script>
</body>
</html>
