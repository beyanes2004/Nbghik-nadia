
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Nourhane 🖤</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #080607;
    color: #f5eeee;
    font-family: Georgia, serif;
    text-align: center;
    min-height: 100vh;
    overflow-x: hidden;
}

.container {
    padding: 65px 22px;
    max-width: 650px;
    margin: auto;
}

.heart {
    color: #a00028;
    font-size: 55px;
    animation: beat 1.5s infinite;
}

@keyframes beat {
    50% { transform: scale(1.2); }
}

h1 {
    font-size: 38px;
    color: #c02b49;
    margin: 25px 0;
    letter-spacing: 2px;
}

.subtitle {
    color: #a99a9e;
    font-style: italic;
    margin-bottom: 40px;
}

.message {
    background: linear-gradient(145deg, #180b10, #10090c);
    border: 1px solid #57202e;
    border-radius: 18px;
    padding: 30px 23px;
    line-height: 2;
    font-size: 18px;
    box-shadow: 0 0 30px #39081744;
}

.message span {
    color: #d64c69;
}

.divider {
    color: #8e263f;
    margin: 35px 0;
    font-size: 24px;
}

button {
    background: #6e1029;
    color: white;
    border: 1px solid #b52b4c;
    padding: 15px 30px;
    border-radius: 30px;
    font-size: 16px;
    cursor: pointer;
    margin-top: 30px;
}

button:hover {
    background: #a21c3c;
}

#secret {
    display: none;
    margin-top: 30px;
    color: #d65a73;
    font-size: 21px;
    line-height: 1.8;
    animation: appear 1s;
}

@keyframes appear {
    from { opacity: 0; transform: translateY(15px); }
    to { opacity: 1; transform: translateY(0); }
}

.note {
    margin-top: 70px;
    padding: 25px 15px;
    border-top: 1px solid #57202e;
    color: #bd526a;
    font-style: italic;
    font-size: 19px;
}

footer {
    color: #65545a;
    font-size: 12px;
    margin-top: 35px;
}
</style>
</head>

<body>

<div class="container">

    <div class="heart">♥</div>

    <h1>Hey Mama Nourhane</h1>

    <p class="subtitle">
        A little something just for you...
    </p>

    <div class="message">
        Hey Mama Nourhane 🖤

        <br><br>

        I just wrote this to appreciate how good
        your treatment is to me.

        <br><br>

        Malgre ntl9l9 mrat bsh normal 😭

        <br><br>

        I love u, and ur so fine, ur hot,
        ur pretty... like seriously.

        <br><br>

        I just wanted you to know how much
        I appreciate you and the way you treat me.

        <br><br>

        <span>You really mean a lot to me. 🥀</span>
    </div>

    <div class="divider">─── ♥ ───</div>

    <p style="color:#a99a9e;">
        There's something else I wanna tell you...
    </p>

    <button onclick="showSecret()">
        Open your little surprise 🖤
    </button>

    <div id="secret">
        I love you more than you think, Mama. ❤️
        <br>
        Never forget that.
    </div>

    <div class="note">
        Nice ass btw 🤤💗
        <br>
        I mean lips 😭
    </div>

    <footer>
        Made with love, just for Nourhane 🖤
    </footer>

</div>

<script>
function showSecret() {
    document.getElementById("secret").style.display = "block";
}
</script>

</body>
</html>
