[index.html](https://github.com/user-attachments/files/24791370/index.html)
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Telegram Web App</title>
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
</head>
<body>
    <h2>Salom 👋</h2>
    <p>Bu Telegram Web App test</p>

    <button onclick="sendData()">Botga yubor</button>

    <script>
        const tg = window.Telegram.WebApp;
        tg.expand();

        function sendData() {
            tg.sendData("Web App ishlayapti 🚀");
        }
    </script>
</body>
</html>
