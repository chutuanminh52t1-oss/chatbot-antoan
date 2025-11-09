[chatbot.html.txt](https://github.com/user-attachments/files/23440160/chatbot.html.txt)
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chatbot An Toàn Xưởng May</title>

  <!-- Giao diện cơ bản -->
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #f2f6fa;
      color: #333;
      text-align: center;
    }

    header {
      background-color: #0b57d0;
      color: white;
      padding: 20px 0;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    header h1 {
      margin: 0;
      font-size: 26px;
      letter-spacing: 0.5px;
    }

    main {
      padding: 40px 20px;
    }

    .info-box {
      max-width: 600px;
      margin: 0 auto;
      background: white;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
    }

    .info-box h2 {
      color: #0b57d0;
    }

    .info-box p {
      line-height: 1.6;
    }

    footer {
      background-color: #0b57d0;
      color: white;
      padding: 10px;
      font-size: 14px;
      position: fixed;
      bottom: 0;
      width: 100%;
    }

    df-messenger {
      --df-messenger-bot-message: #f0f4ff;
      --df-messenger-button-titlebar-color: #0b57d0;
      --df-messenger-chat-background-color: #ffffff;
      --df-messenger-font-color: #000000;
      --df-messenger-user-message: #e1ebff;
    }
  </style>
</head>

<body>
  <header>
    <h1>💬 Chatbot An Toàn Xưởng May</h1>
  </header>

  <main>
    <div class="info-box">
      <h2>Xin chào!</h2>
      <p>Chatbot này giúp bạn tìm hiểu các quy tắc an toàn lao động trong xưởng may, 
      cách xử lý tình huống khẩn cấp và hướng dẫn thực hành đúng quy trình.</p>
      <p>Hãy nhấn vào biểu tượng chat ở góc dưới bên phải để bắt đầu nhé 👇</p>
    </div>
  </main>

  <footer>
    © 2025 Chatbot An Toàn Xưởng May - Tạo bởi Dialogflow
  </footer>

  <!-- Chatbot Dialogflow -->
  <df-messenger
    intent="WELCOME"
    chat-title="Chatbot-AnToan-XuongMay"
    agent-id="9bb92d80-6be0-46b3-a4f2-e67260836c29"
    language-code="vi">
  </df-messenger>

  <script src="https://www.gstatic.com/dialogflow-console/fast/messenger/bootstrap.js?v=1"></script>
</body>
</html>
