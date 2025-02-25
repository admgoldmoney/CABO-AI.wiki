<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bot for earning in the crypto world automatically - Crypto Prices</title>
    <style>
        body {
            background: url('images/background.png') no-repeat center center fixed;
            background-size: cover;
            font-family: Arial, sans-serif;
            color: #fdfdfd;
        }
        .container {
            text-align: center;
            padding: 100px 20px;
        }
        h1 {
            font-size: 4em;
            color: #1a1d1a;
            text-shadow: 0 0 10px #42456b;
        }

        /* Centered Box with Buttons */
        .button-container {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 50px;
        }

        .button-container .btn {
            background: #0d0e0d;
            padding: 20px;
            font-size: 1.2em;
            border-radius: 10px;
            color: #fff;
            text-decoration: none;
            width: 150px;
            text-align: center;
        }

        .button-container .btn:hover {
            background: #00cc00;
        }

        /* Coming Soon Text */
        .coming-soon {
            color: #ff6347;
            font-size: 1.5em;
            font-weight: bold;
            margin-top: 20px;
        }

        /* Price Block */
        .crypto-card {
            background: rgba(0, 0, 0, 0.7);
            padding: 20px;
            border-radius: 10px;
            display: inline-block;
            margin: 20px;
            width: 300px;
            margin-top: 50px;
        }
        .crypto-card h2 {
            color: #00ffff;
        }

        .buy-button {
            display: block;
            background: #ff00ff;
            color: #fff;
            padding: 10px;
            border: none;
            border-radius: 5px;
            text-decoration: none;
            margin-top: 10px;
        }
        .buy-button:hover {
            background: #ff0099;
        }

        /* CMD Style */
        .console {
            background-color: #000;
            color: #00ff00;
            font-family: 'Courier New', monospace;
            padding: 20px;
            width: 80%;
            margin: 50px auto;
            border-radius: 10px;
            text-align: left;
            font-size: 16px;
            height: 300px;
            overflow-y: auto;
            position: relative;
        }

        .console::after {
            content: '|';
            position: absolute;
            bottom: 20px;
            right: 10px;
            color: #00ff00;
            animation: blink-caret 0.7s step-end infinite;
        }

        @keyframes blink-caret {
            50% {
                opacity: 0;
            }
        }

        .line {
            margin: 0;
        }

        .input-line {
            color: #ff00ff;
        }

        /* Footer Links */
        footer {
            margin-top: 50px;
            text-align: center;
        }

        footer a {
            color: #00ff00;
            margin: 10px;
            text-decoration: none;
        }

        footer a:hover {
            color: #ff00ff;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>CUBO BOT works, you relax.</h1>

        <!-- Button Container -->
        <div class="button-container">
            <a href="https://example.com/ArbitrajeBOT" class="btn">ArbitrajeBOT</a>
            <a href="https://example.com/SniperBOT" class="btn">SniperBOT</a>
            <a href="https://example.com/AIRDROPSBOT" class="btn">AIRDROPSBOT</a>
        </div>

        <!-- Coming Soon Text -->
        <div class="coming-soon">
            launchpad Coming Soon...
        </div>

        <!-- Price Block -->
        <div class="crypto-card">
            <h2>CABO AI BOT</h2>
            <p>Price: <span id="coin-price">Loading...</span></p>
            <a href="#" class="buy-button">Buy</a>
        </div>

    </div>

    <!-- Console -->
    <div class="console" id="console">
        <div class="line">C:\> <span class="input-line">python bot.py</span></div>
        <div class="line">Starting bot...</div>
        <div class="line">Fetching data...</div>
    </div>

    <!-- Footer Links -->
    <footer>
        <a href="https://x.com" target="_blank">X.com</a>
        <a href="https://youtube.com" target="_blank">YouTube</a>
        <a href="https://github.com" target="_blank">GitHub</a>
    </footer>

    <script>
        // Fetch the price of Bitcoin from CoinGecko API
        async function fetchPrice() {
            try {
                const response = await fetch('https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd');
                const data = await response.json();
                const price = data.bitcoin.usd;
                document.getElementById('coin-price').textContent = `$${price}`;
            } catch (error) {
                console.error('Error fetching data:', error);
                document.getElementById('coin-price').textContent = 'Failed to load price';
            }
        }

        // Fetch the price when the page loads
        window.onload = fetchPrice;

        // Simulating command line output
        const consoleOutput = document.getElementById('console');
        const lines = [
            "Fetching balance from Binance...",
            "Fetching balance from Bybit (V5 API)...",
            "[Bybit] URL: https://api.bybit.com/v5/account/wallet-balance?accountType=SPOT&coin=USDT&timestamp=55515115",
            "[Bybit] Request headers sent...",
            "[Bybit] Request response received: error sign!",
            "Fetching balance from Bitget...",
            "[Bitget] Request to API successful!",
            "[Bitget] Price update: SOL: 138.73, XRP: 2.203, ADA: 0.6535"
        ];

        let lineIndex = 0;
        let charIndex = 0;

        function typeLine() {
            if (lineIndex < lines.length) {
                let currentLine = lines[lineIndex];
                let currentChar = currentLine[charIndex];

                if (charIndex < currentLine.length) {
                    consoleOutput.innerHTML += currentChar;
                    charIndex++;
                    setTimeout(typeLine, 100);
                } else {
                    lineIndex++;
                    charIndex = 0;
                    consoleOutput.innerHTML += "<br />";
                    setTimeout(typeLine, 500);  // Pause between lines
                }
            }
        }

        // Start animation on page load
        window.onload = () => {
            setTimeout(typeLine, 1000);
        };
    </script>
</body>
</html>
