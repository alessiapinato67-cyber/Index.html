# Index.html
<!DOCTYPE html><html lang="it">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Contatti Edilizia - Banca</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      margin: 0;
      padding: 20px;
      color: #333;
    }
    h1 {
      text-align: center;
      margin-bottom: 30px;
    }
    .container {
      max-width: 500px;
      margin: 0 auto;
    }
    .name-item {
      background: #fff;
      padding: 15px 20px;
      margin-bottom: 10px;
      border-radius: 10px;
      cursor: pointer;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      transition: 0.2s;
    }
    .name-item:hover {
      transform: scale(1.02);
      background: #eef6ff;
    }.contact-card {
  display: none;
  background: #ffffff;
  padding: 20px;
  margin-top: 10px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {opacity: 0;}
  to {opacity: 1;}
}

.contact-btn {
  display: inline-block;
  margin-top: 10px;
  padding: 10px 15px;
  border-radius: 8px;
  background: #0077ff;
  color: #fff;
  text-decoration: none;
  font-weight: bold;
}

  </style>
</head>
<body>
  <h1>Contatti Area Edilizia</h1>
  <div class="container"><!-- NOME 1 -->
<div class="name-item" onclick="toggleCard('c1')">Mario Rossi</div>
<div id="c1" class="contact-card">
  <b>Adulto di Filiale:</b><br>
  Anna Bianchi<br>
  <a class="contact-btn" href="tel:+391234567890">Chiama</a>
  <a class="contact-btn" href="mailto:anna.bianchi@example.com">Email</a>
</div>

<!-- NOME 2 -->
<div class="name-item" onclick="toggleCard('c2')">Lucia Verdi</div>
<div id="c2" class="contact-card">
  <b>Adulto di Filiale:</b><br>
  Paolo Neri<br>
  <a class="contact-btn" href="tel:+3987654321">Chiama</a>
  <a class="contact-btn" href="mailto:paolo.neri@example.com">Email</a>
</div>

<!-- NOME 3 -->
<div class="name-item" onclick="toggleCard('c3')">Giuseppe Fontana</div>
<div id="c3" class="contact-card">
  <b>Adulto di Filiale:</b><br>
  Elisa Marchetti<br>
  <a class="contact-btn" href="tel:+39555111222">Chiama</a>
  <a class="contact-btn" href="mailto:elisa.marchetti@example.com">Email</a>
</div>

  </div>  <script>
    function toggleCard(id) {
      const card = document.getElementById(id);
      const visible = card.style.display === 'block';
      document.querySelectorAll('.contact-card').forEach(c => c.style.display = 'none');
      card.style.display = visible ? 'none' : 'block';
    }
  </script></body>
</html>
