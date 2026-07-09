<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Descargar Minecraft</title>

<style>
body{
    margin:0;
    font-family:Arial, Helvetica, sans-serif;
    background:#1e1e1e;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.card{
    background:#2b2b2b;
    padding:40px;
    border-radius:15px;
    text-align:center;
    width:400px;
    box-shadow:0 0 20px rgba(0,0,0,.4);
}

h1{
    color:#4CAF50;
}

button{
    background:#4CAF50;
    color:white;
    border:none;
    padding:15px 30px;
    font-size:18px;
    border-radius:10px;
    cursor:pointer;
}

button:hover{
    background:#45a049;
}

#progress{
    display:none;
    margin-top:20px;
}

.bar{
    width:100%;
    height:22px;
    background:#555;
    border-radius:20px;
    overflow:hidden;
}

.fill{
    height:100%;
    width:0%;
    background:#4CAF50;
    transition:width .15s;
}

#texto{
    margin-top:10px;
}
</style>

</head>
<body>

<div class="card">

<h1>⬇️ DESCARGAR MINECRAFT</h1>

<p>Versión completa - Instalador oficial</p>

<button onclick="descargar()">
PRESIONA ACÁ PARA DESCARGAR MINECRAFT
</button>

<div id="progress">
    <div class="bar">
        <div class="fill" id="fill"></div>
    </div>

    <p id="texto">Preparando descarga...</p>
</div>

</div>

<script>

function descargar(){

document.querySelector("button").style.display="none";
document.getElementById("progress").style.display="block";

let p=0;

let intervalo=setInterval(()=>{

p++;
document.getElementById("fill").style.width=p+"%";
document.getElementById("texto").innerHTML="Descargando... "+p+"%";

if(p>=100){
clearInterval(intervalo);

document.getElementById("texto").innerHTML="¡Descarga completada!";

setTimeout(()=>{

window.location.href="https://www.youtube.com/watch?v=dQw4w9WgXcQ";

},1000);

}

},50);

}

</script>

</body>
</html>
