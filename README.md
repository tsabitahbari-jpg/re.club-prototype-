<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Reclub Mobile Prototype</title>
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background: #e9f2ec;
      margin: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
    }
    .phone {
      width: 375px;
      height: 720px;
      background: white;
      border-radius: 36px;
      box-shadow: 0 0 20px rgba(0,0,0,0.15);
      overflow: hidden;
      border: 8px solid #111;
      display: flex;
      flex-direction: column;
    }
    .screen {
      flex: 1;
      padding: 24px;
      overflow-y: auto;
      display: none;
      animation: fade 0.4s ease;
    }
    .screen.active { display: block; }
    h2 {
      color: #136c3e;
      margin-bottom: 16px;
      text-align: center;
    }
    h3 {
      color: #1c4229;
      margin-top: 24px;
      font-size: 1rem;
    }
    input, select {
      width: 100%;
      padding: 10px;
      margin-bottom: 12px;
      border-radius: 8px;
      border: 1px solid #ccc;
      font-size: 0.95rem;
    }
    button {
      width: 100%;
      background: #136c3e;
      color: white;
      border: none;
      padding: 12px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 1rem;
      margin-top: 8px;
      cursor: pointer;
      transition: 0.2s;
    }
    button:hover { background: #0f4c2a; }
    button.alt {
      background: white;
      color: #136c3e;
      border: 2px solid #136c3e;
    }
    .menu-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-top: 10px;
    }
    .card {
      border: 1px solid #ccc;
      border-radius: 12px;
      padding: 16px 8px;
      text-align: center;
      background: #fafafa;
      font-size: 0.9rem;
    }
    .card:hover { background: #e9f8ed; }
    .nav {
      text-align: center;
      font-size: 0.8rem;
      padding: 6px 0;
      color: #777;
      background: #f0f0f0;
      border-top: 1px solid #ddd;
    }
    @keyframes fade {
      from {opacity: 0; transform: translateY(10px);}
      to {opacity: 1; transform: translateY(0);}
    }
  </style>
</head>
<body>
  <div class="phone">
    <div id="register" class="screen active">
      <h2>Pendaftaran</h2>
      <input type="text" placeholder="Nama" />
      <input type="email" placeholder="Email" />
      <input type="tel" placeholder="Nomor HP" />
      <input type="number" placeholder="Umur" />
      <select>
        <option>Gender</option>
        <option>Laki-laki</option>
        <option>Perempuan</option>
      </select>
      <button onclick="showPage('main')">Daftar Sekarang</button>
    </div>

    <div id="main"
