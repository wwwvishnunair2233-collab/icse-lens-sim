<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ICSE Class 10 Physics: Lens Ray Diagram Simulation</title>
  <style>
    :root {
      --bg: #f4f7fb;
      --card: #ffffff;
      --primary: #1d4ed8;
      --accent: #e11d48;
      --text: #1e293b;
      --muted: #64748b;
      --border: #cbd5e1;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0;
      padding: 16px;
      background: var(--bg);
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .container {
      width: 100%;
      max-width: 960px;
      background: var(--card);
      border-radius: 12px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
      padding: 20px;
    }
    h1 {
      margin: 0 0 6px;
      font-size: 1.35rem;
      color: var(--primary);
    }
    p.subtitle {
      margin: 0 0 16px;
      font-size: 0.9rem;
      color: var(--muted);
    }
    .canvas-wrapper {
      width: 100%;
      overflow-x: auto;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #ffffff;
    }
    canvas {
      display: block;
      width: 100%;
      height: auto;
      cursor: ew-resize;
      touch-action: none;
    }
    .controls {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
      margin-top: 16px;
      padding: 14px;
      background: #f8fafc;
      border-radius: 8px;
      border: 1px solid var(--border);
    }
    .control-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    label {
      font-size: 0.85rem;
      font-weight: 600;
      display: flex;
      justify-content: space-between;
    }
    select, input[type="range"] {
      width: 100%;
      cursor: pointer;
    }
    select {
      padding: 6px 8px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: #fff;
      font-size: 0.9rem;
    }
    .checkbox-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-top: 4px;
      font-size: 0.85rem;
      font-weight: 600;
    }
    .readout {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 10px;
      margin-top: 16px;
    }
    .stat-card {
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 8px;
      padding: 10px 12px;
    }
    .stat-title {
      font-size: 0.75rem;
      text-transform: uppercase;
      color: var(--muted);
      font-weight: 700;
    }
    .stat-value {
      font-size: 0.98rem;
      font-weight: 700;
      color: var(--text);
      margin-top: 3px;
    }
    .legend {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      margin-top: 12px;
      font-size: 0.82rem;
      color: var(--muted);
    }
    .legend span {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .dot {
      width: 12px;
      height: 12px;
      border-radius: 2px;
      display: inline-block;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>ICSE Class 10 Physics — Lens Ray Diagram Simulation</h1>
    <p class="subtitle">Drag the blue object arrow left/right on the principal axis or use the sliders below (New Cartesian Sign Convention).</p>

    <div class="canvas-wrapper">
      <canvas id="simCanvas" width="900" height="420"></canvas>
    </div>

    <div class="legend">
      <span><i class="dot" style="background:#2563eb;"></i> Object (AB)</span>
      <span><i class="dot" style="background:#e11d48;"></i> Real Image (A'B')</span>
      <span><i class="dot" style="background:#9333ea;"></i> Virtual Image (A'B')</span>
      <span><i class="dot" style="background:#f59e0b;"></i> Incident / Refracted Rays</span>
    </div>

    <div class="controls">
      <div class="control-group">
        <label for="lensType">Lens Type</label>
        <select id="lensType">
          <option value="convex" selected>Convex Lens (Converging)</option>
          <option value="concave">Concave Lens (Diverging)</option>
        </select>
        <div class="checkbox-row">
          <input type="checkbox" id="coverHalf" />
          <label for="coverHalf" style="margin:0; cursor:pointer;">Cover lower half of lens</label>
        </div>
      </div>

      <div class="control-group">
        <label>Object Distance (u): <span id="uVal">-20.0 cm</span></label>
        <input type="range" id="uSlider" min="-40" max="-3" step="0.5" value="-20" />
      </div>

      <div class="control-group">
        <label>Focal Length (|f|): <span id="fVal">+10.0 cm</span></label>
        <input type="range" id="fSlider" min="6" max="16" step="0.5" value="10" />
      </div>

      <div class="control-group">
        <label>Object Height (hₒ): <span id="hVal">5.0 cm</span></label>
        <input type="range" id="hSlider" min="2" max="8" step="0.5" value="5" />
      </div>
    </div>

    <div class="readout">
      <div class="stat-card">
        <div class="stat-title">Image Distance (v)</div>
        <div class="stat-value" id="vOut">+20.0 cm</div>
      </div>
      <div class="stat-card">
        <div class="stat-title">Magnification (m = v/u)</div>
        <div class="stat-value" id="mOut">-1.00×</div>
      </div>
      <div class="stat-card">
        <div class="stat-title">Nature of Image</div>
        <div class="stat-value" id="natureOut">Real & Inverted</div>
      </div>
      <div class="stat-card">
        <div class="stat-title">Relative Size & Position</div>
        <div class="stat-value" id="posOut">Same size, at 2F₂</div>
      </div>
    </div>
  </div>

  <script>
    const canvas = document.getElementById("simCanvas");
    const ctx = canvas.getContext("2d");

    const lensTypeEl = document.getElementById("lensType");
    const coverHalfEl = document.getElementById("coverHalf");
    const uSlider = document.getElementById("uSlider");
    const fSlider = document.getElementById("fSlider");
    const hSlider = document.getElementById("hSlider");

    const uVal = document.getElementById("uVal");
    const fVal = document.getElementById("fVal");
    const hVal = document.getElementById("hVal");
    const vOut = document.getElementById("vOut");
    const mOut = document.getElementById("mOut");
    const natureOut = document.getElementById("natureOut");
    const posOut = document.getElementById("posOut");

    const cx = canvas.width / 2;
    const cy = canvas.height / 2;
    const scale = 10; // 1 cm = 10 pixels
    let isDragging = false;

    function drawArrow(x1, y1, x2, y2, color, width = 3, dashed = false, alpha = 1) {
      ctx.save();
      ctx.globalAlpha = alpha;
      ctx.strokeStyle = color;
      ctx.fillStyle = color;
      ctx.lineWidth = width;
      if (dashed) ctx.setLineDash([6, 5]);

      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.stroke();

      const angle = Math.atan2(y2 - y1, x2 - x1);
      const headLen = 10;
      ctx.setLineDash([]);
      ctx.beginPath();
      ctx.moveTo(x2, y2);
      ctx.lineTo(x2 - headLen * Math.cos(angle - Math.PI / 6), y2 - headLen * Math.sin(angle - Math.PI / 6));
      ctx.lineTo(x2 - headLen * Math.cos(angle + Math.PI / 6), y2 - headLen * Math.sin(angle + Math.PI / 6));
      ctx.closePath();
      ctx.fill();
      ctx.restore();
    }

    function drawRaySegment(x1, y1, x2, y2, color, dashed = false, withArrow = true) {
      ctx.save();
      ctx.strokeStyle = color;
      ctx.fillStyle = color;
      ctx.lineWidth = 2;
      if (dashed) ctx.setLineDash([6, 5]);
      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.lineTo(x2, y2);
      ctx.stroke();

      if (withArrow && !dashed) {
        const mx = (x1 + x2) / 2;
        const my = (y1 + y2) / 2;
        const angle = Math.atan2(y2 - y1, x2 - x1);
        ctx.beginPath();
        ctx.moveTo(mx, my);
        ctx.lineTo(mx - 8 * Math.cos(angle - Math.PI / 6), my - 8 * Math.sin(angle - Math.PI / 6));
        ctx.lineTo(mx - 8 * Math.cos(angle + Math.PI / 6), my - 8 * Math.sin(angle + Math.PI / 6));
        ctx.closePath();
        ctx.fill();
      }
      ctx.restore();
    }

    function drawLens(type, covered) {
      const lensH = 150;
      ctx.save();
      ctx.fillStyle = "rgba(186, 230, 253, 0.45)";
      ctx.strokeStyle = "#0284c7";
      ctx.lineWidth = 2.5;

      ctx.beginPath();
      if (type === "convex") {
        ctx.moveTo(cx, cy - lensH);
        ctx.quadraticCurveTo(cx + 28, cy, cx, cy + lensH);
        ctx.quadraticCurveTo(cx - 28, cy, cx, cy - lensH);
      } else {
        ctx.moveTo(cx - 16, cy - lensH);
        ctx.lineTo(cx + 16, cy - lensH);
        ctx.quadraticCurveTo(cx + 4, cy, cx + 16, cy + lensH);
        ctx.lineTo(cx - 16, cy + lensH);
        ctx.quadraticCurveTo(cx - 4, cy, cx - 16, cy - lensH);
      }
      ctx.fill();
      ctx.stroke();

      // Optical center vertical dashed line
      ctx.setLineDash([4, 4]);
      ctx.strokeStyle = "#94a3b8";
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.moveTo(cx, cy - lensH - 15);
      ctx.lineTo(cx, cy + lensH + 15);
      ctx.stroke();
      ctx.setLineDash([]);

      // Opaque screen if lower half is covered
      if (covered) {
        ctx.fillStyle = "#334155";
        ctx.fillRect(cx - 20, cy, 40, lensH + 5);
        ctx.fillStyle = "#ffffff";
        ctx.font = "bold 11px sans-serif";
        ctx.fillText("COVERED", cx - 26, cy + 75);
      }
      ctx.restore();
    }

    function drawAxisAndPoints(fAbs) {
      // Principal axis
      ctx.save();
      ctx.strokeStyle = "#475569";
      ctx.lineWidth = 1.5;
      ctx.beginPath();
      ctx.moveTo(20, cy);
      ctx.lineTo(canvas.width - 20, cy);
      ctx.stroke();

      const pts = [
        { label: "2F₁", x: cx - 2 * fAbs * scale },
        { label: "F₁", x: cx - fAbs * scale },
        { label: "O", x: cx },
        { label: "F₂", x: cx + fAbs * scale },
        { label: "2F₂", x: cx + 2 * fAbs * scale }
      ];

      ctx.fillStyle = "#0f172a";
      ctx.font = "bold 13px sans-serif";
      pts.forEach(p => {
        ctx.beginPath();
        ctx.arc(p.x, cy, 3.5, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillText(p.label, p.x - (p.label.length * 3.5), cy + 20);
      });
      ctx.restore();
    }

    function update() {
      const type = lensTypeEl.value;
      const covered = coverHalfEl.checked;
      const u = parseFloat(uSlider.value);
      const fAbs = parseFloat(fSlider.value);
      const f = type === "convex" ? fAbs : -fAbs;
      const ho = parseFloat(hSlider.value);

      uVal.textContent = `${u.toFixed(1)} cm`;
      fVal.textContent = `${f > 0 ? "+" : ""}${f.toFixed(1)} cm`;
      hVal.textContent = `${ho.toFixed(1)} cm`;

      ctx.clearRect(0, 0, canvas.width, canvas.height);
      drawAxisAndPoints(fAbs);
      drawLens(type, covered);

      // Object coordinates
      const xo = cx + u * scale;
      const yo = cy - ho * scale;
      drawArrow(xo, cy, xo, yo, "#2563eb", 3.5);
      ctx.fillStyle = "#1d4ed8";
      ctx.font = "bold 13px sans-serif";
      ctx.fillText("B", xo - 4, yo - 8);
      ctx.fillText("A", xo - 4, cy + 16);

      // Lens formula: 1/v - 1/u = 1/f  =>  v = (u * f) / (u + f)
      const denom = u + f;
      const isAtFocus = Math.abs(denom) < 0.05;

      // Ray 1: Parallel to principal axis (hits top half of lens, so passes even if lower half covered)
      drawRaySegment(xo, yo, cx, yo, "#f59e0b");

      if (type === "convex") {
        const f2x = cx + fAbs * scale;
        const slope1 = (cy - yo) / (f2x - cx);
        const endX1 = canvas.width - 10;
        const endY1 = yo + slope1 * (endX1 - cx);
        drawRaySegment(cx, yo, endX1, endY1, "#f59e0b");

        if (u > -fAbs) {
          // Virtual backward extension
          drawRaySegment(cx, yo, 10, yo + slope1 * (10 - cx), "#f59e0b", true, false);
        }
      } else {
        // Concave lens: diverges as if from left focus (cx - fAbs*scale, cy)
        const fLeftX = cx - fAbs * scale;
        const slope1 = (yo - cy) / (cx - fLeftX);
        const endX1 = canvas.width - 10;
        const endY1 = yo + slope1 * (endX1 - cx);
        drawRaySegment(cx, yo, endX1, endY1, "#f59e0b");
        drawRaySegment(cx, yo, fLeftX, cy, "#f59e0b", true, false);
      }

      // Ray 2: Through optical center O
      const slope2 = (cy - yo) / (cx - xo);
      const endX2 = canvas.width - 10;
      const endY2 = cy + slope2 * (endX2 - cx);
      drawRaySegment(xo, yo, cx, cy, "#10b981");
      drawRaySegment(cx, cy, endX2, endY2, "#10b981");

      if (isAtFocus) {
        vOut.textContent = "∞ (Infinity)";
        mOut.textContent = "∞ (Highly Magnified)";
        natureOut.textContent = "Real & Inverted";
        posOut.textContent = "At Infinity (Parallel rays)";
        return;
      }

      const v = (u * f) / denom;
      const m = v / u;
      const hi = m * ho;
      const xi = cx + v * scale;
      const yi = cy - hi * scale;

      // Virtual ray backward extension for Ray 2 if v < 0
      if (v < 0) {
        drawRaySegment(xo, yo, xi, yi, "#10b981", true, false);
      }

      // Draw Image
      const isReal = v > 0;
      const imgColor = isReal ? "#e11d48" : "#9333ea";
      const imgAlpha = covered ? 0.45 : 1.0; // Intensity drops to 50% when half covered!

      if (xi >= 10 && xi <= canvas.width - 10) {
        drawArrow(xi, cy, xi, yi, imgColor, 3.5, !isReal, imgAlpha);
        ctx.fillStyle = imgColor;
        ctx.font = "bold 13px sans-serif";
        ctx.fillText("B'", xi - 5, hi >= 0 ? yi - 8 : yi + 16);
        ctx.fillText("A'", xi - 5, hi >= 0 ? cy + 16 : cy - 8);
      }

      // Update ICSE Readouts
      vOut.textContent = `${v > 0 ? "+" : ""}${v.toFixed(1)} cm`;
      mOut.textContent = `${m > 0 ? "+" : ""}${m.toFixed(2)}×`;
      natureOut.textContent = isReal ? "Real & Inverted" : "Virtual & Upright";

      const absM = Math.abs(m);
      let sizeStr = "Same size";
      if (absM > 1.03) sizeStr = "Magnified";
      else if (absM < 0.97) sizeStr = "Diminished";

      let posStr = "";
      if (type === "concave") {
        posStr = "Between O and F₁";
      } else if (u < -2 * fAbs - 0.3) {
        posStr = "Between F₂ and 2F₂";
      } else if (Math.abs(u + 2 * fAbs) <= 0.3) {
        posStr = "At 2F₂";
      } else if (u < -fAbs) {
        posStr = "Beyond 2F₂";
      } else {
        posStr = "Same side as object";
      }
      posOut.textContent = `${sizeStr}, ${posStr}`;
    }

    // Mouse & Touch dragging for the object
    function handlePointer(clientX) {
      const rect = canvas.getBoundingClientRect();
      const scaleX = canvas.width / rect.width;
      const canvasX = (clientX - rect.left) * scaleX;
      let newU = (canvasX - cx) / scale;
      newU = Math.max(-40, Math.min(-3, Math.round(newU * 2) / 2));
      uSlider.value = newU;
      update();
    }

    canvas.addEventListener("mousedown", (e) => { isDragging = true; handlePointer(e.clientX); });
    window.addEventListener("mousemove", (e) => { if (isDragging) handlePointer(e.clientX); });
    window.addEventListener("mouseup", () => { isDragging = false; });

    canvas.addEventListener("touchstart", (e) => { isDragging = true; handlePointer(e.touches[0].clientX); });
    window.addEventListener("touchmove", (e) => { if (isDragging) handlePointer(e.touches[0].clientX); });
    window.addEventListener("touchend", () => { isDragging = false; });

    [lensTypeEl, coverHalfEl, uSlider, fSlider, hSlider].forEach(el => {
      el.addEventListener("input", update);
    });

    update();
  </script>
</body>
</html>
