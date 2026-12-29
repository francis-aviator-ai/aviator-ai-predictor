<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AVIATOR AI Predictor</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#090d16;
 color:white;
 font-family:Arial,sans-serif;
}
header{
 background:#151d2b;
 padding:22px 15px;
 text-align:center;
 border-bottom:2px solid #e52b43;
}
header h1{margin:0;color:#ff4055;font-size:25px}
header p{color:#aab5c5;font-size:12px}
.container{padding:16px;max-width:600px;margin:auto}
.card{
 background:#151d2b;
 border:1px solid #28354a;
 border-radius:13px;
 padding:17px;
 margin-bottom:15px;
}
h2{font-size:17px;margin-top:0}
.status{color:#36d99a;font-size:13px}
input{
 width:100%;
 padding:15px;
 background:#090d16;
 border:1px solid #39465b;
 border-radius:8px;
 color:white;
 font-size:18px;
 margin:10px 0;
}
button{
 width:100%;
 padding:14px;
 border:0;
 border-radius:8px;
 background:#e52b43;
 color:white;
 font-size:16px;
 font-weight:bold;
 margin-top:7px;
}
button:active{opacity:.7}
.grid{
 display:grid;
 grid-template-columns:1fr 1fr;
 gap:12px;
}
.metric{
 background:#202b3d;
 padding:15px 10px;
 border-radius:10px;
 text-align:center;
}
.metric strong{display:block;font-size:25px;color:#ff5265}
.metric small{color:#b9c3d2}
.bar{
 height:7px;
 background:#303b4c;
 border-radius:10px;
 margin-top:9px;
 overflow:hidden;
}
.fill{height:100%;background:#36d99a;width:0%}
table{width:100%;border-collapse:collapse}
td,th{
 padding:11px 5px;
 border-bottom:1px solid #303b4c;
 text-align:center;
 font-size:13px;
}
th{color:#ff687a}
#history{max-height:230px;overflow:auto}
.note{
 font-size:12px;
 line-height:1.6;
 color:#aeb9c9;
}
.clear{background:#354256}
footer{text-align:center;color:#78869a;font-size:11px;padding:20px}
</style>
</head>

<body>

<header>
<h1>✈ AVIATOR AI</h1>
<p>ADVANCED STATISTICAL ANALYSIS</p>
<div class="status">● SISTEMA ONLINE</div>
</header>

<div class="container">

<div class="card">
<h2>📊 Registar resultado</h2>
<p class="note">Introduz o multiplicador de uma rodada concluída.</p>
<input id="multiplier" type="number" min="1" step="0.01"
placeholder="Exemplo: 2.45">
<button onclick="addResult()">ANALISAR RESULTADO</button>
</div>

<div class="card">
<h2>📈 Estatísticas gerais</h2>
<div class="grid">
<div class="metric">
<strong id="total">0</strong>
<small>Total de rodadas</small>
</div>
<div class="metric">
<strong id="average">0x</strong>
<small>Média</small>
</div>
</div>
</div>

<div class="card">
<h2>🧠 Análise de probabilidades</h2>
<div id="probabilities"></div>
<p class="note">
As percentagens representam a frequência histórica dos
multiplicadores registados. Não são previsões garantidas
da próxima rodada.
</p>
</div>

<div class="card">
<h2>📉 Últimos resultados</h2>
<div id="history">
<p class="note">Ainda não existem resultados.</p>
</div>
</div>

<div class="card">
<h2>⚙ Controlo do sistema</h2>
<button class="clear" onclick="exportData()">EXPORTAR HISTÓRICO</button>
<button class="clear" onclick="clearHistory()">APAGAR HISTÓRICO</button>
</div>

<div class="card">
<h2>ℹ Sobre a inteligência artificial</h2>
<p class="note">
Esta versão utiliza análise estatística dos dados registados.
Calcula frequências, médias e distribuições históricas.
Não possui acesso aos resultados futuros nem consegue
determinar antecipadamente o próximo multiplicador.
</p>
</div>

</div>

<footer>
AVIATOR AI PREDICTOR 1.0<br>
Statistical Analysis Platform
</footer>

<script>
let results = JSON.parse(localStorage.getItem("aviatorResults") || "[]");

function save(){
 localStorage.setItem("aviatorResults",JSON.stringify(results));
}

function addResult(){
 const input=document.getElementById("multiplier");
 const value=Number(input.value);

 if(!Number.isFinite(value)||value<1){
  alert("Introduz um multiplicador válido, igual ou superior a 1.");
  return;
 }

 results.unshift(value);
 save();
 input.value="";
 update();
}

function probability(min){
 if(results.length===0)return 0;
 const count=results.filter(x=>x>=min).length;
 return count/results.length*100;
}

function update(){
 document.getElementById("total").textContent=results.length;

 const avg=results.length?
 results.reduce((a,b)=>a+b,0)/results.length:0;

 document.getElementById("average").textContent=avg.toFixed(2)+"x";

 const levels=[2,5,10,20];

 document.getElementById("probabilities").innerHTML=
 levels.map(level=>{
  const p=probability(level);
  return `
  <div style="margin:15px 0">
   <div style="display:flex;justify-content:space-between">
    <b>${level}x ou mais</b>
    <b style="color:#36d99a">${p.toFixed(1)}%</b>
   </div>
   <div class="bar">
    <div class="fill" style="width:${p}%"></div>
   </div>
  </div>`;
 }).join("");

 const history=document.getElementById("history");

 if(results.length===0){
  history.innerHTML='<p class="note">Ainda não existem resultados.</p>';
 }else{
  history.innerHTML=`
  <table>
   <tr><th>Nº</th><th>Multiplicador</th></tr>
   ${results.slice(0,50).map((x,i)=>`
    <tr>
     <td>${i+1}</td>
     <td style="color:${x>=10?'#36d99a':'white'}">${x.toFixed(2)}x</td>
    </tr>
   `).join("")}
  </table>`;
 }
}

function clearHistory(){
 if(confirm("Tens a certeza que pretendes apagar todo o histórico?")){
  results=[];
  save();
  update();
 }
}

function exportData(){
 const blob=new Blob(
  ["Multiplicadores\n"+results.join("\n")],
  {type:"text/csv"}
 );
 const url=URL.createObjectURL(blob);
 const a=document.createElement("a");
 a.href=url;
 a.download="aviator-historico.csv";
 a.click();
 URL.revokeObjectURL(url);
}

document.getElementById("multiplier").addEventListener("keydown",e=>{
 if(e.key==="Enter")addResult();
});

update();
</script>

</body>
</html>
