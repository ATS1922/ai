<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Petualangan AI - Sekolah SD</title>
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      background: #0a0a1a;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .slides-container {
      width: 100%;
      height: 100%;
      position: relative;
    }
    .slide {
      width: 100%;
      height: 100%;
      position: absolute;
      top: 0;
      left: 0;
      opacity: 0;
      transition: opacity 0.5s ease-in-out;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .slide.active {
      opacity: 1;
      z-index: 1;
    }
    .slide section {
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
    }
    /* Navigation buttons */
    .nav-buttons {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 1000;
      display: flex;
      gap: 10px;
    }
    .nav-btn {
      background: rgba(0, 212, 255, 0.15);
      border: 1px solid rgba(0, 212, 255, 0.4);
      color: #00d4ff;
      width: 50px;
      height: 50px;
      border-radius: 50%;
      cursor: pointer;
      font-size: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.2s;
      backdrop-filter: blur(5px);
    }
    .nav-btn:hover {
      background: rgba(0, 212, 255, 0.3);
      transform: scale(1.05);
      box-shadow: 0 0 20px rgba(0, 212, 255, 0.3);
    }
    .nav-btn:active {
      transform: scale(0.95);
    }
    .slide-indicator {
      position: fixed;
      bottom: 30px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 1000;
      display: flex;
      gap: 12px;
    }
    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: rgba(255,255,255,0.2);
      cursor: pointer;
      transition: all 0.3s;
    }
    .dot.active {
      background: #00d4ff;
      box-shadow: 0 0 15px rgba(0, 212, 255, 0.6);
      width: 30px;
      border-radius: 5px;
    }
    .keyboard-hint {
      position: fixed;
      bottom: 25px;
      left: 20px;
      z-index: 1000;
      color: #5a6280;
      font-size: 13px;
      font-family: 'Inter', sans-serif;
      letter-spacing: 0.5px;
    }
  </style>
</head>
<body>

<div class="slides-container" id="slidesContainer">
  
  <!-- SLIDE 1: Apa Itu AI? -->
  <div class="slide active" id="slide1">
    <section style="width:100%;height:100%;margin:0 auto;overflow:hidden;position:relative;background:linear-gradient(135deg,#0a0a1a 0%,#0d0d2b 30%,#1a1a3e 60%,#0d0d2b 100%);font-family:'Inter',system-ui,-apple-system,sans-serif;">
      <div style="position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.04) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.04) 1px,transparent 1px);background-size:60px 60px;z-index:1;"></div>
      <div style="position:absolute;top:-200px;right:-100px;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,rgba(0,212,255,0.08) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:absolute;bottom:-150px;left:-100px;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(123,47,252,0.06) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:absolute;inset:0;z-index:2;opacity:0.35;">
        <img src="https://agent-assets-prod.aippt.com/attachments/019fe6e94a9073319c15b2b8e4f1126c/generated/df76e76758f0ca7d.png" style="width:100%;height:100%;object-fit:cover;" alt="Robot AI">
      </div>
      <div style="position:absolute;inset:0;z-index:3;background:linear-gradient(135deg,rgba(10,10,26,0.85) 0%,rgba(10,10,26,0.5) 40%,rgba(10,10,26,0.7) 100%);"></div>
      <div style="position:relative;z-index:4;width:100%;height:100%;display:flex;flex-direction:column;justify-content:center;padding:0 120px;">
        <div style="display:inline-flex;align-items:center;gap:10px;margin-bottom:20px;">
          <span style="display:inline-block;width:30px;height:2px;background:#00d4ff;border-radius:2px;"></span>
          <span style="font-size:18px;font-weight:500;color:#00d4ff;letter-spacing:4px;text-transform:uppercase;">PETUALANGAN DIGITAL</span>
        </div>
        <h1 style="font-size:128px;font-weight:800;color:#ffffff;margin:0;line-height:1.1;letter-spacing:-2px;text-shadow:0 0 40px rgba(0,212,255,0.3),0 0 80px rgba(0,212,255,0.15);">
          Apa Itu <span style="color:#00d4ff;text-shadow:0 0 50px rgba(0,212,255,0.5),0 0 100px rgba(0,212,255,0.2);">AI</span>?
        </h1>
        <p style="font-size:36px;font-weight:400;color:#a0a8c0;margin:20px 0 0 0;line-height:1.4;max-width:800px;">
          Pengenalan Kecerdasan Buatan<br>untuk Anak Hebat Sekolah SD
        </p>
        <div style="width:80px;height:3px;background:linear-gradient(90deg,#00d4ff,#7b2ffc);border-radius:3px;margin:40px 0 0 0;"></div>
        <div style="position:absolute;bottom:50px;left:120px;right:120px;display:flex;justify-content:space-between;align-items:center;">
          <span style="font-size:18px;font-weight:400;color:#5a6280;letter-spacing:2px;">SEKOLAH SD</span>
          <span style="font-size:18px;font-weight:400;color:#5a6280;letter-spacing:2px;">2026</span>
        </div>
      </div>
      <div style="position:absolute;bottom:0;left:0;right:0;height:3px;z-index:5;background:linear-gradient(90deg,transparent 0%,#00d4ff 20%,#7b2ffc 50%,#00d4ff 80%,transparent 100%);"></div>
    </section>
  </div>

  <!-- SLIDE 2: Petualangan Kita Hari Ini -->
  <div class="slide" id="slide2">
    <section style="width:100%;height:100%;margin:0 auto;overflow:hidden;position:relative;background:linear-gradient(135deg,#0a0a1a 0%,#0f0f2a 50%,#0a0a1a 100%);font-family:'Inter',system-ui,-apple-system,sans-serif;">
      <div style="position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);background-size:60px 60px;z-index:1;"></div>
      <div style="position:absolute;top:-120px;right:-80px;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(0,212,255,0.06) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:relative;z-index:2;width:100%;height:100%;padding:80px 120px;display:flex;flex-direction:column;">
        <div style="display:flex;align-items:center;gap:14px;margin-bottom:16px;">
          <div style="width:6px;height:30px;background:linear-gradient(180deg,#00d4ff,#7b2ffc);border-radius:3px;"></div>
          <h2 style="font-size:44px;font-weight:700;color:#ffffff;margin:0;">Petualangan Kita Hari Ini</h2>
        </div>
        <p style="font-size:24px;font-weight:400;color:#7a82a0;margin:0 0 60px 60px;">5 langkah seru untuk mengenal AI</p>
        <div style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:36px;padding-left:60px;max-width:900px;">
          <div style="display:flex;align-items:center;gap:30px;">
            <div style="width:56px;height:56px;border-radius:50%;background:linear-gradient(135deg,rgba(0,212,255,0.15),rgba(0,212,255,0.05));border:1.5px solid rgba(0,212,255,0.3);display:flex;align-items:center;justify-content:center;flex-shrink:0;">
              <i class="fas fa-robot" style="font-size:22px;color:#00d4ff;"></i>
            </div>
            <div style="position:relative;padding-left:10px;">
              <div style="position:absolute;left:-22px;top:50%;transform:translateY(-50%);width:12px;height:12px;border-radius:50%;background:#00d4ff;box-shadow:0 0 12px rgba(0,212,255,0.5);"></div>
              <span style="font-size:30px;font-weight:700;color:#ffffff;">Siapa AI?</span>
              <p style="font-size:18px;font-weight:400;color:#6a7290;margin:4px 0 0;">Kenalan dengan otak pintar buatan manusia</p>
            </div>
          </div>
          <div style="width:2px;height:20px;background:linear-gradient(180deg,rgba(0,212,255,0.4),rgba(0,212,255,0.1));margin-left:27px;"></div>
          <div style="display:flex;align-items:center;gap:30px;">
            <div style="width:56px;height:56px;border-radius:50%;background:linear-gradient(135deg,rgba(123,47,252,0.15),rgba(123,47,252,0.05));border:1.5px solid rgba(123,47,252,0.3);display:flex;align-items:center;justify-content:center;flex-shrink:0;">
              <i class="fas fa-cogs" style="font-size:22px;color:#7b2ffc;"></i>
            </div>
            <div style="position:relative;padding-left:10px;">
              <div style="position:absolute;left:-22px;top:50%;transform:translateY(-50%);width:12px;height:12px;border-radius:50%;background:#7b2ffc;box-shadow:0 0 12px rgba(123,47,252,0.5);"></div>
              <span style="font-size:30px;font-weight:700;color:#ffffff;">Cara Kerja AI</span>
              <p style="font-size:18px;font-weight:400;color:#6a7290;margin:4px 0 0;">Gimana sih AI bisa pintar?</p>
            </div>
          </div>
          <div style="width:2px;height:20px;background:linear-gradient(180deg,rgba(123,47,252,0.4),rgba(0,212,255,0.1));margin-left:27px;"></div>
          <div style="display:flex;align-items:center;gap:30px;">
            <div style="width:56px;height:56px;border-radius:50%;background:linear-gradient(135deg,rgba(0,212,255,0.15),rgba(0,212,255,0.05));border:1.5px solid rgba(0,212,255,0.3);display:flex;align-items:center;justify-content:center;flex-shrink:0;">
              <i class="fas fa-magic" style="font-size:22px;color:#00d4ff;"></i>
            </div>
            <div style="position:relative;padding-left:10px;">
              <div style="position:absolute;left:-22px;top:50%;transform:translateY(-50%);width:12px;height:12px;border-radius:50%;background:#00d4ff;box-shadow:0 0 12px rgba(0,212,255,0.5);"></div>
              <span style="font-size:30px;font-weight:700;color:#ffffff;">AI di Sekitar Kita</span>
              <p style="font-size:18px;font-weight:400;color:#6a7290;margin:4px 0 0;">Ternyata AI sudah ada di hidup kita sehari-hari!</p>
            </div>
          </div>
          <div style="width:2px;height:20px;background:linear-gradient(180deg,rgba(0,212,255,0.4),rgba(123,47,252,0.1));margin-left:27px;"></div>
          <div style="display:flex;align-items:center;gap:30px;">
            <div style="width:56px;height:56px;border-radius:50%;background:linear-gradient(135deg,rgba(123,47,252,0.15),rgba(123,47,252,0.05));border:1.5px solid rgba(123,47,252,0.3);display:flex;align-items:center;justify-content:center;flex-shrink:0;">
              <i class="fas fa-graduation-cap" style="font-size:22px;color:#7b2ffc;"></i>
            </div>
            <div style="position:relative;padding-left:10px;">
              <div style="position:absolute;left:-22px;top:50%;transform:translateY(-50%);width:12px;height:12px;border-radius:50%;background:#7b2ffc;box-shadow:0 0 12px rgba(123,47,252,0.5);"></div>
              <span style="font-size:30px;font-weight:700;color:#ffffff;">AI Belajar dari Contoh</span>
              <p style="font-size:18px;font-weight:400;color:#6a7290;margin:4px 0 0;">Seperti kita, AI juga perlu belajar!</p>
            </div>
          </div>
          <div style="width:2px;height:20px;background:linear-gradient(180deg,rgba(123,47,252,0.4),rgba(0,212,255,0.1));margin-left:27px;"></div>
          <div style="display:flex;align-items:center;gap:30px;">
            <div style="width:56px;height:56px;border-radius:50%;background:linear-gradient(135deg,rgba(0,212,255,0.15),rgba(0,212,255,0.05));border:1.5px solid rgba(0,212,255,0.3);display:flex;align-items:center;justify-content:center;flex-shrink:0;">
              <i class="fas fa-rocket" style="font-size:22px;color:#00d4ff;"></i>
            </div>
            <div style="position:relative;padding-left:10px;">
              <div style="position:absolute;left:-22px;top:50%;transform:translateY(-50%);width:12px;height:12px;border-radius:50%;background:#00d4ff;box-shadow:0 0 12px rgba(0,212,255,0.5);"></div>
              <span style="font-size:30px;font-weight:700;color:#ffffff;">Masa Depan Bersama AI</span>
              <p style="font-size:18px;font-weight:400;color:#6a7290;margin:4px 0 0;">Apa yang bisa kita lakukan dengan AI?</p>
            </div>
          </div>
        </div>
      </div>
      <div style="position:absolute;right:0;top:0;bottom:0;width:3px;z-index:3;background:linear-gradient(180deg,transparent 0%,rgba(0,212,255,0.15) 20%,rgba(123,47,252,0.15) 50%,rgba(0,212,255,0.15) 80%,transparent 100%);"></div>
      <div style="position:absolute;bottom:0;left:0;right:0;height:2px;z-index:5;background:linear-gradient(90deg,transparent 0%,rgba(0,212,255,0.3) 20%,rgba(123,47,252,0.3) 50%,rgba(0,212,255,0.3) 80%,transparent 100%);"></div>
    </section>
  </div>

  <!-- SLIDE 3: Siapa AI? -->
  <div class="slide" id="slide3">
    <section style="width:100%;height:100%;margin:0 auto;overflow:hidden;position:relative;background:linear-gradient(135deg,#0a0a1a 0%,#0f0f2a 50%,#0a0a1a 100%);font-family:'Inter',system-ui,-apple-system,sans-serif;">
      <div style="position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);background-size:60px 60px;z-index:1;"></div>
      <div style="position:absolute;top:-100px;left:30%;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(0,212,255,0.06) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:relative;z-index:2;width:100%;height:100%;display:flex;padding:0;">
        <div style="width:45%;height:100%;position:relative;overflow:hidden;">
          <img src="https://agent-assets-prod.aippt.com/attachments/019fe6e94a9073319c15b2b8e4f1126c/generated/1558fa7588075f22.png" style="width:100%;height:100%;object-fit:cover;opacity:0.85;" alt="AI Concept">
          <div style="position:absolute;inset:0;background:linear-gradient(90deg,rgba(10,10,26,0.3) 0%,rgba(10,10,26,0.6) 100%);"></div>
        </div>
        <div style="width:55%;height:100%;padding:80px 80px 80px 60px;display:flex;flex-direction:column;justify-content:center;">
          <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px;">
            <div style="width:40px;height:2px;background:#00d4ff;border-radius:2px;"></div>
            <span style="font-size:18px;font-weight:500;color:#00d4ff;letter-spacing:3px;text-transform:uppercase;">BAGIAN 1</span>
          </div>
          <h2 style="font-size:52px;font-weight:800;color:#ffffff;margin:0 0 50px 0;line-height:1.2;text-shadow:0 0 30px rgba(0,212,255,0.15);">
            Siapa <span style="color:#00d4ff;">AI</span>?
          </h2>
          <div style="background:rgba(0,212,255,0.06);border:1px solid rgba(0,212,255,0.15);border-radius:16px;padding:30px 36px;margin-bottom:40px;">
            <p style="font-size:28px;font-weight:500;color:#e0e4f0;margin:0;line-height:1.5;">
              AI adalah <span style="color:#00d4ff;font-weight:700;">"otak pintar"</span> buatan manusia<br>yang tinggal di dalam komputer!
            </p>
          </div>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:20px;">
            <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.06);border-radius:12px;padding:20px 24px;display:flex;align-items:flex-start;gap:16px;">
              <div style="width:40px;height:40px;border-radius:10px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-user-cog" style="font-size:18px;color:#00d4ff;"></i>
              </div>
              <div>
                <p style="font-size:20px;font-weight:600;color:#ffffff;margin:0 0 4px;">Dibuat Manusia</p>
                <p style="font-size:16px;font-weight:400;color:#7a82a0;margin:0;">Manusia membuat AI dengan kode dan data</p>
              </div>
            </div>
            <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.06);border-radius:12px;padding:20px 24px;display:flex;align-items:flex-start;gap:16px;">
              <div style="width:40px;height:40px;border-radius:10px;background:linear-gradient(135deg,rgba(123,47,252,0.2),rgba(123,47,252,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-database" style="font-size:18px;color:#7b2ffc;"></i>
              </div>
              <div>
                <p style="font-size:20px;font-weight:600;color:#ffffff;margin:0 0 4px;">Menerima Data</p>
                <p style="font-size:16px;font-weight:400;color:#7a82a0;margin:0;">AI bisa lihat, dengar, dan baca</p>
              </div>
            </div>
            <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.06);border-radius:12px;padding:20px 24px;display:flex;align-items:flex-start;gap:16px;">
              <div style="width:40px;height:40px;border-radius:10px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-brain" style="font-size:18px;color:#00d4ff;"></i>
              </div>
              <div>
                <p style="font-size:20px;font-weight:600;color:#ffffff;margin:0 0 4px;">Belajar dari Data</p>
                <p style="font-size:16px;font-weight:400;color:#7a82a0;margin:0;">Makin banyak data, makin pintar</p>
              </div>
            </div>
            <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(255,255,255,0.06);border-radius:12px;padding:20px 24px;display:flex;align-items:flex-start;gap:16px;">
              <div style="width:40px;height:40px;border-radius:10px;background:linear-gradient(135deg,rgba(123,47,252,0.2),rgba(123,47,252,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-check-circle" style="font-size:18px;color:#7b2ffc;"></i>
              </div>
              <div>
                <p style="font-size:20px;font-weight:600;color:#ffffff;margin:0 0 4px;">Memberi Jawaban</p>
                <p style="font-size:16px;font-weight:400;color:#7a82a0;margin:0;">AI bisa jawab pertanyaan dan bantu tugas</p>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div style="position:absolute;bottom:0;left:0;right:0;height:2px;z-index:5;background:linear-gradient(90deg,transparent 0%,rgba(0,212,255,0.3) 20%,rgba(123,47,252,0.3) 50%,rgba(0,212,255,0.3) 80%,transparent 100%);"></div>
    </section>
  </div>

  <!-- SLIDE 4: Cara Kerja AI -->
  <div class="slide" id="slide4">
    <section style="width:100%;height:100%;margin:0 auto;overflow:hidden;position:relative;background:linear-gradient(135deg,#0a0a1a 0%,#0f0f2a 50%,#0a0a1a 100%);font-family:'Inter',system-ui,-apple-system,sans-serif;">
      <div style="position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);background-size:60px 60px;z-index:1;"></div>
      <div style="position:absolute;bottom:-100px;right:20%;width:450px;height:450px;border-radius:50%;background:radial-gradient(circle,rgba(123,47,252,0.06) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:relative;z-index:2;width:100%;height:100%;display:flex;padding:0;flex-direction:row-reverse;">
        <div style="width:45%;height:100%;position:relative;overflow:hidden;">
          <img src="https://agent-assets-prod.aippt.com/attachments/019fe6e94a9073319c15b2b8e4f1126c/generated/3be81d9feb11cfad.png" style="width:100%;height:100%;object-fit:cover;opacity:0.85;" alt="Cara Kerja AI">
          <div style="position:absolute;inset:0;background:linear-gradient(270deg,rgba(10,10,26,0.3) 0%,rgba(10,10,26,0.6) 100%);"></div>
        </div>
        <div style="width:55%;height:100%;padding:80px 60px 80px 80px;display:flex;flex-direction:column;justify-content:center;">
          <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px;">
            <div style="width:40px;height:2px;background:#7b2ffc;border-radius:2px;"></div>
            <span style="font-size:18px;font-weight:500;color:#7b2ffc;letter-spacing:3px;text-transform:uppercase;">BAGIAN 2</span>
          </div>
          <h2 style="font-size:52px;font-weight:800;color:#ffffff;margin:0 0 50px 0;line-height:1.2;text-shadow:0 0 30px rgba(123,47,252,0.15);">
            Cara Kerja <span style="color:#7b2ffc;">AI</span>
          </h2>
          <div style="background:rgba(123,47,252,0.06);border:1px solid rgba(123,47,252,0.15);border-radius:16px;padding:24px 32px;margin-bottom:40px;">
            <p style="font-size:22px;font-weight:400;color:#d0d4e0;margin:0;line-height:1.5;">
              <i class="fas fa-lightbulb" style="color:#7b2ffc;margin-right:10px;"></i>
              Seperti kamu belajar naik sepeda — makin sering latihan, makin lancar! 
              <span style="color:#7b2ffc;font-weight:600;">AI juga begitu!</span>
            </p>
          </div>
          <div style="display:flex;flex-direction:column;gap:24px;">
            <div style="display:flex;align-items:flex-start;gap:24px;background:rgba(255,255,255,0.02);border-radius:14px;padding:20px 28px;border:1px solid rgba(255,255,255,0.05);">
              <div style="width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <span style="font-size:22px;font-weight:800;color:#00d4ff;">1</span>
              </div>
              <div style="flex:1;">
                <div style="display:flex;align-items:center;gap:12px;margin-bottom:6px;">
                  <i class="fas fa-cloud-upload-alt" style="font-size:18px;color:#00d4ff;"></i>
                  <span style="font-size:24px;font-weight:700;color:#ffffff;">Kumpulkan Data</span>
                </div>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:0;">AI diberi banyak contoh — gambar, suara, atau tulisan</p>
              </div>
            </div>
            <div style="display:flex;align-items:flex-start;gap:24px;background:rgba(255,255,255,0.02);border-radius:14px;padding:20px 28px;border:1px solid rgba(255,255,255,0.05);">
              <div style="width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,rgba(123,47,252,0.2),rgba(123,47,252,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <span style="font-size:22px;font-weight:800;color:#7b2ffc;">2</span>
              </div>
              <div style="flex:1;">
                <div style="display:flex;align-items:center;gap:12px;margin-bottom:6px;">
                  <i class="fas fa-chalkboard-teacher" style="font-size:18px;color:#7b2ffc;"></i>
                  <span style="font-size:24px;font-weight:700;color:#ffffff;">Latih AI</span>
                </div>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:0;">AI mencari pola dari data, seperti belajar dari guru</p>
              </div>
            </div>
            <div style="display:flex;align-items:flex-start;gap:24px;background:rgba(255,255,255,0.02);border-radius:14px;padding:20px 28px;border:1px solid rgba(255,255,255,0.05);">
              <div style="width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <span style="font-size:22px;font-weight:800;color:#00d4ff;">3</span>
              </div>
              <div style="flex:1;">
                <div style="display:flex;align-items:center;gap:12px;margin-bottom:6px;">
                  <i class="fas fa-play-circle" style="font-size:18px;color:#00d4ff;"></i>
                  <span style="font-size:24px;font-weight:700;color:#ffffff;">AI Siap Digunakan</span>
                </div>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:0;">AI bisa menjawab, mengenali, atau melakukan sesuatu!</p>
              </div>
            </div>
          </div>
          <div style="display:flex;align-items:center;justify-content:center;gap:16px;margin-top:28px;">
            <div style="display:flex;align-items:center;gap:8px;">
              <span style="font-size:14px;font-weight:500;color:#5a6280;">DATA</span>
              <i class="fas fa-arrow-right" style="font-size:14px;color:#5a6280;"></i>
              <span style="font-size:14px;font-weight:500;color:#5a6280;">BELAJAR</span>
              <i class="fas fa-arrow-right" style="font-size:14px;color:#5a6280;"></i>
              <span style="font-size:14px;font-weight:500;color:#5a6280;">KEPUTUSAN</span>
            </div>
          </div>
        </div>
      </div>
      <div style="position:absolute;bottom:0;left:0;right:0;height:2px;z-index:5;background:linear-gradient(90deg,transparent 0%,rgba(123,47,252,0.3) 20%,rgba(0,212,255,0.3) 50%,rgba(123,47,252,0.3) 80%,transparent 100%);"></div>
    </section>
  </div>

  <!-- SLIDE 5: AI di Sekitar Kita -->
  <div class="slide" id="slide5">
    <section style="width:100%;height:100%;margin:0 auto;overflow:hidden;position:relative;background:linear-gradient(160deg,#0a0a1a 0%,#0e0e28 40%,#0a0a1a 100%);font-family:'Inter',system-ui,-apple-system,sans-serif;">
      <div style="position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);background-size:60px 60px;z-index:1;"></div>
      <div style="position:absolute;top:-80px;right:-80px;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(0,212,255,0.07) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:absolute;bottom:-80px;left:40%;width:300px;height:300px;border-radius:50%;background:radial-gradient(circle,rgba(123,47,252,0.05) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:relative;z-index:2;width:100%;height:100%;padding:70px 100px;display:flex;flex-direction:column;">
        <div style="display:flex;align-items:center;gap:14px;margin-bottom:16px;">
          <div style="width:6px;height:30px;background:linear-gradient(180deg,#00d4ff,#7b2ffc);border-radius:3px;"></div>
          <h2 style="font-size:44px;font-weight:700;color:#ffffff;margin:0;">AI di <span style="color:#00d4ff;">Sekitar Kita</span></h2>
        </div>
        <p style="font-size:22px;font-weight:400;color:#7a82a0;margin:0 0 50px 60px;">
          <i class="fas fa-lightbulb" style="color:#00d4ff;margin-right:8px;"></i>
          Tanpa sadar, kamu sudah pakai AI setiap hari!
        </p>
        <div style="flex:1;display:grid;grid-template-columns:1fr 1fr;grid-template-rows:1fr 1fr;gap:30px;max-width:1100px;margin:0 auto;align-content:center;">
          <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(0,212,255,0.15);border-radius:18px;padding:32px;display:flex;flex-direction:column;">
            <div style="width:56px;height:56px;border-radius:14px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;margin-bottom:18px;">
              <i class="fas fa-microphone" style="font-size:24px;color:#00d4ff;"></i>
            </div>
            <h3 style="font-size:24px;font-weight:700;color:#ffffff;margin:0 0 8px;">Asisten Suara</h3>
            <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:0;line-height:1.5;">"Halo Siri, apa kabar?" — Siri, Google, Alexa bisa dengar dan jawab!</p>
          </div>
          <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(123,47,252,0.15);border-radius:18px;padding:32px;display:flex;flex-direction:column;">
            <div style="width:56px;height:56px;border-radius:14px;background:linear-gradient(135deg,rgba(123,47,252,0.2),rgba(123,47,252,0.05));display:flex;align-items:center;justify-content:center;margin-bottom:18px;">
              <i class="fab fa-youtube" style="font-size:24px;color:#7b2ffc;"></i>
            </div>
            <h3 style="font-size:24px;font-weight:700;color:#ffffff;margin:0 0 8px;">Rekomendasi Video</h3>
            <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:0;line-height:1.5;">YouTube tahu video apa yang kamu suka — itu AI yang merekomendasikan!</p>
          </div>
          <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(0,212,255,0.15);border-radius:18px;padding:32px;display:flex;flex-direction:column;">
            <div style="width:56px;height:56px;border-radius:14px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;margin-bottom:18px;">
              <i class="fas fa-gamepad" style="font-size:24px;color:#00d4ff;"></i>
            </div>
            <h3 style="font-size:24px;font-weight:700;color:#ffffff;margin:0 0 8px;">Lawan di Game</h3>
            <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:0;line-height:1.5;">Musuh di game yang bisa berpikir? Itu AI yang jadi lawan bermainmu!</p>
          </div>
          <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(123,47,252,0.15);border-radius:18px;padding:32px;display:flex;flex-direction:column;">
            <div style="width:56px;height:56px;border-radius:14px;background:linear-gradient(135deg,rgba(123,47,252,0.2),rgba(123,47,252,0.05));display:flex;align-items:center;justify-content:center;margin-bottom:18px;">
              <i class="fas fa-camera-retro" style="font-size:24px;color:#7b2ffc;"></i>
            </div>
            <h3 style="font-size:24px;font-weight:700;color:#ffffff;margin:0 0 8px;">Filter Kamera</h3>
            <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:0;line-height:1.5;">Wajah jadi lucu pakai filter — AI yang mendeteksi wajahmu!</p>
          </div>
        </div>
        <div style="text-align:center;margin-top:30px;">
          <p style="font-size:18px;font-weight:400;color:#5a6280;">
            <i class="fas fa-star" style="color:#00d4ff;margin-right:6px;"></i>
            AI sudah ada di mana-mana! Seru, kan?
          </p>
        </div>
      </div>
      <div style="position:absolute;bottom:0;left:0;right:0;height:2px;z-index:5;background:linear-gradient(90deg,transparent 0%,rgba(0,212,255,0.3) 20%,rgba(123,47,252,0.3) 50%,rgba(0,212,255,0.3) 80%,transparent 100%);"></div>
    </section>
  </div>

  <!-- SLIDE 6: AI Belajar dari Contoh -->
  <div class="slide" id="slide6">
    <section style="width:100%;height:100%;margin:0 auto;overflow:hidden;position:relative;background:linear-gradient(160deg,#0a0a1a 0%,#0e0e28 40%,#0a0a1a 100%);font-family:'Inter',system-ui,-apple-system,sans-serif;">
      <div style="position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);background-size:60px 60px;z-index:1;"></div>
      <div style="position:absolute;top:-100px;left:10%;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(0,212,255,0.06) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:relative;z-index:2;width:100%;height:100%;display:flex;padding:0;">
        <div style="width:50%;height:100%;padding:80px 60px 80px 100px;display:flex;flex-direction:column;justify-content:center;">
          <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px;">
            <div style="width:40px;height:2px;background:#00d4ff;border-radius:2px;"></div>
            <span style="font-size:18px;font-weight:500;color:#00d4ff;letter-spacing:3px;text-transform:uppercase;">BAGIAN 4</span>
          </div>
          <h2 style="font-size:52px;font-weight:800;color:#ffffff;margin:0 0 20px 0;line-height:1.2;text-shadow:0 0 30px rgba(0,212,255,0.15);">
            AI Belajar dari <span style="color:#00d4ff;">Contoh</span>
          </h2>
          <div style="background:rgba(0,212,255,0.06);border:1px solid rgba(0,212,255,0.15);border-radius:14px;padding:20px 28px;margin-bottom:36px;">
            <p style="font-size:22px;font-weight:400;color:#d0d4e0;margin:0;line-height:1.5;">
              <i class="fas fa-child" style="color:#00d4ff;margin-right:10px;"></i>
              Seperti adik kecil belajar <span style="color:#00d4ff;font-weight:600;">mengenal hewan</span> — dilihatkan kucing terus-terusan, lama-lama tahu itu kucing!
            </p>
          </div>
          <div style="display:flex;flex-direction:column;gap:20px;">
            <div style="display:flex;align-items:flex-start;gap:18px;background:rgba(255,255,255,0.02);border-radius:14px;padding:20px 24px;border:1px solid rgba(255,255,255,0.05);">
              <div style="width:44px;height:44px;border-radius:11px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-images" style="font-size:18px;color:#00d4ff;"></i>
              </div>
              <div>
                <span style="font-size:22px;font-weight:700;color:#ffffff;">Butuh Banyak Contoh</span>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:4px 0 0;">Makin banyak contoh, makin akurat AI</p>
              </div>
            </div>
            <div style="display:flex;align-items:flex-start;gap:18px;background:rgba(255,255,255,0.02);border-radius:14px;padding:20px 24px;border:1px solid rgba(255,255,255,0.05);">
              <div style="width:44px;height:44px;border-radius:11px;background:linear-gradient(135deg,rgba(123,47,252,0.2),rgba(123,47,252,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-search" style="font-size:18px;color:#7b2ffc;"></i>
              </div>
              <div>
                <span style="font-size:22px;font-weight:700;color:#ffffff;">Mencari Pola</span>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:4px 0 0;">AI mencari persamaan dari semua contoh</p>
              </div>
            </div>
            <div style="display:flex;align-items:flex-start;gap:18px;background:rgba(255,255,255,0.02);border-radius:14px;padding:20px 24px;border:1px solid rgba(255,255,255,0.05);">
              <div style="width:44px;height:44px;border-radius:11px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-chart-line" style="font-size:18px;color:#00d4ff;"></i>
              </div>
              <div>
                <span style="font-size:22px;font-weight:700;color:#ffffff;">Makin Pintar Terus</span>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:4px 0 0;">Seperti nilaimu di sekolah yang makin baik!</p>
              </div>
            </div>
          </div>
          <div style="margin-top:28px;padding:16px 24px;background:rgba(0,212,255,0.04);border-radius:12px;border-left:3px solid #00d4ff;">
            <p style="font-size:18px;font-weight:400;color:#8a92b0;margin:0;">
              <i class="fas fa-laugh-wink" style="color:#00d4ff;margin-right:8px;"></i>
              Seru! Ini namanya <span style="color:#00d4ff;font-weight:600;">Machine Learning</span> — bagian dari AI yang belajar dari contoh!
            </p>
          </div>
        </div>
        <div style="width:50%;height:100%;position:relative;overflow:hidden;">
          <img src="https://agent-assets-prod.aippt.com/attachments/019fe6e94a9073319c15b2b8e4f1126c/generated/179bcfea4bbd4569.png" style="width:100%;height:100%;object-fit:cover;opacity:0.85;" alt="AI Learning">
          <div style="position:absolute;inset:0;background:linear-gradient(90deg,rgba(10,10,26,0.5) 0%,rgba(10,10,26,0.2) 100%);"></div>
        </div>
      </div>
      <div style="position:absolute;bottom:0;left:0;right:0;height:2px;z-index:5;background:linear-gradient(90deg,transparent 0%,rgba(0,212,255,0.3) 20%,rgba(123,47,252,0.3) 50%,rgba(0,212,255,0.3) 80%,transparent 100%);"></div>
    </section>
  </div>

  <!-- SLIDE 7: Masa Depan Bersama AI -->
  <div class="slide" id="slide7">
    <section style="width:100%;height:100%;margin:0 auto;overflow:hidden;position:relative;background:linear-gradient(160deg,#0a0a1a 0%,#0e0e28 50%,#0a0a1a 100%);font-family:'Inter',system-ui,-apple-system,sans-serif;">
      <div style="position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);background-size:60px 60px;z-index:1;"></div>
      <div style="position:absolute;bottom:-100px;right:10%;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(0,212,255,0.06) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:absolute;top:-80px;left:50%;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(123,47,252,0.05) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:relative;z-index:2;width:100%;height:100%;display:flex;padding:0;flex-direction:row-reverse;">
        <div style="width:50%;height:100%;position:relative;overflow:hidden;">
          <img src="https://agent-assets-prod.aippt.com/attachments/019fe6e94a9073319c15b2b8e4f1126c/generated/2c12a583f385313c.png" style="width:100%;height:100%;object-fit:cover;opacity:0.85;" alt="Future AI">
          <div style="position:absolute;inset:0;background:linear-gradient(270deg,rgba(10,10,26,0.3) 0%,rgba(10,10,26,0.6) 100%);"></div>
        </div>
        <div style="width:50%;height:100%;padding:80px 60px 80px 100px;display:flex;flex-direction:column;justify-content:center;">
          <div style="display:flex;align-items:center;gap:12px;margin-bottom:12px;">
            <div style="width:40px;height:2px;background:linear-gradient(90deg,#00d4ff,#7b2ffc);border-radius:2px;"></div>
            <span style="font-size:18px;font-weight:500;color:#7b2ffc;letter-spacing:3px;text-transform:uppercase;">BAGIAN 5</span>
          </div>
          <h2 style="font-size:52px;font-weight:800;color:#ffffff;margin:0 0 50px 0;line-height:1.2;text-shadow:0 0 30px rgba(123,47,252,0.15);">
            Masa Depan <span style="color:#7b2ffc;">Bersama AI</span>
          </h2>
          <div style="display:flex;flex-direction:column;gap:24px;">
            <div style="display:flex;align-items:flex-start;gap:20px;background:rgba(255,255,255,0.02);border-radius:14px;padding:22px 28px;border:1px solid rgba(255,255,255,0.06);">
              <div style="width:50px;height:50px;border-radius:12px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-robot" style="font-size:20px;color:#00d4ff;"></i>
              </div>
              <div>
                <span style="font-size:24px;font-weight:700;color:#ffffff;">Robot Teman Bermain</span>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:4px 0 0;">Robot pintar yang bisa diajak ngobrol dan main</p>
              </div>
            </div>
            <div style="display:flex;align-items:flex-start;gap:20px;background:rgba(255,255,255,0.02);border-radius:14px;padding:22px 28px;border:1px solid rgba(255,255,255,0.06);">
              <div style="width:50px;height:50px;border-radius:12px;background:linear-gradient(135deg,rgba(123,47,252,0.2),rgba(123,47,252,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-gamepad" style="font-size:20px;color:#7b2ffc;"></i>
              </div>
              <div>
                <span style="font-size:24px;font-weight:700;color:#ffffff;">Game yang Lebih Seru</span>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:4px 0 0;">Musuh game yang pintar dan petualangan yang tak terduga</p>
              </div>
            </div>
            <div style="display:flex;align-items:flex-start;gap:20px;background:rgba(255,255,255,0.02);border-radius:14px;padding:22px 28px;border:1px solid rgba(255,255,255,0.06);">
              <div style="width:50px;height:50px;border-radius:12px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;flex-shrink:0;">
                <i class="fas fa-laptop-code" style="font-size:20px;color:#00d4ff;"></i>
              </div>
              <div>
                <span style="font-size:24px;font-weight:700;color:#ffffff;">Kamu Bisa Jadi Pembuat AI!</span>
                <p style="font-size:18px;font-weight:400;color:#7a82a0;margin:4px 0 0;">Belajar coding sekarang, buat AI masa depan!</p>
              </div>
            </div>
          </div>
          <div style="margin-top:36px;padding:20px 28px;background:linear-gradient(135deg,rgba(0,212,255,0.08),rgba(123,47,252,0.05));border-radius:14px;border:1px solid rgba(0,212,255,0.12);">
            <p style="font-size:22px;font-weight:500;color:#d0d4f0;margin:0;text-align:center;">
              <i class="fas fa-quote-left" style="color:#00d4ff;margin-right:8px;font-size:16px;"></i>
              AI dibuat oleh manusia. Kamu juga bisa <span style="color:#00d4ff;font-weight:700;">menjadi pembuat AI</span> hebat!
              <i class="fas fa-quote-right" style="color:#00d4ff;margin-left:8px;font-size:16px;"></i>
            </p>
          </div>
        </div>
      </div>
      <div style="position:absolute;bottom:0;left:0;right:0;height:2px;z-index:5;background:linear-gradient(90deg,transparent 0%,rgba(123,47,252,0.3) 20%,rgba(0,212,255,0.3) 50%,rgba(123,47,252,0.3) 80%,transparent 100%);"></div>
    </section>
  </div>

  <!-- SLIDE 8: Ringkasan & Penutup -->
  <div class="slide" id="slide8">
    <section style="width:100%;height:100%;margin:0 auto;overflow:hidden;position:relative;background:linear-gradient(135deg,#0a0a1a 0%,#0d0d2b 40%,#0a0a1a 100%);font-family:'Inter',system-ui,-apple-system,sans-serif;">
      <div style="position:absolute;inset:0;background-image:linear-gradient(rgba(0,212,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,212,255,0.03) 1px,transparent 1px);background-size:60px 60px;z-index:1;"></div>
      <div style="position:absolute;top:-200px;left:50%;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,rgba(0,212,255,0.07) 0%,transparent 70%);z-index:1;transform:translateX(-50%);"></div>
      <div style="position:absolute;bottom:-150px;right:20%;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(123,47,252,0.05) 0%,transparent 70%);z-index:1;"></div>
      <div style="position:relative;z-index:3;width:100%;height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:80px 160px;text-align:center;">
        <div style="position:absolute;z-index:0;font-size:400px;font-weight:900;color:rgba(0,212,255,0.03);top:50%;left:50%;transform:translate(-50%,-50%);pointer-events:none;user-select:none;">?</div>
        <div style="position:relative;z-index:1;margin-bottom:50px;">
          <span style="display:inline-block;font-size:18px;font-weight:500;color:#00d4ff;letter-spacing:4px;text-transform:uppercase;margin-bottom:16px;">RINGKASAN</span>
          <h2 style="font-size:52px;font-weight:800;color:#ffffff;margin:0 0 40px;text-shadow:0 0 30px rgba(0,212,255,0.15);">Yang Kita Pelajari Hari Ini</h2>
          <div style="display:flex;gap:30px;max-width:1100px;margin:0 auto;">
            <div style="flex:1;background:rgba(255,255,255,0.03);border:1px solid rgba(0,212,255,0.12);border-radius:16px;padding:28px 22px;">
              <div style="width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;margin:0 auto 16px;">
                <i class="fas fa-brain" style="font-size:20px;color:#00d4ff;"></i>
              </div>
              <p style="font-size:18px;font-weight:500;color:#c0c4d0;margin:0;line-height:1.5;">AI adalah <span style="color:#00d4ff;font-weight:600;">otak pintar</span> buatan manusia di dalam komputer</p>
            </div>
            <div style="flex:1;background:rgba(255,255,255,0.03);border:1px solid rgba(123,47,252,0.12);border-radius:16px;padding:28px 22px;">
              <div style="width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,rgba(123,47,252,0.2),rgba(123,47,252,0.05));display:flex;align-items:center;justify-content:center;margin:0 auto 16px;">
                <i class="fas fa-database" style="font-size:20px;color:#7b2ffc;"></i>
              </div>
              <p style="font-size:18px;font-weight:500;color:#c0c4d0;margin:0;line-height:1.5;">AI belajar dari <span style="color:#7b2ffc;font-weight:600;">data dan contoh</span> — makin banyak, makin pintar</p>
            </div>
            <div style="flex:1;background:rgba(255,255,255,0.03);border:1px solid rgba(0,212,255,0.12);border-radius:16px;padding:28px 22px;">
              <div style="width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,rgba(0,212,255,0.2),rgba(0,212,255,0.05));display:flex;align-items:center;justify-content:center;margin:0 auto 16px;">
                <i class="fas fa-globe" style="font-size:20px;color:#00d4ff;"></i>
              </div>
              <p style="font-size:18px;font-weight:500;color:#c0c4d0;margin:0;line-height:1.5;">AI sudah ada di <span style="color:#00d4ff;font-weight:600;">sekeliling kita</span> — asisten suara, game, YouTube</p>
            </div>
          </div>
        </div>
        <div style="position:relative;z-index:1;margin-top:20px;">
          <div style="display:flex;align-items:center;justify-content:center;gap:20px;margin-bottom:12px;">
            <div style="width:80px;height:1px;background:linear-gradient(90deg,transparent,rgba(0,212,255,0.3));"></div>
            <span style="font-size:44px;font-weight:800;color:#ffffff;text-shadow:0 0 40px rgba(0,212,255,0.2);">Terima Kasih!</span>
            <div style="width:80px;height:1px;background:linear-gradient(90deg,rgba(0,212,255,0.3),transparent);"></div>
          </div>
          <p style="font-size:24px;font-weight:400;color:#7a82a0;margin:8px 0 0;">
            <i class="fas fa-comment-dots" style="color:#00d4ff;margin-right:8px;"></i>
            Ada pertanyaan? Ayo diskusi!
          </p>
        </div>
        <div style="position:absolute;bottom:50px;left:0;right:0;text-align:center;z-index:1;">
          <p style="font-size:16px;font-weight:400;color:#4a5270;letter-spacing:1px;">
            Petualangan AI &middot; 2026 &middot; Sekolah SD
          </p>
        </div>
      </div>
      <div style="position:absolute;bottom:0;left:0;right:0;height:2px;z-index:5;background:linear-gradient(90deg,transparent 0%,rgba(0,212,255,0.3) 20%,rgba(123,47,252,0.3) 50%,rgba(0,212,255,0.3) 80%,transparent 100%);"></div>
    </section>
  </div>

</div><!-- end slides-container -->

<!-- Navigation -->
<div class="nav-buttons">
  <button class="nav-btn" id="prevBtn" title="Sebelumnya (←)"><i class="fas fa-chevron-left"></i></button>
  <button class="nav-btn" id="nextBtn" title="Selanjutnya (→)"><i class="fas fa-chevron-right"></i></button>
</div>

<div class="slide-indicator" id="slideIndicator"></div>
<div class="keyboard-hint">Gunakan tombol ← → atau klik untuk navigasi</div>

<script>
  (function() {
    const slides = document.querySelectorAll('.slide');
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');
    const indicator = document.getElementById('slideIndicator');
    let currentSlide = 0;
    const totalSlides = slides.length;

    // Create dots
    for (let i = 0; i < totalSlides; i++) {
      const dot = document.createElement('span');
      dot.classList.add('dot');
      if (i === 0) dot.classList.add('active');
      dot.setAttribute('data-index', i);
      dot.title = `Slide ${i + 1}`;
      dot.addEventListener('click', () => goToSlide(i));
      indicator.appendChild(dot);
    }

    function updateSlide() {
      slides.forEach((slide, index) => {
        slide.classList.toggle('active', index === currentSlide);
      });
      const dots = document.querySelectorAll('.dot');
      dots.forEach((dot, index) => {
        dot.classList.toggle('active', index === currentSlide);
      });
    }

    function goToSlide(index) {
      if (index < 0) index = totalSlides - 1;
      if (index >= totalSlides) index = 0;
      currentSlide = index;
      updateSlide();
    }

    function nextSlide() { goToSlide(currentSlide + 1); }
    function prevSlide() { goToSlide(currentSlide - 1); }

    prevBtn.addEventListener('click', prevSlide);
    nextBtn.addEventListener('click', nextSlide);

    // Keyboard navigation
    document.addEventListener('keydown', function(e) {
      if (e.key === 'ArrowRight' || e.key === 'ArrowDown' || e.key === ' ') {
        e.preventDefault();
        nextSlide();
      } else if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
        e.preventDefault();
        prevSlide();
      } else if (e.key === 'Home') {
        e.preventDefault();
        goToSlide(0);
      } else if (e.key === 'End') {
        e.preventDefault();
        goToSlide(totalSlides - 1);
      }
    });

    // Touch swipe support
    let touchStartX = 0;
    let touchEndX = 0;
    document.addEventListener('touchstart', function(e) {
      touchStartX = e.changedTouches[0].screenX;
    }, {passive: true});
    document.addEventListener('touchend', function(e) {
      touchEndX = e.changedTouches[0].screenX;
      handleSwipe();
    }, {passive: true});

    function handleSwipe() {
      const diff = touchStartX - touchEndX;
      if (Math.abs(diff) > 50) {
        if (diff > 0) nextSlide();
        else prevSlide();
      }
    }

    updateSlide();
  })();
</script>

</body>
</html>
