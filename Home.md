<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>🔐 Dự đoán Tài/Xỉu - Có Key</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
      color: white;
      text-align: center;
      padding: 50px;
    }
    .container {
      background: rgba(255, 255, 255, 0.1);
      border-radius: 20px;
      padding: 30px;
      max-width: 400px;
      margin: auto;
      box-shadow: 0 0 15px rgba(0,0,0,0.3);
    }
    input {
      width: 80%;
      padding: 10px;
      font-size: 16px;
      border-radius: 10px;
      border: none;
      text-align: center;
      margin-bottom: 10px;
    }
    button {
      margin-top: 10px;
      background: #00C853;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 10px;
      font-size: 16px;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover { background: #009624; }
    .result {
      margin-top: 25px;
      font-size: 18px;
      line-height: 1.6;
    }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div class="container" id="loginSection">
    <h2>🔐 NHẬP KEY KÍCH HOẠT</h2>
    <p>Vui lòng nhập key để mở khóa Bot Dự Đoán.</p>
    <input type="text" id="keyInput" placeholder="Nhập key tại đây..." />
    <br />
    <button onclick="checkKey()">✅ Xác nhận</button>
    <div id="keyMessage"></div>
  </div>

  <div class="container hidden" id="mainSection">
    <h2>🤖 BOT DỰ ĐOÁN TÀI / XỈU</h2>
    <p>Nhập chuỗi gồm 5 ký tự (T hoặc X). Ví dụ: <b>TXTXT</b></p>
    <input type="text" id="historyInput" maxlength="5" placeholder="Nhập TXTXT..." />
    <br />
    <button onclick="duDoan()">🔮 Dự đoán</button>
    <div class="result" id="result"></div>
  </div>

  <script>
    const validKey = "tatvy2605";

    function checkKey() {
      const userKey = document.getElementById("keyInput").value.trim();
      const msg = document.getElementById("keyMessage");
      if (userKey === validKey) {
        msg.innerHTML = "✅ Key hợp lệ! Đang mở khóa...";
        setTimeout(() => {
          document.getElementById("loginSection").classList.add("hidden");
          document.getElementById("mainSection").classList.remove("hidden");
        }, 1000);
      } else {
        msg.innerHTML = "❌ Key không đúng kìa thằng ngu. Vui lòng thử lại.";
      }
    }

    function convertHistory(inputStr) {
      const mapping = { "T": "Tài", "X": "Xỉu" };
      const result = [];
      for (let char of inputStr.toUpperCase()) {
        if (mapping[char]) result.push(mapping[char]);
        else return [];
      }
      return result;
    }

    function analyzeAndPredict(history) {
      if (history.length !== 5) return ["Không đủ dữ liệu", 50];

      const patterns = {
        "bệt": h => h.filter(x => x === h[h.length - 1]).length >= 3,
        "đảo_1_1": h => h.slice(0, 4).every((_, i) => h[i] !== h[i + 1]),
        "kép_2_2": h => JSON.stringify(h.slice(0, 2)) === JSON.stringify(h.slice(2)) && (h[0] === "Tài" || h[0] === "Xỉu"),
        "1_2_3": h => JSON.stringify(h.slice(0, 1)) === JSON.stringify(h.slice(1, 3)) && JSON.stringify(h.slice(3)) === JSON.stringify([h[1], h[1]]),
        "3_3": h => h.slice(0, 3).every(x => x === h[0]) && h.slice(3).every(x => x === h[3]),
        "inverse_pattern": h => h.filter(x => x === "Tài").length >= 4 && h[h.length - 1] === "Xỉu",
      };

      let predictions = { "Tài": 0, "Xỉu": 0 };

      for (let [name, rule] of Object.entries(patterns)) {
        if (rule(history)) {
          if (name === "bệt") predictions[history[4]] += 3;
          else if (name === "đảo_1_1") predictions[history[4] === "Xỉu" ? "Tài" : "Xỉu"] += 3;
          else if (name === "kép_2_2") predictions[history[4] === "Xỉu" ? "Tài" : "Xỉu"] += 2;
          else if (name === "1_2_3") predictions[history[4]] += 2;
          else if (name === "3_3") predictions[history[4] === "Xỉu" ? "Tài" : "Xỉu"] += 2;
          else if (name === "inverse_pattern") predictions[history[4] === "Tài" ? "Xỉu" : "Tài"] += 4;
        }
      }

      const total = predictions["Tài"] + predictions["Xỉu"];
      if (total === 0) {
        const counts = {
          "Tài": history.filter(x => x === "Tài").length,
          "Xỉu": history.filter(x => x === "Xỉu").length
        };
        if (counts["Tài"] > counts["Xỉu"]) return ["Tài", 60];
        else if (counts["Tài"] < counts["Xỉu"]) return ["Xỉu", 60];
        else return [" Tài", 50];
      }

      const taiPerc = (predictions["Tài"] / total) * 100;
      const xiuPerc = (predictions["Xỉu"] / total) * 100;
      return taiPerc > xiuPerc ? ["Tài", taiPerc] : ["Xỉu", xiuPerc];
    }

    async function duDoan() {
      const inputStr = document.getElementById("historyInput").value.trim().toUpperCase();
      const resultDiv = document.getElementById("result");

      const history = convertHistory(inputStr);
      if (history.length !== 5) {
        resultDiv.innerHTML = "❗ Chuỗi phải gồm 5 ký tự hợp lệ (T hoặc X).";
        return;
      }

      resultDiv.innerHTML = "🔍 Đang phân tích dữ liệu... (vui lòng chờ 5 giây)";
      await new Promise(res => setTimeout(res, 5000));

      const [prediction, confidence] = analyzeAndPredict(history);
      resultDiv.innerHTML = `
        🎯 <b>Dự đoán:</b> ${prediction}<br>
        📊 <b>Xác suất:</b> ${confidence.toFixed(2)}%
      `;
    }
  </script>
</body>