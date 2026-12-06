<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lab Report Scanner – 17 markers</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js" defer></script>
</head>
<body class="bg-slate-100 text-slate-900 min-h-screen antialiased">
  <header class="bg-white border-b border-slate-200 sticky top-0 z-20 shadow-sm">
    <div class="max-w-2xl mx-auto px-4 py-3.5 flex items-center justify-between gap-3">
      <div class="min-w-0">
        <h1 class="text-base sm:text-lg font-bold truncate">Lab Report Scanner</h1>
        <p class="text-[11px] sm:text-xs text-slate-500 truncate">16 markers with your own rules • reference ranges on the report are ignored</p>
      </div>
      <button id="resetBtn" type="button" class="shrink-0 px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200">Reset rules</button>
    </div>
  </header>

  <main class="w-full max-w-2xl mx-auto px-4 py-5 space-y-5">
    <div id="banner" class="hidden" role="alert"></div>

    <section class="bg-white rounded-2xl p-5 shadow-sm border border-slate-200 space-y-4">
      <div class="flex items-center justify-between gap-2">
        <h2 class="text-base font-bold">1. Choose a laboratory and upload the report</h2>
        <button id="clearBtn" type="button" class="text-xs font-semibold text-slate-600 px-3 py-1.5 rounded-xl bg-slate-100 border border-slate-200">Clear</button>
      </div>

      <div>
        <label for="labSelect" class="block text-xs font-semibold text-slate-700 mb-1">Laboratory</label>
        <select id="labSelect" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-sm"></select>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <label for="fileIn" class="min-h-[54px] rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-semibold text-sm flex items-center justify-center px-4 py-3.5 cursor-pointer select-none">
          Choose PDF or photo<input id="fileIn" type="file" accept="application/pdf,.pdf,image/*" class="sr-only" />
        </label>
        <label for="camIn" class="min-h-[54px] rounded-2xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm flex items-center justify-center px-4 py-3.5 cursor-pointer select-none">
          Take a photo<input id="camIn" type="file" accept="image/*" capture="environment" class="sr-only" />
        </label>
      </div>

      <div class="rounded-xl bg-slate-50 border border-slate-200 p-3 space-y-2">
        <div id="statusText" class="text-xs font-medium text-slate-700">Ready • choose a laboratory and upload a PDF or photo</div>
        <div id="track" class="hidden w-full bg-slate-200 rounded-full h-2 overflow-hidden"><div id="bar" class="bg-blue-600 h-2 rounded-full transition-all" style="width:0%"></div></div>
        <div id="labBadge" class="hidden text-[11px] font-semibold text-emerald-800"></div>
      </div>

      <details class="pt-2 border-t border-slate-100">
        <summary class="text-xs font-semibold text-slate-700 cursor-pointer">Or paste the report text</summary>
        <textarea id="pasteIn" rows="4" placeholder="Paste text copied from a lab report…" class="w-full mt-2 px-3.5 py-2.5 rounded-xl border border-slate-300 bg-slate-50 text-xs font-mono"></textarea>
        <button id="pasteBtn" type="button" class="w-full mt-2 min-h-[44px] rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-sm font-semibold">Analyse text</button>
      </details>
    </section>

    <section class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200 space-y-3.5">
      <div class="flex items-center justify-between gap-2">
        <h2 class="text-base font-bold">2. Results</h2>
        <span id="found" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-blue-50 text-blue-700 border border-blue-200">Found: 0 / 17</span>
      </div>
      <div class="grid grid-cols-3 gap-2 text-center">
        <div class="rounded-xl p-2.5 bg-emerald-50 border border-emerald-200"><div id="cOk" class="text-xl font-extrabold text-emerald-700">0</div><div class="text-[11px] font-bold uppercase text-emerald-800">OK</div></div>
        <div class="rounded-xl p-2.5 bg-rose-50 border border-rose-200"><div id="cAlert" class="text-xl font-extrabold text-rose-700">0</div><div class="text-[11px] font-bold uppercase text-rose-800">Out of range</div></div>
        <div class="rounded-xl p-2.5 bg-amber-50 border border-amber-200"><div id="cWarn" class="text-xl font-extrabold text-amber-700">0</div><div class="text-[11px] font-bold uppercase text-amber-800">Borderline</div></div>
      </div>
      <div class="grid grid-cols-3 gap-2">
        <button type="button" data-f="all" class="tab min-h-[42px] rounded-xl text-xs font-bold px-3 py-2 bg-blue-600 text-white">All (17)</button>
        <button type="button" data-f="abn" class="tab min-h-[42px] rounded-xl text-xs font-bold px-3 py-2 bg-slate-100 text-slate-700">Out of range (<span id="tAbn">0</span>)</button>
        <button type="button" data-f="ok" class="tab min-h-[42px] rounded-xl text-xs font-bold px-3 py-2 bg-slate-100 text-slate-700">OK (<span id="tOk">0</span>)</button>
      </div>
    </section>

    <div id="cards" class="space-y-5"></div>

    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
      <button id="dbgBtn" type="button" class="w-full px-5 py-4 text-left text-sm font-semibold text-slate-800">Extracted data (debug)</button>
      <div id="dbg" class="hidden border-t border-slate-200 p-4 space-y-3 bg-slate-50">
        <table class="text-xs font-mono"><tbody id="dbgRows"></tbody></table>
        <pre id="dbgText" class="text-[11px] font-mono whitespace-pre-wrap break-words bg-white p-3 rounded-xl border border-slate-200 max-h-64 overflow-y-auto"></pre>
      </div>
    </section>
  </main>

  <footer class="max-w-2xl mx-auto px-4 py-6 text-center text-xs text-slate-400 space-y-1">
    <p>Runs 100% in your browser • files are not uploaded anywhere.</p>
    <p class="text-[11px]">The interpretations reflect your own rules and do not replace a doctor's advice.</p>
  </footer>

  <script>
  (function () {
    'use strict';
/* ===== CORE: lab detection, row extraction, marker mapping (no DOM) ===== */
const LABS = [
  { id: 'auto', name: 'Auto-detect' },
  { id: 'ramus', name: 'Ramus (СМДЛ Рамус)' },
  { id: 'synevo', name: 'Synevo (Синево)' },
  { id: 'bodimed', name: 'Bodimed (Бодимед)' },
  { id: 'lozenets', name: 'Lozenets Hospital (Лозенец)' },
  { id: 'acibadem', name: 'Acibadem City Clinic' },
  { id: 'other', name: 'Other lab (generic reader)' },
];

function detectLab(text) {
  if (/bodimed|бодимед/i.test(text)) return 'bodimed';
  if (/synevo|синево/i.test(text)) return 'synevo';
  if (/lozenet|лозенец/i.test(text)) return 'lozenets';
  if (/acibadem|аджибадем|test\/analyte/i.test(text)) return 'acibadem';
  if (/ramus|рамус|Blood\s+(?:[LH]\s+)?(?:MAPSS|C ?alculate)/i.test(text)) return 'ramus';
  return null;
}

/* ---- line-based reader: "name  value  [L|H]  unit  range ..." (Synevo, Bodimed, Lozenets, Acibadem, generic) ---- */
const MATERIAL = /^(?:EB|EP\*?|S|P|U|B|Blood|Serum|Кръв|WB)$/;
const FLAGTOK = /^(?:L|H|N|LL|HH|\*|↑|↓|L\*|H\*)$/;
function unitOk(t) {
  if (!t) return false;
  if (/%$/.test(t)) return true;
  if (/^(?:fl|pg)$/i.test(t)) return true;
  if (/^[x×]?10[\^°*·]\d{1,2}(\/\S{0,2})?$/.test(t)) return true;   // OCR can drop the "/l" of 10^12/l
  return /\//.test(t) && !t.startsWith('/') && t.length <= 12 && !/^\d{1,2}\/\d{1,2}\/\d{2,4}$/.test(t);
}
function parseLine(line) {
  const tk = line.replace(/\s+/g, ' ').trim().split(' ');
  for (let i = 1; i < tk.length; i++) {
    const m = tk[i].match(/^(\d+(?:[.,]\d+)?)$/);
    if (!m) continue;
    let j = i + 1;
    if (tk[j] && FLAGTOK.test(tk[j])) j++;
    if (!unitOk(tk[j])) continue;
    const nameTk = tk.slice(0, i);
    while (nameTk.length > 1 && MATERIAL.test(nameTk[nameTk.length - 1])) nameTk.pop();
    return { name: nameTk.join(' '), value: parseFloat(m[1].replace(',', '.')), unit: tk[j] };
  }
  return null;
}

/* fallback for rows whose unit was damaged (or lost) by OCR: "name value <junk> min - max" */
function parseLineLoose(line) {
  const tk = line.replace(/\s+/g, ' ').trim().split(' ');
  for (let i = 1; i < tk.length; i++) {
    const m = tk[i].match(/^(\d+(?:[.,]\d+)?)$/);
    if (!m) continue;
    const rest = tk.slice(i + 1).join(' ');
    if (!/^(?:\S+\s+){0,2}\d+(?:[.,]\d+)?\s*[-–—]\s*\d+(?:[.,]\d+)?/.test(rest)) continue;
    const nameTk = tk.slice(0, i);
    while (nameTk.length > 1 && MATERIAL.test(nameTk[nameTk.length - 1])) nameTk.pop();
    const name = nameTk.join(' ');
    if (!/[A-Za-zА-Яа-я]/.test(name) || name.length > 60) continue;
    const u = tk[i + 1] || '';
    return { name, value: parseFloat(m[1].replace(',', '.')), unit: /^[\d.,]+$/.test(u) ? '' : u };
  }
  return null;
}
function parseLines(lines) {
  const rows = [];
  for (const l of lines) { const r = parseLine(l) || parseLineLoose(l); if (r) rows.push(r); }
  return rows;
}

/* ---- Ramus: rows read as "name value unit min - max [L|H] Blood" in the PDF's own text order ---- */
function parseRamusFlat(rawText) {
  const t = rawText.replace(/\s+/g, ' ');
  const DELIM = /(MAPSS|C ?alculate\s*d|Abs\.? ?phot\s*ometry|Метод|Method|gss\.bg)/gi;
  const METH = /^\s*(MAPSS|C ?alculate\s*d|Abs\.? ?phot\s*ometry)/i;
  const NUM = '([\\d.,]+)\\s+(\\S+)\\s+([\\d.,]+)\\s*-\\s*([\\d.,]+)';
  const patterns = [new RegExp(NUM + '\\s+(?:[LH]\\s+)?Blood\\b', 'g'), new RegExp('\\bBlood\\s+(?:[LH]\\s+)?' + NUM, 'g')];
  for (const re of patterns) {
    const rows = []; let pos = 0, m;
    while ((m = re.exec(t))) {
      const prefix = t.slice(pos, m.index);
      let cut = 0; for (const d of prefix.matchAll(DELIM)) cut = d.index + d[0].length;
      const full = prefix.slice(cut).trim();
      pos = m.index + m[0].length;
      const mm = t.slice(pos).match(METH); if (mm) pos += mm[0].length;
      const i = full.lastIndexOf('/');
      const name = (i >= 0 ? full.slice(i + 1) : full).replace(/(?<=[A-Z]) (?=[A-Z])/g, '').replace(/\s+/g, ' ').trim();
      rows.push({ name, value: parseFloat(m[1].replace(',', '.')), unit: m[2] });
    }
    if (rows.length) return rows;
  }
  return [];
}

/* ---- the 17 markers: aliases are normalised (lower case, no spaces . - _) ---- */
const PARAM_GROUPS = [
  { title: '1. Червена кръвна редица', items: [
    { key: 'WBC', n: 1, code: 'WBC', name: 'Левкоцити', unit: 'G/L', min: 5, max: 8, low: 'дисфункция на костния мозък или хронична инфекция', high: 'активна инфекция', rule: '5–8: ок | <5: дисфункция на КМ / хрон. инфекция | >8: активна инфекция', al: ['wbc', 'wbccount', 'wbcabscount', 'левкоцити'] },
    { key: 'RBC', n: 2, code: 'RBC', name: 'Еритроцити', unit: 'T/L', min: 4.2, max: 5, low: 'анемия или дисфункция на костния мозък', high: 'дехидратация, хипоксия, липса на Б витамини', rule: '4.2–5: ок | <4.2: анемия / КМ | >5: дехидратация, хипоксия, липса на Б вит.', al: ['rbc', 'rbccount', 'rbcabscount', 'еритроцити'] },
    { key: 'HGB', n: 3, code: 'HGB', name: 'Хемоглобин', unit: 'g/L', min: 130, max: 160, low: 'анемия или дисфункция на костния мозък', high: 'дехидратация, полицитемия или липса на Б витамини', rule: '130–160: ок | <120: анемия / КМ | 120–129.9: гранично ниско | >160: дехидратация, полицитемия, липса на Б вит.', al: ['hgb', 'hb', 'hbg', 'hemoglobin', 'хемоглобин'] },
    { key: 'HCT', n: 4, code: 'HCT', name: 'Хематокрит', unit: 'L/L', min: 0.38, max: 0.45, low: 'анемия', high: 'дехидратация, полицитемия или липса на Б витамини', rule: '0.38–0.45: ок | <0.38: анемия | >0.45: дехидратация, полицитемия, липса на Б вит.', al: ['hct', 'hematocrit', 'хематокрит'] },
    { key: 'MCV', n: 5, code: 'MCV', name: 'Среден обем на еритроцитите', unit: 'fL', min: 88, max: 94, low: 'няма желязо (микроцитна анемия)', high: 'дефицит на Б9 и Б12 (макроцитоза)', rule: '88–94: ок | <88: няма желязо (микроцитна анемия) | >94: дефицит на Б9 и Б12 (макроцитоза)', al: ['mcv'] },
    { key: 'MCH', n: 6, code: 'MCH', name: 'Средно съдържание на Hb', unit: 'pg', min: 27, max: 33, low: 'няма желязо (микроцитна анемия)', high: 'дефицит на Б9 и Б12 (макроцитоза)', rule: '27–33 pg: ок | <27: няма желязо (микроцитна анемия) | >33: дефицит на Б9 и Б12 (макроцитоза)', al: ['mch'] },
	{ key: 'MCHC', n: 7, code: 'MCHC', name: 'Средна концентрация на Hb в еритроцитите', unit: 'g/L', min: 320, max: 360, low: 'няма желязо (микроцитна анемия)', high: 'дефицит на Б9 и Б12 (макроцитоза)', rule: '320–360 g/L: ок | <320: няма желязо (микроцитна анемия) | >360: дефицит на Б9 и Б12 (макроцитоза)', al: ['mchc', 'мснс'] },
    { key: 'RDW', n: 8, code: 'RDW-CV', name: 'Девиация на еритроцитното разпределение', unit: '%', min: 0, max: 13, low: 'ок', high: 'хронична анемия, дефицит на желязо/Б9/Б12, дисфункция на костния мозък и грешно синтезирани HGB вериги', rule: '≤ 13%: ок | > 13%: хронична анемия, дефицит на желязо/Б9/Б12, дисфункция на КМ и грешно синтезирани HGB вериги', al: ['rdwcv', 'rdw'] },
  ] },
  { title: '2. Тромбоцити', items: [
    { key: 'PLT', n: 9, code: 'PLT', name: 'Тромбоцити', unit: 'G/L', min: 180, max: 280, low: 'дисфункция на костния мозък', high: 'дехидратация', rule: '180–280: ок | <180: дисфункция на КМ | >280–300: гранично високо | >300: дехидратация', al: ['plt', 'pltcount', 'pltabscount', 'тромбоцити'] },
    { key: 'MPV', n: 10, code: 'MPV', name: 'Среден обем на тромбоцитите', unit: 'fL', min: 8, max: 12, low: 'дефицит на Б9, Б12, желязо', high: 'дисфункция на костния мозък поради липса на Б витамини', rule: '8–12: ок | <8: дефицит на Б9, Б12, желязо | >12: дисфункция на КМ поради липса на Б вит.', al: ['mpv'] },
    { key: 'PLCR', n: 11, code: 'P-LCR', name: 'Едри тромбоцити', unit: '%', min: 0, max: 30, low: 'ок', high: 'бактериална инфекция', rule: '≤ 30%: ок | > 30%: бактериална инфекция', al: ['plcr'] },
  ] },
  { title: '3. Диференциална кръвна картина (%)', items: [
    { key: 'NEU', n: 12, code: 'NEU %', name: 'Неутрофили %', unit: '%', min: 0, max: 60, low: 'ок', high: 'бактериална инфекция', rule: '≤ 60%: ок | > 60%: бактериална инфекция', al: ['neu%', 'ne%', 'neut%', 'neutrophils%', 'неутрофили%', 'gran%'], approx: ['gran%'] },
    { key: 'LYM', n: 13, code: 'LYM %', name: 'Лимфоцити %', unit: '%', min: 0, max: 30, low: 'ок', high: 'вирусна инфекция', rule: '≤ 30%: ок | > 30%: вирусна инфекция', al: ['lym%', 'ly%', 'lymph%', 'lymphocytes%', 'лимфоцити%'] },
    { key: 'MONO', n: 14, code: 'MONO %', name: 'Моноцити %', unit: '%', min: 0, max: 8, low: 'ок', high: 'херпесен вирус или системно възпаление', rule: '≤ 8%: ок | > 8%: херпесен вирус или системно възпаление', al: ['mon%', 'mono%', 'monocytes%', 'mo%', 'моноцити%'] },
    { key: 'EO', n: 15, code: 'EO %', name: 'Еозинофили %', unit: '%', min: 1, max: 3, low: 'под 1% (ниско / в рамките на долна граница)', high: 'алергия; хранителна нетолерантност, паразит, гъба, адренална недостатъчност', rule: '1–3%: ок | <1%: под 1% (ниско) | >3%: алергия, хран. нетолерантност, паразит, гъба, адренална недостатъчност', al: ['eos%', 'eo%', 'eosinophils%', 'еозинофили%'] },
    { key: 'BA', n: 16, code: 'BA %', name: 'Базофили %', unit: '%', min: 0, max: 1, low: 'ок', high: 'хистаминови реакции, паразит, гъба', rule: '≤ 1%: ок | > 1%: хистаминови реакции, паразит, гъба', al: ['bas%', 'ba%', 'baso%', 'basophils%', 'базофили%'] },
  ] },
  { title: '4. Възпалителни маркери', items: [
    { key: 'ESR', n: 17, code: 'СУЕ (ESR)', name: 'Скорост на утаяване на еритроцитите', unit: 'mm/h', min: 0, max: 8, low: 'ок', high: 'хронично възпаление', rule: '≤ 8 mm/h: ок | > 8 mm/h: хронично възпаление', al: ['суе', 'esr'] },
  ] },
];
const PARAMS = PARAM_GROUPS.flatMap((g) => g.items);

const norm = (s) => s.toLowerCase().replace(/[\s.\-_]/g, '');
function candidates(name) {
  const c = new Set([norm(name)]);
  for (const m of name.matchAll(/\(([^)]*)\)/g)) c.add(norm(m[1]));
  const noParen = name.replace(/\([^)]*\)/g, ' ').trim();
  c.add(norm(noParen));
  noParen.split('/').forEach((p) => c.add(norm(p)));
  c.delete('');
  return c;
}

function mapRows(rows) {
  const res = {};
  for (const pass of [false, true]) {            // exact names first, approximate ones (e.g. GRAN% for NEU%) second
    for (const r of rows) {
      const cand = candidates(r.name);
      for (const p of PARAMS) {
        if (res[p.key]) continue;
        const hit = p.al.find((a) => cand.has(a));
        if (!hit) continue;
        const approx = !!(p.approx && p.approx.includes(hit));
        if (approx !== pass) continue;
        let v = r.value;
        if (p.key === 'HGB' && /g\/d/i.test(r.unit)) v *= 10;
        if (p.key === 'HCT' && v > 1) v = Number((v / 100).toFixed(4));
        res[p.key] = { value: v, unit: r.unit, from: r.name, approx, note: approx ? 'approx. (granulocytes)' : '' };
      }
    }
  }
  return res;
}


/* ---- fill a missing % marker from the lab's absolute count: abs / WBC x 100 ---- */
const ABS_AL = {
  NEU: ['neuabscount', 'neu#', 'ne#', 'neut', 'neutanc', 'anc', 'neutrophils', 'neutabs', 'neuabs', 'gran', 'grancount'],
  LYM: ['lymabscount', 'lym#', 'ly#', 'lym', 'lymph', 'lymphocytes', 'lymabs'],
  MONO: ['monabscount', 'mon#', 'mono', 'monocytes', 'monabs'],
  EO: ['eosabscount', 'eo#', 'eos#', 'eo', 'eos', 'eosinophils', 'eosabs'],
  BA: ['basabscount', 'ba#', 'bas#', 'baso', 'bas', 'basophils', 'basabs'],
};
function deriveFromAbs(rows, found) {
  const wbc = found.WBC ? found.WBC.value : null;
  if (!wbc) return;
  for (const key in ABS_AL) {
    if (found[key]) continue;
    for (const r of rows) {
      if (!/\//.test(r.unit) || /%/.test(r.unit)) continue;
      const cand = candidates(r.name);
      if (!ABS_AL[key].some((a) => cand.has(a))) continue;
      found[key] = { value: Math.round((r.value / wbc) * 1000) / 10, unit: '%', from: r.name + ' ' + r.value + ' ÷ WBC ' + wbc, approx: false, note: 'calculated from the absolute count' };
      break;
    }
  }
}

/* choose lab + reader; returns { lab, rows, found } */
function extract(labChoice, lines, flat) {
  let lab = labChoice === 'auto' ? detectLab(flat) : labChoice;
  const readers = { ramus: () => parseRamusFlat(flat), lines: () => parseLines(lines) };
  const order = lab === 'ramus' ? ['ramus', 'lines'] : ['lines', 'ramus'];
  let best = null;
  for (const k of order) {
    const rows = readers[k]();
    const found = mapRows(rows);
    const n = Object.keys(found).length;
    if (!best || n > best.n) best = { rows, found, n, reader: k };
  }
  deriveFromAbs(best.rows, best.found);
  if (!lab) lab = best.reader === 'ramus' ? 'ramus' : 'other';
  return { lab, rows: best.rows, found: best.found, reader: best.reader };
}

/* ---- evaluation against the user's own rules ---- */
function evaluate(p, value, cfg) {
  if (value === null || value === undefined || Number.isNaN(value)) return { status: 'missing', badge: 'Не е открит', text: 'Няма отчетена стойност в този документ.' };
  const std = cfg.min === p.min && cfg.max === p.max;
  if (p.key === 'HGB' && std) {
    if (value < 120) return { status: 'low', badge: 'ПОД 120', text: cfg.low };
    if (value < 130) return { status: 'warn', badge: 'ГРАНИЧНО НИСКО', text: 'гранично ниско (под оптималните 130–160)' };
    if (value <= 160) return { status: 'ok', badge: 'ОК', text: 'ок' };
    return { status: 'high', badge: 'НАД 160', text: cfg.high };
  }
  if (p.key === 'PLT' && std) {
    if (value < 180) return { status: 'low', badge: 'ПОД 180', text: cfg.low };
    if (value <= 280) return { status: 'ok', badge: 'ОК', text: 'ок' };
    if (value <= 300) return { status: 'warn', badge: 'НАД 280', text: 'гранично високо / лека дехидратация (над 280)' };
    return { status: 'high', badge: 'НАД 300', text: cfg.high };
  }
  if (p.key === 'EO' && value < cfg.min) return { status: 'warn', badge: 'ПОД ' + cfg.min + '%', text: cfg.low };
  if (value < cfg.min) return { status: 'low', badge: 'ПОД ' + cfg.min, text: cfg.low };
  if (value > cfg.max) return { status: 'high', badge: 'НАД ' + cfg.max, text: cfg.high };
  return { status: 'ok', badge: 'ОК', text: 'ок' };
}

/* pdf.js text items (in stream order) -> visual lines */
function itemsToLines(items) {
  const lines = []; let cur = [], lastY = null;
  for (const it of items) {
    if (!it.str || !it.str.trim()) continue;
    const y = it.transform ? it.transform[5] : 0;
    if (lastY !== null && Math.abs(y - lastY) > 3) { lines.push(cur.join(' ')); cur = []; }
    cur.push(it.str.trim()); lastY = y;
  }
  if (cur.length) lines.push(cur.join(' '));
  return lines;
}


/* ===== UI ===== */
const STORAGE_KEY = 'lab_scanner_rules_v2';
const PDFJS_WORKER = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
const $ = (id) => document.getElementById(id);
const esc = (s) => String(s).replace(/[&<>"]/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]));

let rules = loadRules();
let measured = {};   // key -> { value, unit, from, approx }
let current = { lab: null, rows: [], text: '' };
let filter = 'all', openKey = null, busy = false;

function defaults() { const m = {}; for (const p of PARAMS) m[p.key] = { min: p.min, max: p.max, low: p.low, high: p.high }; return m; }
function loadRules() {
  const d = defaults();
  try { const s = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}'); for (const k in d) if (s[k]) Object.assign(d[k], s[k]); } catch (_) {}
  return d;
}
function saveRules() { try { localStorage.setItem(STORAGE_KEY, JSON.stringify(rules)); } catch (_) {} }

function banner(msg, type) {
  const el = $('banner');
  const cls = { error: 'bg-rose-50 border-rose-300 text-rose-900', warning: 'bg-amber-50 border-amber-300 text-amber-900', success: 'bg-emerald-50 border-emerald-300 text-emerald-900', info: 'bg-blue-50 border-blue-300 text-blue-900' }[type || 'info'];
  el.className = 'rounded-2xl p-4 text-sm font-medium border ' + cls;
  el.textContent = msg;
}
function hideBanner() { $('banner').className = 'hidden'; }
function status(msg, pct) {
  $('statusText').textContent = msg;
  const track = $('track');
  if (typeof pct === 'number') { track.classList.remove('hidden'); $('bar').style.width = Math.min(100, Math.round(pct)) + '%'; } else track.classList.add('hidden');
}

/* ---------- file handling ---------- */
function waitFor(getter, ms) {
  return new Promise((res) => { const t0 = Date.now(); (function tick() { const v = getter(); if (v || Date.now() - t0 > ms) res(v); else setTimeout(tick, 100); })(); });
}
async function ocrImage(src, label) {
  const T = await waitFor(() => window.Tesseract, 8000);
  if (!T) throw new Error('OCR could not be loaded (it needs an internet connection). Paste the text below instead.');
  const worker = await T.createWorker('eng', 1, { logger: (m) => { if (m.status === 'recognizing text') status('Reading ' + label + ' with OCR…', 25 + m.progress * 70); } });
  try {
    // page-segmentation mode 6 keeps every table row on its own line (the default splits the columns apart)
    await worker.setParameters({ tessedit_pageseg_mode: '6', preserve_interword_spaces: '1' });
    const r = await worker.recognize(src);
    return (r.data.text || '').trim();
  } finally { await worker.terminate(); }
}
async function padImage(file) {   // white border + upscale small screenshots: helps OCR keep the first/last rows
  try {
    const bmp = await createImageBitmap(file);
    const pad = 60, k = bmp.width < 1600 ? 1600 / bmp.width : 1;
    const w = Math.round(bmp.width * k), h = Math.round(bmp.height * k);
    const cv = document.createElement('canvas'); cv.width = w + pad * 2; cv.height = h + pad * 2;
    const ctx = cv.getContext('2d'); ctx.fillStyle = '#fff'; ctx.fillRect(0, 0, cv.width, cv.height); ctx.drawImage(bmp, pad, pad, w, h);
    return cv;
  } catch (_) { return file; }
}
async function readPdf(file) {
  const pdfjs = await waitFor(() => window.pdfjsLib, 8000);
  if (!pdfjs) throw new Error('The PDF library could not be loaded (it needs an internet connection).');
  pdfjs.GlobalWorkerOptions.workerSrc = PDFJS_WORKER;
  const doc = await pdfjs.getDocument({ data: new Uint8Array(await file.arrayBuffer()) }).promise;
  const lines = [], flat = []; let ocrUsed = false;
  for (let p = 1; p <= doc.numPages; p++) {
    status('Reading PDF page ' + p + ' of ' + doc.numPages + '…', 10 + (p / doc.numPages) * 40);
    const page = await doc.getPage(p);
    const items = (await page.getTextContent()).items;
    const pl = itemsToLines(items);
    if (pl.join('').replace(/\s+/g, '').length < 30) {            // scanned page -> OCR
      const vp = page.getViewport({ scale: 2 });
      const cv = document.createElement('canvas'); cv.width = vp.width; cv.height = vp.height;
      await page.render({ canvasContext: cv.getContext('2d'), viewport: vp }).promise;
      const t = await ocrImage(cv, 'page ' + p); ocrUsed = true;
      lines.push(...t.split('\n')); flat.push(t);
    } else { lines.push(...pl); flat.push(items.map((i) => i.str + (i.hasEOL ? '\n' : ' ')).join('')); }
  }
  return { lines, flat: flat.join('\n'), source: ocrUsed ? 'PDF + OCR' : 'PDF text' };
}
async function readFile(file) {
  const head = new Uint8Array(await file.slice(0, 4).arrayBuffer());
  const isPdf = String.fromCharCode(...head) === '%PDF' || /\.pdf$/i.test(file.name || '');
  if (isPdf) return readPdf(file);
  status('Reading image with OCR…', 20);
  const t = await ocrImage(await padImage(file), 'image');
  return { lines: t.split('\n'), flat: t, source: 'Image (OCR)' };
}
function analyse(lines, flat, source) {
  const r = extract($('labSelect').value, lines, flat);
  current = { lab: r.lab, rows: r.rows, text: flat, lines };
  measured = r.found;
  const labName = (LABS.find((l) => l.id === r.lab) || {}).name || r.lab;
  $('labBadge').textContent = 'Lab: ' + labName + ' • ' + source;
  $('labBadge').classList.remove('hidden');
  const n = Object.keys(r.found).length;
  if (n) { status('Done • found ' + n + ' of 16 markers', null); hideBanner(); }
  else { status('No markers found', null); banner('No markers were found. Try choosing the laboratory manually, or open "Extracted data" below to see what was read.', 'warning'); }
  render();
}
async function onFile(file) {
  if (!file || busy) return; busy = true; hideBanner();
  try { const o = await readFile(file); analyse(o.lines, o.flat, o.source); }
  catch (e) { console.error(e); status('Error', null); banner(e.message || 'The file could not be read.', 'error'); }
  finally { busy = false; }
}

/* ---------- rendering ---------- */
const STYLE = {
  ok: ['border-emerald-300 bg-emerald-50/40', 'bg-emerald-100 text-emerald-900 border-emerald-300', 'text-emerald-950', 'bg-emerald-100/70 border-emerald-300 text-emerald-950'],
  low: ['border-rose-300 bg-rose-50/50', 'bg-rose-100 text-rose-900 border-rose-300', 'text-rose-950', 'bg-rose-100/80 border-rose-300 text-rose-950'],
  warn: ['border-amber-300 bg-amber-50/50', 'bg-amber-100 text-amber-900 border-amber-300', 'text-amber-950', 'bg-amber-100/80 border-amber-300 text-amber-950'],
  missing: ['border-slate-200 bg-white', 'bg-slate-100 text-slate-500 border-slate-200', 'text-slate-400', 'bg-slate-50 border-slate-200 text-slate-500'],
};
STYLE.high = STYLE.low;

function render() {
  let ok = 0, alert = 0, warn = 0, found = 0;
  const ev = {};
  for (const p of PARAMS) {
    const m = measured[p.key]; ev[p.key] = evaluate(p, m ? m.value : null, rules[p.key]);
    const s = ev[p.key].status;
    if (s !== 'missing') found++;
    if (s === 'ok') ok++; else if (s === 'low' || s === 'high') alert++; else if (s === 'warn') warn++;
  }
  $('found').textContent = 'Found: ' + found + ' / 16';
  $('cOk').textContent = ok; $('cAlert').textContent = alert; $('cWarn').textContent = warn;
  $('tAbn').textContent = alert + warn; $('tOk').textContent = ok;

  const box = $('cards'); box.innerHTML = ''; let shown = 0;
  for (const g of PARAM_GROUPS) {
    const items = g.items.filter((p) => { const s = ev[p.key].status; return filter === 'all' || (filter === 'ok' ? s === 'ok' : (s === 'low' || s === 'high' || s === 'warn')); });
    if (!items.length) continue;
    const sec = document.createElement('section'); sec.className = 'space-y-3';
    sec.innerHTML = '<h3 class="text-xs font-bold uppercase tracking-wider text-slate-500 px-1">' + esc(g.title) + '</h3>';
    for (const p of items) {
      shown++;
      const m = measured[p.key], e = ev[p.key], c = rules[p.key], st = STYLE[e.status];
      const val = m ? m.value + ' ' + p.unit : '— ' + p.unit;
      const note = m ? '<span class="block text-[11px] font-mono text-slate-500 mt-0.5">' + esc(m.from) + (m.note ? ' • ' + esc(m.note) : '') + '</span>' : '';
      const card = document.createElement('article');
      card.className = 'rounded-2xl border p-4 shadow-sm space-y-3 ' + st[0];
      card.innerHTML =
        '<div class="flex items-start justify-between gap-3"><div class="min-w-0">' +
        '<div class="flex items-center gap-2 flex-wrap"><span class="inline-flex items-center justify-center w-5 h-5 rounded-md bg-slate-800 text-white text-[10px] font-bold">' + p.n + '</span>' +
        '<span class="text-sm font-extrabold text-slate-900">' + esc(p.code) + '</span><span class="text-xs font-medium text-slate-600">• ' + esc(p.name) + '</span></div>' +
        '<p class="text-[11px] text-slate-500 mt-1 leading-snug">' + esc(p.rule) + '</p></div>' +
        '<div class="text-right shrink-0 flex flex-col items-end gap-1"><span class="text-lg font-extrabold ' + st[2] + '">' + esc(val) + '</span>' + note +
        '<span class="px-2.5 py-0.5 rounded-lg text-[11px] font-bold border ' + st[1] + '">' + esc(e.badge) + '</span></div></div>' +
        '<div class="rounded-xl border px-3.5 py-2.5 text-sm font-bold ' + st[3] + '">' + esc(e.text) + '</div>' +
        '<button type="button" data-edit="' + p.key + '" class="text-xs font-semibold text-blue-700 hover:text-blue-900">' + (openKey === p.key ? 'Hide settings' : 'Manual value / edit rule') + '</button>' +
        (openKey === p.key ?
          '<form data-form="' + p.key + '" class="p-3 rounded-xl bg-white border border-slate-200 space-y-3"><div class="grid grid-cols-3 gap-2">' +
          fld('min', 'Min', c.min) + fld('max', 'Max', c.max) + fld('val', 'Value (' + p.unit + ')', m ? m.value : '') + '</div>' +
          '<div class="grid sm:grid-cols-2 gap-2">' + fld('low', 'Text when below min', c.low) + fld('high', 'Text when above max', c.high) + '</div>' +
          '<div class="text-right"><button class="px-3.5 py-2 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold">Save</button></div></form>' : '');
      sec.appendChild(card);
    }
    box.appendChild(sec);
  }
  if (!shown) box.innerHTML = '<div class="bg-white rounded-2xl p-6 text-center text-sm text-slate-500 border border-slate-200">Nothing to show here. Upload a lab report first.</div>';

  $('dbgRows').innerHTML = current.rows.length ? current.rows.map((r) => '<tr><td class="pr-3">' + esc(r.name) + '</td><td class="pr-3">' + esc(r.value) + '</td><td>' + esc(r.unit) + '</td></tr>').join('') : '<tr><td>—</td></tr>';
  $('dbgText').textContent = current.text || 'Nothing read yet.';
}
function fld(name, label, value) {
  return '<div><label class="block text-[11px] font-semibold text-slate-600 mb-1">' + esc(label) + '</label><input type="text" name="' + name + '" value="' + esc(value) + '" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-xs text-slate-900 focus:outline-none focus:ring-2 focus:ring-blue-500"></div>';
}

/* ---------- events ---------- */
$('labSelect').innerHTML = LABS.map((l) => '<option value="' + l.id + '">' + esc(l.name) + '</option>').join('');
$('labSelect').addEventListener('change', () => { if (current.text) analyse(current.lines, current.text, 'Re-read'); });
for (const id of ['fileIn', 'camIn']) $(id).addEventListener('change', (e) => { const f = e.target.files && e.target.files[0]; if (f) { onFile(f); e.target.value = ''; } });
$('pasteBtn').addEventListener('click', () => { const t = $('pasteIn').value.trim(); if (!t) return banner('Paste the text of a lab report first.', 'warning'); analyse(t.split('\n'), t, 'Pasted text'); });
$('clearBtn').addEventListener('click', () => { measured = {}; current = { lab: null, rows: [], text: '', lines: [] }; $('pasteIn').value = ''; $('labBadge').classList.add('hidden'); hideBanner(); status('Ready • choose a laboratory and upload a PDF or photo', null); render(); });
$('resetBtn').addEventListener('click', () => { rules = defaults(); saveRules(); openKey = null; render(); banner('All 16 rules were reset to your original values.', 'info'); });
document.querySelectorAll('.tab').forEach((b) => b.addEventListener('click', () => {
  filter = b.dataset.f;
  document.querySelectorAll('.tab').forEach((t) => { const on = t === b; t.classList.toggle('bg-blue-600', on); t.classList.toggle('text-white', on); t.classList.toggle('bg-slate-100', !on); t.classList.toggle('text-slate-700', !on); });
  render();
}));
$('cards').addEventListener('click', (e) => { const b = e.target.closest('[data-edit]'); if (!b) return; openKey = openKey === b.dataset.edit ? null : b.dataset.edit; render(); });
$('cards').addEventListener('submit', (e) => {
  const f = e.target.closest('[data-form]'); if (!f) return; e.preventDefault();
  const key = f.dataset.form, g = (n) => f.elements[n].value.trim().replace(',', '.');
  const mn = parseFloat(g('min')), mx = parseFloat(g('max'));
  if (Number.isNaN(mn) || Number.isNaN(mx) || mn > mx) return banner('Invalid limits: min must be a number not greater than max.', 'error');
  rules[key] = { min: mn, max: mx, low: f.elements.low.value.trim() || rules[key].low, high: f.elements.high.value.trim() || rules[key].high };
  saveRules();
  if (g('val') === '') delete measured[key];
  else { const v = parseFloat(g('val')); if (Number.isNaN(v) || v < 0) return banner('Invalid value.', 'error'); measured[key] = { value: v, unit: '', from: 'manual entry', approx: false }; }
  openKey = null; render(); hideBanner();
});
$('dbgBtn').addEventListener('click', () => { $('dbg').classList.toggle('hidden'); });
render();

  })();
  </script>
</body>
</html>
