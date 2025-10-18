<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>系统检测</title>
    <style>
        body {
            margin: 0;
            padding: 20px;
            font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
            background: linear-gradient(135deg, #ff6b6b 0%, #000000 100%);
            color: white;
            text-align: center;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        
        .container {
            background: rgba(0, 0, 0, 0.7);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 0 20px rgba(255, 0, 0, 0.5);
            max-width: 90%;
        }
        
        h1 {
            color: #ffd700;
            font-size: 24px;
            margin-bottom: 20px;
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
        }
        
        .warning {
            color: #ff6b6b;
            font-size: 18px;
            margin: 15px 0;
            font-weight: bold;
        }
        
        #micButton {
            background: #ffd700;
            color: black;
            border: none;
            padding: 15px 30px;
            font-size: 18px;
            border-radius: 25px;
            cursor: pointer;
            margin: 20px 0;
            font-weight: bold;
        }
        
        #status {
            margin: 15px 0;
            min-height: 24px;
        }
        
        .small {
            font-size: 12px;
            color: #ccc;
            margin-top: 20px;
        }
        
        .result {
            display: none;
            background: rgba(0, 128, 0, 0.8);
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>⚠️ 系统安全警告 ⚠️</h1>
        <div class="warning">检测到异常操作！设备已锁定</div>
        <p>请大声说出验证口令 <strong>"爸爸"</strong> 以解锁设备</p>
        
        <button id="micButton">🎤 点击开始语音验证</button>
        <div id="status">等待语音输入...</div>
        
        <div class="result" id="resultScreen">
            <h2>🤣 哈哈哈！你刚刚叫了爸爸！</h2>
            <p>上当了吧！这只是个网页小玩笑~</p>
        </div>
        
        <div class="small">仅供娱乐，请确保已授权麦克风权限</div>
    </div>

    <script>
        const micButton = document.getElementById('micButton');
        const statusText = document.getElementById('status');
        const resultScreen = document.getElementById('resultScreen');
        
        // 检查浏览器是否支持语音识别
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        
        if (SpeechRecognition) {
            const recognition = new SpeechRecognition();
            recognition.lang = 'zh-CN';
            recognition.continuous = false;
            
            micButton.addEventListener('click', function() {
                try {
                    recognition.start();
                    statusText.textContent = "正在聆听...请大声说'爸爸'";
                    micButton.textContent = "🎤 正在识别中...";
                    micButton.disabled = true;
                } catch (error) {
                    statusText.textContent = "请允许麦克风权限后重试";
                }
            });
            
            recognition.onresult = function(event) {
                const transcript = event.results[0][0].transcript.toLowerCase();
                statusText.textContent = `识别结果: ${transcript}`;
                
                if (transcript.includes('爸爸')) {
                    setTimeout(function() {
                        resultScreen.style.display = 'block';
                        statusText.textContent = "验证成功！设备已解锁";
                    }, 1000);
                } else {
                    statusText.textContent = "口令错误！请说'爸爸'";
                    micButton.textContent = "🎤 重试";
                    micButton.disabled = false;
                }
            };
            
            recognition.onend = function() {
                micButton.disabled = false;
                micButton.textContent = "🎤 点击开始语音验证";
            };
            
            recognition.onerror = function(event) {
                statusText.textContent = "识别错误，请重试";
                micButton.disabled = false;
                micButton.textContent = "🎤 点击开始语音验证";
            };
        } else {
            statusText.textContent = "您的浏览器不支持语音识别功能";
            micButton.disabled = true;
        }
    </script>
</body>
</html>
