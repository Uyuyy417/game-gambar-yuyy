<!DOCTYPE html>
<html>
<head>
  <title>Game Menggambar - Bisa di HP</title>
  <style>
    body {
      margin: 0;
      text-align: center;
      font-family: sans-serif;
      background: linear-gradient(to right, #a1c4fd, #c2e9fb);
    }

    h2 {
      margin-top: 20px;
      color: #333;
    }

    .toolbar {
      margin: 10px;
    }

    canvas {
      border: 2px solid #00796b;
      background-color: white;
      border-radius: 8px;
      touch-action: none;
    }

    button, select, input[type="color"] {
      padding: 6px 10px;
      margin: 5px;
      font-size: 16px;
      border-radius: 5px;
      border: none;
      cursor: pointer;
    }

    #saveBtn { background-color: #4caf50; color: white; }
    #clearBtn { background-color: #f44336; color: white; }
    #eraserBtn.active { background-color: #ff9800; color: white; }
  </style>
</head>
<body>
  <h2>🎨 Game Menggambar</h2>
  <div class="toolbar">
    Warna: <input type="color" id="colorPicker" value="#000000">
    Ukuran:
    <select id="brushSize"><option value="2">Kecil</option>
      <option value="5" selected>Sedang</option>
      <option value="10">Besar</option>
    </select>
    <button id="eraserBtn">Penghapus</button>
    <button id="clearBtn" onclick="clearCanvas()">Hapus</button>
    <button id="saveBtn" onclick="saveImage()">Simpan</button>
  </div>
  <canvas id="canvas" width="600" height="400"></canvas>

  <script>
    const canvas = document.getElementById("canvas");
    const ctx = canvas.getContext("2d");
    const colorPicker = document.getElementById("colorPicker");
    const brushSize = document.getElementById("brushSize");
    const eraserBtn = document.getElementById("eraserBtn");

    let drawing = false;
    let erasing = false;

    // Dapatkan posisi sentuhan atau mouse
    function getPos(e) {
      const rect = canvas.getBoundingClientRect();
      if (e.touches) {
        return {
          x: e.touches[0].clientX - rect.left,
          y: e.touches[0].clientY - rect.top
        };
      } else {
        return {
          x: e.clientX - rect.left,
          y: e.clientY - rect.top
        };
      }
    }

    function startDraw(e) {
      drawing = true;
      const pos = getPos(e);
      ctx.beginPath();
      ctx.moveTo(pos.x, pos.y);
    }

    function draw(e) {if (!drawing) return;
      const pos = getPos(e);
      ctx.lineWidth = parseInt(brushSize.value);
      ctx.lineCap = "round";
      ctx.strokeStyle = erasing ? "white" : colorPicker.value;
      ctx.lineTo(pos.x, pos.y);
      ctx.stroke();
      ctx.beginPath();
      ctx.moveTo(pos.x, pos.y);
    }

    function stopDraw() {
      drawing = false;
      ctx.beginPath();
    }

    function clearCanvas() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
    }

    function saveImage() {
      const link = document.createElement("a");
      link.download = "gambar-saya.png";
      link.href = canvas.toDataURL();
      link.click();
    }

    // Event mouse
    canvas.addEventListener("mousedown", startDraw);
    canvas.addEventListener("mousemove", draw);
    canvas.addEventListener("mouseup", stopDraw);
    canvas.addEventListener("mouseout", stopDraw);

    // Event sentuh (untuk HP)
    canvas.addEventListener("touchstart", startDraw);
    canvas.addEventListener("touchmove", draw);
    canvas.addEventListener("touchend", stopDraw);

    // Toggle penghapus
    eraserBtn.addEventListener("click", () => {
      erasing = !erasing;
      eraserBtn.classList.toggle("active");
      eraserBtn.textContent = erasing ? "🎨 Kuas" : "Penghapus";
    });
  </script></body>
</html>
```
