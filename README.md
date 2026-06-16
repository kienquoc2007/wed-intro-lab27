<!DOCTYPE html><html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  <title>Mini Project 1 - HTML5 Structure</title>  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
    }

    body{
      font-family:Arial, sans-serif;
      background:#0f172a;
      color:white;
      line-height:1.7;
    }

    header{
      height:100vh;
      display:flex;
      flex-direction:column;
      justify-content:center;
      align-items:center;
      text-align:center;
      padding:20px;
      background:linear-gradient(135deg,#0f172a,#1e293b);
    }

    header h1{
      font-size:60px;
      margin-bottom:20px;
      color:#38bdf8;
    }

    header p{
      max-width:700px;
      font-size:20px;
      color:#cbd5e1;
    }

    .btn{
      margin-top:30px;
      display:inline-block;
      padding:14px 28px;
      background:#38bdf8;
      color:#0f172a;
      text-decoration:none;
      border-radius:12px;
      font-weight:bold;
      transition:0.3s;
    }

    .btn:hover{
      transform:translateY(-3px);
    }

    section{
      padding:80px 10%;
    }

    .title{
      font-size:40px;
      margin-bottom:20px;
      color:#38bdf8;
    }

    .card-container{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:20px;
      margin-top:40px;
    }

    .card{
      background:#1e293b;
      padding:25px;
      border-radius:18px;
      border:1px solid #334155;
      transition:0.3s;
    }

    .card:hover{
      transform:translateY(-5px);
    }

    .card h3{
      margin-bottom:15px;
      color:#7dd3fc;
    }

    .folder{
      background:#111827;
      padding:25px;
      border-radius:16px;
      margin-top:30px;
      overflow:auto;
      font-family:monospace;
      color:#e5e7eb;
    }

    .image-box{
      margin-top:30px;
      background:#1e293b;
      border-radius:16px;
      padding:20px;
      text-align:center;
      border:1px solid #334155;
    }

    .image-box img{
      width:100%;
      max-width:900px;
      border-radius:12px;
      margin-top:15px;
    }

    footer{
      text-align:center;
      padding:30px;
      background:#020617;
      color:#94a3b8;
    }

    code{
      color:#7dd3fc;
    }

  </style></head><body>  <!-- HERO -->  <header><h1>Mini Project HTML5</h1>

<p>
  Project mô tả cấu trúc tài liệu HTML5 bằng giao diện trực quan,
  semantic HTML và DOM Tree hiện đại.
</p>

<a href="#about" class="btn">Khám phá Project</a>

  </header>  <!-- GIỚI THIỆU -->  <section id="about"><h2 class="title">Giới thiệu</h2>

<p>
  Đây là mini-project môn HTML/CSS nhằm giúp sinh viên hiểu rõ:
</p>

<div class="card-container">

  <div class="card">
    <h3>DOCTYPE</h3>
    <p>Khai báo chuẩn HTML5 cho trình duyệt.</p>
  </div>

  <div class="card">
    <h3>DOM Tree</h3>
    <p>Minh họa cấu trúc lồng nhau của HTML.</p>
  </div>
