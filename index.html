<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Suivi WCLS</title>
  <style>
    body { font-family: Arial, sans-serif; background-color: #f4f6f9; margin:0; padding:0; display:flex; align-items:center; justify-content:center; min-height:100vh; }
    .card { background:#fff; border-radius:15px; box-shadow:0 2px 10px rgba(0,0,0,0.08); padding:24px; width:640px; max-width:95%; }
    h1 { margin:0 0 8px 0; color:#111; }
    .muted { color:gray; font-size:13px; margin-bottom:12px; }
    label { display:block; text-align:left; margin:8px 0 4px; font-weight:600; }
    input[type="text"], input[type="number"] { width:100%; padding:10px; border-radius:8px; border:1px solid #ccc; font-size:15px; box-sizing:border-box; }
    .row { display:flex; gap:8px; margin-top:8px; flex-wrap:wrap; }
    .btn { padding:10px 14px; border-radius:8px; border:none; color:#fff; font-weight:600; cursor:pointer; font-size:14px; }
    .btn-green { background:#00a896; }
    .btn-red { background:#e63946; }
    .btn-gray { background:#6c757d; }
    .btn-blue { background:#0077b6; }
    table { width:100%; border-collapse:collapse; margin-top:14px; }
    th, td { padding:10px; border:1px solid #e6e6e6; text-align:center; font-size:14px; }
    th { background:#e8f0f2; font-weight:700; }
    .login-view { display:none; }
    .app-view { display:none; }
  </style>
</head>
<body>
  <div class="card">

    <!-- LOGIN VIEW -->
    <div id="loginView" class="login-view">
      <h1>Connexion WCLS</h1>
      <p class="muted">Veuillez entrer votre nom d'utilisateur pour commencer.</p>
      <label>Nom d'utilisateur</label>
      <input id="loginUsername" type="text" placeholder="Ex: llebkiri" />
      <div class="row" style="justify-content:flex-end;">
        <button class="btn btn-green" onclick="login()">Se connecter</button>
      </div>
    </div>

    <!-- APP VIEW -->
    <div id="appView" class="app-view">
      <h1>Distribution WCLS</h1>
      <p class="muted">Agent connecté : <strong id="agentName"></strong></p>

      <label>Numéro de vol (facultatif)</label>
      <input id="vol" type="text" placeholder="Ex: AT123 (optionnel)" />

      <label>Numéro de porte</label>
      <input id="porte" type="text" placeholder="Ex: B25" />

      <label>Total WCLS</label>
      <input id="total" type="number" value="15" min="0" />

      <p class="muted">Chaises disponibles: <span id="chaises">15</span></p>

      <div class="row">
        <button class="btn btn-green" onclick="distribuer()">Distribuer</button>
        <button class="btn btn-blue" onclick="genererMessage()">Générer message</button>
        <button class="btn btn-gray" onclick="exportPDF()">Exporter PDF</button>
        <button class="btn btn-red" onclick="reinitialiser()">Réinitialiser</button>
        <button class="btn btn-gray" onclick="deconnexion()">Déconnexion</button>
      </div>

      <h2 style="margin-top:16px;">Historique des distributions</h2>
      <table id="historique">
        <thead>
          <tr>
            <th>Vol</th>
            <th>Porte</th>
            <th>Heure</th>
            <th>Agent</th>
          </tr>
        </thead>
        <tbody id="tableBody">
          <tr><td colspan="4" class="center">Aucune distribution</td></tr>
        </tbody>
      </table>
    </div>

  </div>

  <script>
    const loginView = document.getElementById('loginView');
    const appView = document.getElementById('appView');
    const agentNameEl = document.getElementById('agentName');
    const tableBody = document.getElementById('tableBody');

    let historique = JSON.parse(localStorage.getItem('historiqueWCLS')) || [];
    let agent = localStorage.getItem('agentConnecte') || null;

    function showViews() {
      if (agent) {
        loginView.style.display = 'none';
        appView.style.display = 'block';
        agentNameEl.textContent = agent;
        rafraichirTable();
      } else {
        loginView.style.display = 'block';
        appView.style.display = 'none';
      }
    }
    showViews();

    function login() {
      const username = document.getElementById('loginUsername').value.trim();
      if (!username) return alert("Veuillez entrer votre nom d'utilisateur !");
      agent = username;
      localStorage.setItem('agentConnecte', agent);
      showViews();
    }

    function distribuer() {
      const vol = document.getElementById('vol').value.trim(); // facultatif
      const porte = document.getElementById('porte').value.trim();
      const total = parseInt(document.getElementById('total').value) || 0;

      if (!porte) return alert('Veuillez entrer un numéro de porte !');

      const heure = new Date().toLocaleTimeString();
      historique.push({ vol, porte, heure, agent });
      sauvegarder();
      rafraichirTable();
    }

    function rafraichirTable() {
      tableBody.innerHTML = '';
      if (!historique.length) {
        tableBody.innerHTML = '<tr><td colspan="4">Aucune distribution</td></tr>';
        return;
      }
      historique.forEach(item => {
        const tr = document.createElement('tr');
        tr.innerHTML = `<td>${item.vol || '-'}</td><td>${item.porte}</td><td>${item.heure}</td><td>${item.agent}</td>`;
        tableBody.appendChild(tr);
      });
    }

    function sauvegarder() {
      localStorage.setItem('historiqueWCLS', JSON.stringify(historique));
    }

    function exportPDF() {
      const w = window.open('', '_blank');
      let html = '<h2>Historique WCLS</h2>';
      html += document.getElementById('historique').outerHTML;
      w.document.write(html);
      w.print();
      w.close();
    }

    function genererMessage() {
      alert('Fonction message prête.');
    }

    function reinitialiser() {
      historique = [];
      sauvegarder();
      rafraichirTable();
    }

    function deconnexion() {
      agent = null;
      localStorage.removeItem('agentConnecte');
      showViews();
    }
  </script>
</body>
</html>
