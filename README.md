
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>H.O.K.sop</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080808;color:white;font-family:Arial;padding:18px}
header{text-align:center;padding:25px;border-bottom:1px solid #333}
.logo{font-size:40px;font-weight:bold;letter-spacing:2px}
.subtitle{color:#aaa;margin-top:8px}
.panel{background:#151515;border:1px solid #333;border-radius:15px;padding:17px;margin-top:20px}
h2{font-size:19px}
input,textarea,select{
 width:100%;padding:14px;margin:8px 0;
 background:#090909;color:white;border:1px solid #444;
 border-radius:9px;font-size:15px
}
textarea{height:180px;font-family:monospace}
button{
 width:100%;padding:14px;margin-top:9px;
 border:0;border-radius:9px;background:#ad8aff;
 color:#100a1c;font-weight:bold
}
.script{background:#202020;padding:15px;border-radius:12px;margin-top:15px}
.script pre{background:#090909;padding:12px;border-radius:8px;white-space:pre-wrap;overflow-wrap:anywhere;overflow:auto}
.meta{color:#aaa;font-size:13px}
.delete{background:#383838;color:white}
</style>
</head>
<body>

<header>
<div class="logo">H.O.K.sop</div>
<div class="subtitle">ROBLOX SCRIPT HUB</div>
</header>

<section class="panel">
<h2>Información</h2>
<p>Plataforma: Roblox</p>
<p>Versión: 1.0</p>
<p>Estado: <span id="mainStatus">En desarrollo</span></p>
</section>

<section class="panel">
<h2>Publicar un script</h2>
<input id="name" placeholder="Nombre del script">
<input id="version" placeholder="Versión del script">
<select id="status">
<option>Disponible</option>
<option>En desarrollo</option>
<option>No disponible</option>
<option>Sale hoy</option>
</select>
<textarea id="code" placeholder="Pegá aquí tu código Lua..."></textarea>
<button onclick="publish()">PUBLICAR SCRIPT</button>
</section>

<section class="panel">
<h2>Scripts publicados</h2>
<div id="scripts"></div>
</section>

<script>
let scripts=[];
try{
 scripts=JSON.parse(localStorage.getItem("hok_scripts")||"[]");
 if(!Array.isArray(scripts))scripts=[];
}catch(e){scripts=[];}

function save(){
 try{
 localStorage.setItem("hok_scripts",JSON.stringify(scripts));
 }catch(e){
 alert("No se pudo guardar. El almacenamiento del navegador puede estar lleno.");
 }
 render();
}

function publish(){
 const name=document.getElementById("name").value.trim();
 const version=document.getElementById("version").value.trim()||"1.0";
 const status=document.getElementById("status").value;
 const code=document.getElementById("code").value.trim();

 if(!name||!code){
 alert("Escribí el nombre y pegá el código.");
 return;
 }

 scripts.unshift({
 id:Date.now()+Math.random(),
 name,version,status,code
 });

 save();

 document.getElementById("name").value="";
 document.getElementById("version").value="";
 document.getElementById("code").value="";
}

async function copyCode(id){
 const script=scripts.find(s=>s.id===id);
 if(!script)return;
 try{
 await navigator.clipboard.writeText(script.code);
 alert("Código copiado.");
 }catch(e){
 const area=document.createElement("textarea");
 area.value=script.code;
 document.body.appendChild(area);
 area.select();
 document.execCommand("copy");
 area.remove();
 alert("Código copiado.");
 }
}

function removeScript(id){
 if(confirm("¿Eliminar este script?")){
 scripts=scripts.filter(s=>s.id!==id);
 save();
 }
}

function render(){
 const container=document.getElementById("scripts");
 container.replaceChildren();

 scripts.forEach(s=>{
 const item=document.createElement("div");
 item.className="script";

 const title=document.createElement("h3");
 title.textContent=s.name;

 const meta=document.createElement("p");
 meta.className="meta";
 meta.textContent="Versión "+s.version+" · "+s.status;

 const code=document.createElement("pre");
 code.textContent=s.code;

 const copy=document.createElement("button");
 copy.textContent="COPIAR CÓDIGO";
 copy.onclick=()=>copyCode(s.id);

 const del=document.createElement("button");
 del.className="delete";
 del.textContent="ELIMINAR";
 del.onclick=()=>removeScript(s.id);

 item.append(title,meta,code,copy,del);
 container.appendChild(item);
 });
}

render();
</script>
</body>
</html>



