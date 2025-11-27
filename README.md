<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart Password Generator</title>
<style>

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg,#1f2937,#111827);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    color: #fff;
}

.container {
    width: 420px;
    background: rgba(255,255,255,0.06);
    backdrop-filter: blur(15px);
    border-radius: 25px;
    padding: 25px;
    box-shadow: 0 25px 60px rgba(0,0,0,0.4);
}

h1 {
    text-align: center;
    margin-bottom: 20px;
}

.password-box {
    background: #0f172a;
    padding: 15px;
    border-radius: 15px;
    font-size: 18px;
    word-break: break-all;
    text-align: center;
    margin-bottom: 15px;
}

.settings {
    margin: 15px 0;
}

.settings label {
    display: block;
    margin-bottom: 8px;
}

input[type="range"] {
    width: 100%;
}

.buttons {
    display: flex;
    gap: 10px;
    margin-top: 15px;
}

button {
    flex: 1;
    background: #22c55e;
    border: none;
    border-radius: 12px;
    padding: 12px;
    cursor: pointer;
    font-weight: bold;
    transition: 0.3s;
}

button:hover {
    background: #16a34a;
}

.copy-btn {
    background: #38bdf8;
}

.copy-btn:hover {
    background: #0284c7;
}

</style>
</head>
<body>

<div class="container">
    <h1>🔐 Password Generator</h1>

    <div class="password-box" id="passwordDisplay">
        Click Generate
    </div>

    <div class="settings">
        <label>Password Length: <span id="lengthValue">12</span></label>
        <input type="range" min="6" max="30" value="12" id="lengthRange">
    </div>

    <div class="buttons">
        <button onclick="generatePassword()">Generate</button>
        <button class="copy-btn" onclick="copyPassword()">Copy</button>
    </div>
</div>

<script>

const display = document.getElementById("passwordDisplay");
const range = document.getElementById("lengthRange");
const lengthValue = document.getElementById("lengthValue");

range.oninput = () => {
    lengthValue.textContent = range.value;
};

function generatePassword() {
    const length = range.value;
    const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*()_+{}[]<>?";
    let password = "";

    for(let i = 0; i < length; i++){
        const randomIndex = Math.floor(Math.random() * chars.length);
        password += chars[randomIndex];
    }

    display.textContent = password;
}

function copyPassword() {
    if(display.textContent === "Click Generate") return;
    navigator.clipboard.writeText(display.textContent);
    display.textContent = "Password copied!";
}

</script>

</body>
</html>
