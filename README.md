<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kolhapur Tourism - Official Guide</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
    body { background: #f4f6f9; color: #333; line-height: 1.6; }
    header { background: linear-gradient(135deg, #d9534f, #b52b27); color: #fff; text-align: center; padding: 2rem 1rem; }
    main { max-width: 960px; margin: 1.5rem auto; padding: 0 1rem; }
    h2 { text-align: center; color: #b52b27; margin-bottom: 1rem; }
    .cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1rem; }
    .card { background: #fff; border-radius: 8px; padding: 1.25rem; box-shadow: 0 3px 8px rgba(0,0,0,0.08); }
    .card h3 { color: #d9534f; margin-bottom: 0.4rem; }
    .cta { text-align: center; margin-top: 2rem; }
    button { background: #d9534f; color: #fff; border: none; padding: 0.75rem 1.4rem; border-radius: 5px; font-size: 1rem; }
    #msg { margin-top: 0.75rem; font-weight: bold; color: #2c7a7b; }
    footer { background: #222; color: #ccc; text-align: center; padding: 1.25rem; margin-top: 2.5rem; }
  </style>
</head>
<body>
  <header>
    <h1>Welcome to Kolhapur Tourism</h1>
    <p>Explore the Historical &amp; Cultural Capital of Maharashtra</p>
  </header>
  <main>
    <h2>Must-Visit Destinations</h2>
    <div class="cards">
      <div class="card">
        <h3>Mahalaxmi Temple</h3>
        <p>Historic Shakti Peetha known for Hemadpanthi architecture.</p>
      </div>
      <div class="card">
        <h3>Rankala Lake</h3>
        <p>Scenic lake ideal for evening walks and local snacks.</p>
      </div>
      <div class="card">
        <h3>Panhala Fort</h3>
        <p>Hill fort with Sahyadri views and Maratha history.</p>
      </div>
    </div>
    <div class="cta">
      <button type="button" onclick="showGreeting()">Plan Your Visit</button>
      <p id="msg"></p>
    </div>
  </main>
  <footer>
    <p>&copy; 2026 Kolhapur Tourism | Maintainer: @sonadlokare-del</p>
  </footer>
  <script>
    function showGreeting() {
      document.getElementById("msg").textContent =
        "Welcome! Best time to visit Kolhapur is between October and March.";
    }
  </script>
</body>
</html>
