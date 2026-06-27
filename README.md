<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FLZZUE INSTALLER</title>

<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;600&display=swap" rel="stylesheet">

<script async src="https://www.googletagmanager.com/gtag/js?id=G-WL1CSEV20E"></script>
<script>
window.dataLayer = window.dataLayer || [];
function gtag(){dataLayer.push(arguments);}
gtag('js', new Date());

gtag('config', 'G-WL1CSEV20E');
</script>

<style>

body{
    margin:0;
    min-height:100vh;
    background:
        radial-gradient(circle at 20% 20%, #111 0%, #000 40%, #000 100%),
        radial-gradient(circle at 80% 80%, #0a0a0a 0%, #000 60%);
    font-family:'Oswald',sans-serif;
    color:white;
    display:flex;
    justify-content:center;
}

.container{
    width:100%;
    max-width:900px;
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:20px;
    padding:30px 0;
}

.title{
    color:#1e90ff;
    font-size:55px;
    font-weight:600;
    text-align:center;
    text-shadow:
        0 0 5px #1e90ff,
        0 0 10px #1e90ff,
        0 0 20px #1e90ff,
        0 0 40px #1e90ff;
}

.cmd{
    width:700px;
    background:#000;
    border:1px solid #1e90ff;
    padding:20px;
    text-align:left;
    font-family:Consolas,monospace;
    color:#00ffcc;
    box-shadow:
        0 0 10px #1e90ff,
        0 0 20px #1e90ff;
}

.cmd-title{
    color:#1e90ff;
    margin-bottom:10px;
    text-shadow:0 0 10px #1e90ff;
}

.line{
    margin:4px 0;
}

.status{
    color:#ffcc00;
    text-shadow:0 0 10px #ffcc00;
}

.soon{
    color:#ff4444;
    text-shadow:0 0 10px #ff4444;
    font-weight:bold;
}

.btn{
    margin-top:10px;
    padding:10px 25px;
    font-size:14px;
    font-family:'Oswald',sans-serif;
    color:#1e90ff;
    background:transparent;
    border:2px solid #1e90ff;
    border-radius:8px;
    cursor:pointer;
    box-shadow:0 0 8px #1e90ff;
    transition:.2s;
}

.btn:hover{
    background:#1e90ff;
    color:#000;
    box-shadow:0 0 20px #1e90ff;
}

.btn:disabled{
    opacity:.5;
    cursor:not-allowed;
}

.footer{
    margin-top:10px;
    font-size:12px;
    color:#1e90ff;
    text-align:center;
    opacity:.7;
    text-shadow:0 0 10px #1e90ff;
}

</style>

</head>

<body>

<div class="container">

```
<div class="title">
    FLZZUE.COM<br>
    GAME AND SOFTWARE
</div>

<style>
body{
    margin:0;
    min-height:100vh;
    background:
        radial-gradient(circle at 20% 20%, #111 0%, #000 40%, #000 100%),
        radial-gradient(circle at 80% 80%, #0a0a0a 0%, #000 60%);
    font-family:'Oswald',sans-serif;
    color:white;
    display:flex;
    justify-content:center;
}

.container{
    width:100%;
    max-width:900px;
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:20px;
    padding:30px 0;
}

.title{
    color:#1e90ff;
    font-size:55px;
    font-weight:600;
    text-align:center;
    text-shadow:0 0 5px #1e90ff,0 0 10px #1e90ff,0 0 20px #1e90ff;
}

/* SEARCH */
.search-box{
    width:700px;
    padding:12px;
    border:2px solid #1e90ff;
    background:black;
    color:#00ffcc;
    outline:none;
    border-radius:10px;
    box-shadow:0 0 10px #1e90ff;
}

/* GAME BOX */
.cmd{
    width:700px;
    background:#000;
    border:1px solid #1e90ff;
    padding:20px;
    text-align:left;
    font-family:Consolas,monospace;
    color:#00ffcc;
    box-shadow:0 0 10px #1e90ff;
    scroll-margin-top:20px;
}

.cmd-title{
    color:#1e90ff;
    margin-bottom:10px;
}

.line{margin:4px 0;}
.status{color:#ffcc00;}
.soon{color:#ff4444;font-weight:bold;}

.btn{
    margin-top:10px;
    padding:10px 25px;
    color:#1e90ff;
    background:transparent;
    border:2px solid #1e90ff;
    border-radius:8px;
    cursor:pointer;
}
.btn:hover{
    background:#1e90ff;
    color:#000;
}

.hidden{
    display:none;
}
.game-img{
    width:700px;
    height:auto;
    display:block;
    margin:10px auto;
    border-radius:8px;
    border:1px solid #1e90ff;
    box-shadow:0 0 10px #1e90ff;
}
.filter-buttons{
    width:700px;
    display:flex;
    justify-content:center;
    gap:10px;
    flex-wrap:wrap;
    margin-top:10px;
}
}

</style>
</head>

<body>

<div class="container">

<div class="title">FLZZUE GAME INSTALLER</div>


<script>
function searchGame() {
    let input = document.getElementById("search").value.toLowerCase();
    let items = document.querySelectorAll(".cmd");

    let firstMatch = null;

    items.forEach(function(item){

        let title = item.querySelector(".cmd-title")
        .innerText
        .toLowerCase();

        if(title.includes(input)){
            item.style.display = "block";

            if(firstMatch === null){
                firstMatch = item;
            }

        }else{
            item.style.display = "none";
        }

    });

    if(firstMatch && input !== ""){
        firstMatch.scrollIntoView({
            behavior: "smooth",
            block: "start"
        });
    }
}
function filterCategory(category){

    let games = document.querySelectorAll(".cmd");

    games.forEach(function(game){

        if(category === "all"){
            game.style.display = "block";
        }
        else if(game.dataset.category === category){
            game.style.display = "block";
        }
        else{
            game.style.display = "none";
        }

    });

}
</script>

MASALAH BUG INSTALLER ATAU REQUEST GAME ATAU LAPOR BUG DM TIKTOK @tentang.gts
</body>
</html>
<div class="cmd" data-category="pc">
    <div class="cmd-title">GTA 3 RPCK FLZZUE INSTALL</div>

    <div class="line soon">PLATFROM : PC</div>
    <div class="line status">MINIMUM OS WINDOWS 7 KEATAS</div>

    <img src="gta-iii-is-my-favorite-game-of-all-time-v0-gjc2reszl9tf1.webp" class="game-img" alt="GTA 3">

    <div class="line">TUTORIAL INSTALL:</div>
    <div class="line">1. RUN INSTALLER Pilih Drive C / D / E</div>
    <div class="line">2. Masuk folder "GAME FLZZUE"</div>
    <div class="line">3. Buka "Grand Theft Auto 3"</div>
    <div class="line">4. Run gta3.exe</div>

    <div class="line">Minimum spec intel pentinum n4500 Need space 500mb</div>

    <p class="bottom-text">
        Jika Mengalami Download Lama Di Pc Coba Download lewat hp dan pindahkan file ke pc
    </p>

    <button class="btn"
    onclick="window.location.href='https://www.mediafire.com/file/anfxi0biaqzroxy/GTA+3+Rpck+Flzzue.rar/file'">
        INSTALL GTA 3
    </button>
</div>

