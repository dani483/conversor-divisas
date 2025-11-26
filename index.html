<!DOCTYPE html>
<html lang="es">
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width,initial-scale=1" />
        <title>Conversora de Divisas</title>
        <link rel="icon" href="data:," />
        <style>
            :root{
                --bg:#0f1724;
                --card:#0b1220;
                --accent:#7c3aed;
                --glass: rgba(255,255,255,0.04);
                --muted:#9aa4b2;
                --glass-2: rgba(255,255,255,0.02);
            }
            *{box-sizing: border-box}
            body{
              margin:0;
    font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background: linear-gradient(180deg,#061025 0%, #071529 60%);
    color:#e6eef8;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:24px;  
            }

            .card{
                width: 100%;
                max-width: 920px;
                background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
                border-radius: 14px;
                padding: 22px;
                box-shadow: 0 10px 30px rgba(2,6,23,0.6);
                border:1px solid rgba(255,255,255,0.03);
                display: grid;
                gap: 18px;
                grid-template-columns: 1fr 360px;
            }

            .header{
                grid-column: 1/-1;
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 12px;
            }

            .title{
                display: flex;
                gap: 14px;
                align-items: center;
            }

            .logo{
                width: 56px;
                height: 56px;
                border-radius: 12px;
                background: linear-gradient(135deg, var(--accent), #06b6d4);
                display: flex;
                align-items: center;
                justify-content: center;
                font-weight: 700;
                font-size: 20px;
                color: white;
                box-shadow: 0 6px 20px rgba(124,58,237,0,18);
            }
            h1{margin: 0;font-size: 18px;}
            p.lead{margin: 0;color:var(--muted);font-size: 13px;}

            .main{
                padding: 14px;
                border-radius: 10px;
                background: linear-gradient(180deg, var(--glass), var(--glass-2));
                border:1px solid rgba(255,255,255,0.02);
                display: flex;
                flex-direction: column;
                gap: 12px;
            }

            label{font-size:13px;color:var(--muted);display:block;margin-bottom:6px}
             .row{
             display:flex;
             gap:10px;
             align-items:center;
            }

            input[type="number"], select{
              width:100%;
              padding:10px 12px;
              border-radius:8px;
              background:transparent;
              border:1px solid rgba(255,255,255,0.04);
              color:inherit;
              outline:none;
              font-size:15px;
              }

              button{
                background: linear-gradient(90deg,var(--accent),#06b6d4);
                border: 0;
                color:white;
                padding: 10px 14px;
                border-radius: 10px;
                cursor: pointer;
                font-weight: 600;
                font-size: 14px;
                box-shadow: 0 6px 18px rgba(7,16,30,0.5);
              }

              button.ghost{
                background: transparent;
                border: 1px solid rgba(255,255,255,0.04);
                color: var(--muted);
              }

              .swap{
                display: flex;
                align-items: center;
                justify-content: center;
                gap: 8px;
              }

              .swap button{
                padding: 8px 10px;
                border-radius: 10px;
              }

              .result{
                margin-top: 8px;
                padding:12px;
                border-radius: 10px;
                background: rgba(255,255,255,0.02);
                border: 1px solid rgba(255,255,255,0.02);
                font-size: 16px;
              }

              .side{
                padding:14px;
                border-radius:10px;
                background: linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01));
                border:1px solid rgba(255,255,255,0.02);
                display:flex;
                flex-direction:column;
                gap:12px;
                min-height:220px;
              }
              .side h3{margin: 0;font-size: 14px;}
              .small{font-size: 13px;color: var(--muted)}
              .history{
                display: flex;
                flex-direction: column;
                gap: 8px;
                overflow: auto;
                max-height: 300px;
              }
              .history-item{
                padding: 8px;
                border-radius: 8px;
                background: rgba(255,255,255,0.01);
                border: 1px solid rgba(255,255,255,0.02);
                font-size: 13px;
                display: flex;
                justify-content: space-between;
                gap: 10px;
              }

              .footer{
                grid-column: 1/-1;
                display: flex;
                justify-content: space-between;
                align-items: center;
                color: var(--muted);
                font-size: 13px;
                margin-top: 6px;
              }

              @media (max-width:880px){
                .card{grid-template-columns: 1fr; padding: 16px;}
                .side{order: 2;}
              }

    </style>
    </head>
    <body>

        <main class="card" role="main" aria-labelledby="title">
            <div class="header">
                <div class="title">
                    <div class="logo">€$</div>
                    <div>
                        <h1 id="title">Conversora de Divisas</h1>
                        <p class="lead">Convierte monedas en tiempo real — con historial y fallback offline.</p>
      </div>
    </div>

    <div class="small">Fuente: exchangerate.host · <span id="status">cargando...</span></div>
  </div>

  <section class="main" aria-label="Conversor">
    <div>
      <label for="amount">Cantidad</label>
      <input id="amount" type="number" min="0" step="0.01" value="10" />
    </div>

    <div class="row">
      <div style="flex:1">
        <label for="from">Desde</label>
        <select id="from"></select>
      </div>

      <div class="swap">
        <button id="swap" title="Intercambiar monedas">🔁</button>
      </div>

      <div style="flex:1">
        <label for="to">A</label>
        <select id="to"></select>
      </div>
    </div>

    <div class="row" style="margin-top:6px;">
      <button id="convert">Convertir</button>
      <button id="useFallback" class="ghost">Usar fallback (tasas internas)</button>
      <div style="flex:1"></div>
    </div>

    <div class="result" id="result" aria-live="polite">
      Introduce una cantidad y pulsa <strong>Convertir</strong>.
    </div>

  </section>

  <aside class="side" aria-label="Panel lateral">
    <div>
      <h3>Última conversión</h3>
      <div id="last" class="small">—</div>
    </div>

    <div>
      <h3>Historial</h3>
      <div id="history" class="history small">No hay historial todavía.</div>
    </div>

    <div>
      <h3>Controles</h3>
      <div class="small">Guarda automáticamente en tu navegador.</div>
      <div style="display:flex;gap:8px;margin-top:8px;">
        <button id="clearHistory" class="ghost">Borrar historial</button>
        <button id="refreshRates" class="ghost">Actualizar tasas</button>
      </div>
    </div>
  </aside>

  <div class="footer">
    <div>Conversora · Hecho en Clase 💻</div>
    <div id="rateInfo">—</div>
  </div>
</main>

<script>
/*
 Conversora de divisas - Single file
 - Usa exchangerate.host (sin API key)
 - Fallback a tasas internas si la API falla
 - Historial en localStorage
*/

// Lista de monedas (listas communes)
const CURRENCIES = {
  "AED": "Dirham de Emiratos Árabes Unidos",
  "AFN": "Afgani afgano",
  "ALL": "Lek albanés",
  "AMD": "Dram armenio",
  "ANG": "Florín antillano neerlandés",
  "AOA": "Kwanza angoleño",
  "ARS": "Peso argentino",
  "AUD": "Dólar australiano",
  "AWG": "Florín arubeño",
  "AZN": "Manat azerbaiyano",
  "BAM": "Marco bosnio convertible",
  "BBD": "Dólar barbadense",
  "BDT": "Taka bangladesí",
  "BGN": "Lev búlgaro",
  "BHD": "Dinar bahreiní",
  "BIF": "Franco burundés",
  "BMD": "Dólar bermudeño",
  "BND": "Dólar de Brunéi",
  "BOB": "Boliviano",
  "BRL": "Real brasileño",
  "BSD": "Dólar bahameño",
  "BTN": "Ngultrum butanés",
  "BWP": "Pula botsuano",
  "BYN": "Rublo bielorruso",
  "BZD": "Dólar beliceño",
  "CAD": "Dólar canadiense",
  "CDF": "Franco congoleño",
  "CHF": "Franco suizo",
  "CLP": "Peso chileno",
  "CNY": "Yuan chino",
  "COP": "Peso colombiano",
  "CRC": "Colón costarricense",
  "CUP": "Peso cubano",
  "CVE": "Escudo caboverdiano",
  "CZK": "Corona checa",
  "DJF": "Franco yibutiano",
  "DKK": "Corona danesa",
  "DOP": "Peso dominicano",
  "DZD": "Dinar argelino",
  "EGP": "Libra egipcia",
  "ERN": "Nakfa eritreo",
  "ETB": "Birr etíope",
  "EUR": "Euro",
  "FJD": "Dólar fiyiano",
  "FKP": "Libra malvinense",
  "FOK": "Corona feroesa",
  "GBP": "Libra esterlina",
  "GEL": "Lari georgiano",
  "GGP": "Libra de Guernsey",
  "GHS": "Cedi ghanés",
  "GIP": "Libra gibraltareña",
  "GMD": "Dalasi gambiano",
  "GNF": "Franco guineano",
  "GTQ": "Quetzal guatemalteco",
  "GYD": "Dólar guyanés",
  "HKD": "Dólar de Hong Kong",
  "HNL": "Lempira hondureña",
  "HRK": "Kuna croata (histórica)",
  "HTG": "Gourde haitiano",
  "HUF": "Florín húngaro",
  "IDR": "Rupia indonesia",
  "ILS": "Nuevo séquel israelí",
  "IMP": "Libra de la Isla de Man",
  "INR": "Rupia india",
  "IQD": "Dinar iraquí",
  "IRR": "Rial iraní",
  "ISK": "Corona islandesa",
  "JEP": "Libra de Jersey",
  "JMD": "Dólar jamaiquino",
  "JOD": "Dinar jordano",
  "JPY": "Yen japonés",
  "KES": "Chelín keniano",
  "KGS": "Som kirguís",
  "KHR": "Riel camboyano",
  "KID": "Dólar de Kiribati",
  "KMF": "Franco comorense",
  "KRW": "Won surcoreano",
  "KWD": "Dinar kuwaití",
  "KYD": "Dólar de Islas Caimán",
  "KZT": "Tenge kazajo",
  "LAK": "Kip laosiano",
  "LBP": "Libra libanesa",
  "LKR": "Rupia de Sri Lanka",
  "LRD": "Dólar liberiano",
  "LSL": "Loti lesothense",
  "LYD": "Dinar libio",
  "MAD": "Dirham marroquí",
  "MDL": "Leu moldavo",
  "MGA": "Ariary malgache",
  "MKD": "Denar macedonio",
  "MMK": "Kyat birmano",
  "MNT": "Tugrik mongol",
  "MOP": "Pataca de Macao",
  "MRU": "Uguiya mauritano",
  "MUR": "Rupia mauriciana",
  "MVR": "Rupia maldiva",
  "MWK": "Kwacha malauí",
  "MXN": "Peso mexicano",
  "MYR": "Ringgit malayo",
  "MZN": "Metical mozambiqueño",
  "NAD": "Dólar namibio",
  "NGN": "Naira nigeriana",
  "NIO": "Córdoba nicaragüense",
  "NOK": "Corona noruega",
  "NPR": "Rupia nepalesa",
  "NZD": "Dólar neozelandés",
  "OMR": "Rial omaní",
  "PAB": "Balboa panameño",
  "PEN": "Sol peruano",
  "PGK": "Kina papuana",
  "PHP": "Peso filipino",
  "PKR": "Rupia pakistaní",
  "PLN": "Zloty polaco",
  "PYG": "Guaraní paraguayo",
  "QAR": "Rial catarí",
  "RON": "Leu rumano",
  "RSD": "Dinar serbio",
  "RUB": "Rublo ruso",
  "RWF": "Franco ruandés",
  "SAR": "Riyal saudí",
  "SBD": "Dólar de Islas Salomón",
  "SCR": "Rupia seychelense",
  "SDG": "Libra sudanesa",
  "SEK": "Corona sueca",
  "SGD": "Dólar de Singapur",
  "SHP": "Libra de Santa Elena",
  "SLE": "Leone sierraleonés",
  "SOS": "Chelín somalí",
  "SRD": "Dólar surinamés",
  "SSP": "Libra sursudanesa",
  "STN": "Dobra de Santo Tomé",
  "SYP": "Libra siria",
  "SZL": "Lilangeni suazi",
  "THB": "Baht tailandés",
  "TJS": "Somoni tayiko",
  "TMT": "Manat turkmeno",
  "TND": "Dinar tunecino",
  "TOP": "Pa’anga tongano",
  "TRY": "Lira turca",
  "TTD": "Dólar de Trinidad y Tobago",
  "TVD": "Dólar tuvaluano",
  "TWD": "Nuevo dólar taiwanés",
  "TZS": "Chelín tanzano",
  "UAH": "Grivna ucraniana",
  "UGX": "Chelín ugandés",
  "USD": "Dólar estadounidense",
  "UYU": "Peso uruguayo",
  "UZS": "Som uzbeko",
  "VES": "Bolívar venezolano",
  "VND": "Dong vietnamita",
  "VUV": "Vatu vanuatense",
  "WST": "Tala samoana",
  "XAF": "Franco CFA de África Central",
  "XCD": "Dólar del Caribe Oriental",
  "XOF": "Franco CFA de África Occidental",
  "XPF": "Franco CFP",
  "YER": "Rial yemení",
  "ZAR": "Rand sudafricano",
  "ZMW": "Kwacha zambiano",
  "ZWL": "Dólar zimbabuense"
};

//Fallback rates (referenciales - no reales/condiables para trading)
const FALLBACK_RATES = {
  "AED": 3.94,
  "AFN": 77.5,
  "ALL": 104,
  "AMD": 430,
  "ANG": 1.94,
  "AOA": 930,
  "ARS": 950,
  "AUD": 1.65,
  "AWG": 1.94,
  "AZN": 1.85,
  "BAM": 1.95,
  "BBD": 2.20,
  "BDT": 126,
  "BGN": 1.96,
  "BHD": 0.41,
  "BIF": 3100,
  "BMD": 1.08,
  "BND": 1.46,
  "BOB": 7.5,
  "BRL": 5.35,
  "BSD": 1.08,
  "BTN": 89,
  "BWP": 14.6,
  "BYN": 3.5,
  "BZD": 2.16,
  "CAD": 1.46,
  "CDF": 3100,
  "CHF": 0.98,
  "CLP": 975,
  "CNY": 7.64,
  "COP": 4350,
  "CRC": 560,
  "CUP": 26,
  "CVE": 110,
  "CZK": 25.3,
  "DJF": 192,
  "DKK": 7.45,
  "DOP": 61,
  "DZD": 146,
  "EGP": 49,
  "ERN": 16,
  "ETB": 63,
  "EUR": 1,
  "FJD": 2.43,
  "FKP": 0.86,
  "FOK": 7.45,
  "GBP": 0.86,
  "GEL": 2.86,
  "GGP": 0.86,
  "GHS": 16.2,
  "GIP": 0.86,
  "GMD": 74,
  "GNF": 9300,
  "GTQ": 8.4,
  "GYD": 226,
  "HKD": 8.45,
  "HNL": 26.5,
  "HRK": 7.53,
  "HTG": 144,
  "HUF": 392,
  "IDR": 17200,
  "ILS": 4.05,
  "IMP": 0.86,
  "INR": 89,
  "IQD": 1410,
  "IRR": 47000,
  "ISK": 150,
  "JEP": 0.86,
  "JMD": 167,
  "JOD": 0.76,
  "JPY": 148.5,
  "KES": 142,
  "KGS": 93,
  "KHR": 4400,
  "KID": 1.65,
  "KMF": 492,
  "KRW": 1459,
  "KWD": 0.33,
  "KYD": 0.90,
  "KZT": 520,
  "LAK": 23000,
  "LBP": 97000,
  "LKR": 322,
  "LRD": 212,
  "LSL": 19.8,
  "LYD": 5.21,
  "MAD": 11,
  "MDL": 19.5,
  "MGA": 4800,
  "MKD": 61.5,
  "MMK": 3500,
  "MNT": 3900,
  "MOP": 8.7,
  "MRU": 42,
  "MUR": 50,
  "MVR": 17,
  "MWK": 1900,
  "MXN": 18.6,
  "MYR": 5.1,
  "MZN": 67,
  "NAD": 19.8,
  "NGN": 1750,
  "NIO": 39,
  "NOK": 11.6,
  "NPR": 142,
  "NZD": 1.79,
  "OMR": 0.42,
  "PAB": 1.08,
  "PEN": 4.15,
  "PGK": 4.1,
  "PHP": 63,
  "PKR": 305,
  "PLN": 4.35,
  "PYG": 8100,
  "QAR": 3.94,
  "RON": 4.95,
  "RSD": 117,
  "RUB": 107,
  "RWF": 1400,
  "SAR": 4.05,
  "SBD": 9.1,
  "SCR": 18,
  "SDG": 650,
  "SEK": 11.3,
  "SGD": 1.46,
  "SHP": 0.86,
  "SLE": 24,
  "SOS": 620,
  "SRD": 40,
  "SSP": 1150,
  "STN": 25,
  "SYP": 13000,
  "SZL": 19.8,
  "THB": 39,
  "TJS": 12,
  "TMT": 3.8,
  "TND": 3.4,
  "TOP": 2.6,
  "TRY": 36,
  "TTD": 7.3,
  "TVD": 1.65,
  "TWD": 34.2,
  "TZS": 2900,
  "UAH": 46,
  "UGX": 4150,
  "USD": 1.08,
  "UYU": 45,
  "UZS": 13600,
  "VES": 45,
  "VND": 26500,
  "VUV": 130,
  "WST": 3,
  "XAF": 655,
  "XCD": 2.92,
  "XOF": 655,
  "XPF": 119,
  "YER": 270,
  "ZAR": 19.8,
  "ZMW": 28,
  "ZWL": 8600
};

const $ = selector => document.querySelector(selector);
const from = $('#from'), to = $('#to'), amount = $('#amount');
const result = $('#result'), status = $('#status'), rateInfo = $('#rateInfo');
const last = $('#last'), historyEl = $('#history');

let useFallback = false;
let latestRatesBase = 'EUR';
let latestRates = null;
const STORAGE_KEY = 'conversora_historial_v1';
const LAST_KEY = 'conversora_last_v1';

// Fill selects
function populateCurrencySelects() {
  const keys = Object.keys(CURRENCIES);
  for (let k of keys) {
    const opt1 = document.createElement('option');
    opt1.value = k; opt1.textContent = `${k} — ${CURRENCIES[k]}`;
    const opt2 = opt1.cloneNode(true);
    from.appendChild(opt1);
    to.appendChild(opt2);
  }
  // defaults
  from.value = 'EUR';
  to.value = 'USD';
}

// Fetch rates from exchangerate.host
async function fetchRates(base='EUR') {
  status.textContent = 'obteniendo tasas…';
  try {
    const res = await fetch(`https://api.exchangerate.host/latest?base=${encodeURIComponent(base)}`);
    if (!res.ok) throw new Error('error de red');
    const data = await res.json();
    if (!data || !data.rates) throw new Error('respuesta inválida');
    latestRatesBase = data.base || base;
    latestRates = data.rates;
    status.textContent = `tasas actualizadas (${latestRatesBase})`;
    return latestRates;
  } catch (err) {
    console.warn('fetchRates fallo:', err);
    status.textContent = 'API no disponible — usando fallback';
    latestRates = null;
    latestRatesBase = base;
    return null;
  }
}

// Convert using either live rates or fallback
function convertValue(amountVal, fromCode, toCode) {
  amountVal = Number(amountVal) || 0;
  if (amountVal <= 0) return {ok:false, message: 'Introduce una cantidad mayor que 0.'};

  // If we have live rates and base aligns or can compute via cross rates
  if (latestRates && latestRates[fromCode] && latestRates[toCode]) {
    // latestRates are relative to latestRatesBase (e.g., EUR)
    const rateFrom = latestRates[fromCode];
    const rateTo = latestRates[toCode];
    // Convert: amount * (rateTo / rateFrom)
    const rate = rateTo / rateFrom;
    const converted = amountVal * rate;
    return {ok:true, value:converted, rate, source:'live'};
  }

  // Fallback: use FALLBACK_RATES relative to EUR
  if (FALLBACK_RATES[fromCode] && FALLBACK_RATES[toCode]) {
    const rateFrom = FALLBACK_RATES[fromCode];
    const rateTo = FALLBACK_RATES[toCode];
    const rate = rateTo / rateFrom;
    const converted = amountVal * rate;
    return {ok:true, value:converted, rate, source:'fallback'};
  }

  return {ok:false, message:'No hay tasa disponible para esa moneda.'};
}

// UI update after conversion
function showResult(amountVal, fromCode, toCode, conv) {
  if (!conv.ok) {
    result.innerHTML = `<span style="color:#ff7b7b">${conv.message}</span>`;
    return;
  }
  const v = conv.value;
  const rate = conv.rate;
  const source = conv.source;
  result.innerHTML = `
    <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
      <div>
        <div style="font-size:13px;color:var(--muted)">Resultado</div>
        <div style="font-size:20px;font-weight:700">${amountVal} ${fromCode} → ${v.toLocaleString(undefined,{maximumFractionDigits:2})} ${toCode}</div>
        <div style="margin-top:6px;color:var(--muted)">1 ${fromCode} = ${rate.toLocaleString(undefined,{maximumFractionDigits:6})} ${toCode} · fuente: ${source}</div>
      </div>
      <div style="text-align:right;font-size:13px;color:var(--muted)">
        <div id="time"> </div>
      </div>
    </div>
  `;
  const t = new Date();
  $('#time').textContent = t.toLocaleString();
  rateInfo.textContent = `Tasa: 1 ${fromCode} = ${rate.toLocaleString(undefined,{maximumFractionDigits:6})} ${toCode}`;
  // Save last & history
  const record = {
    ts: t.toISOString(),
    amount: amountVal,
    from: fromCode,
    to: toCode,
    result: Number(v.toFixed(6)),
    rate: Number(rate.toFixed(12)),
    source
  };
  saveLast(record);
  pushHistory(record);
  renderLast();
  renderHistory();
}

// Storage helpers
function pushHistory(record) {
  const arr = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
  arr.unshift(record);
  if (arr.length > 20) arr.pop();
  localStorage.setItem(STORAGE_KEY, JSON.stringify(arr));
}
function getHistory() {
  return JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
}
function saveLast(record) {
  localStorage.setItem(LAST_KEY, JSON.stringify(record));
}
function getLast() {
  const v = localStorage.getItem(LAST_KEY);
  return v ? JSON.parse(v) : null;
}
function clearHistory() {
  localStorage.removeItem(STORAGE_KEY);
  localStorage.removeItem(LAST_KEY);
  renderHistory();
  renderLast();
}

// Renderers
function renderHistory() {
  const arr = getHistory();
  if (!arr.length) {
    historyEl.innerHTML = '<div style="opacity:0.7">No hay historial todavía.</div>';
    return;
  }
  historyEl.innerHTML = '';
  for (let it of arr) {
    const d = new Date(it.ts);
    const el = document.createElement('div');
    el.className = 'history-item';
    el.innerHTML = `
      <div>${it.amount} ${it.from} → ${Number(it.result).toLocaleString(undefined,{maximumFractionDigits:2})} ${it.to}</div>
      <div style="text-align:right;color:var(--muted)"><div>${it.source}</div><div style="font-size:11px">${d.toLocaleString()}</div></div>
    `;
    historyEl.appendChild(el);
  }
}

function renderLast() {
  const v = getLast();
  if (!v) {
    last.textContent = '—';
    return;
  }
  const d = new Date(v.ts);
  last.innerHTML = `${v.amount} ${v.from} → ${Number(v.result).toLocaleString(undefined,{maximumFractionDigits:2})} ${v.to} <div style="color:var(--muted);font-size:12px">(${v.source}) · ${d.toLocaleString()}</div>`;
}

// Event handlers
document.getElementById('convert').addEventListener('click', async () => {
  const a = Number(amount.value);
  const f = from.value;
  const t = to.value;
  if (!a || a <= 0) {
    result.innerHTML = `<span style="color:#ffb4b4">Introduce una cantidad válida.</span>`;
    return;
  }
  // Try to fetch latest if not using fallback
  if (!useFallback) {
    await fetchRates('EUR'); // update latestRates
  }
  const conv = convertValue(a, f, t);
  showResult(a, f, t, conv);
});

$('#swap').addEventListener('click', () => {
  const a = from.value;
  from.value = to.value;
  to.value = a;
});

$('#useFallback').addEventListener('click', () => {
  useFallback = !useFallback;
  $('#useFallback').textContent = useFallback ? 'Usando fallback ✅' : 'Usar fallback (tasas internas)';
  status.textContent = useFallback ? 'Modo fallback activado' : 'modo live (API) disponible';
});

$('#clearHistory').addEventListener('click', () => {
  if (confirm('Borrar historial y último resultado?')) {
    clearHistory();
  }
});

$('#refreshRates').addEventListener('click', async () => {
  await fetchRates('EUR');
  alert('Tasas actualizadas.');
});

// On load
(async function init(){
  populateCurrencySelects();
  renderHistory();
  renderLast();
  // try fetch, but silently fallback
  await fetchRates('EUR');
  // Set status if returned null
  if (!latestRates) {
    status.textContent = 'API no disponible — fallback listo';
  }
  // Prefill selects if possible from last
  const lastRec = getLast();
  if (lastRec) {
    amount.value = lastRec.amount;
    from.value = lastRec.from;
    to.value = lastRec.to;
  }
})();
</script>

    </body>
</html>
                    
        
            
        

