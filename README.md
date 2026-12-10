# Ex.06 Design of a Standard Calculator
## Date:08/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
---
```
index.html
```
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JavaScript Calculator</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<main class="calc" aria-label="Calculator">
  <div class="screen" aria-live="polite">
    <div class="expr" id="expr"></div>
    <div class="result" id="result">0</div>
  </div>
  <div class="keys">
    <button class="clear" data-act="clear">C</button>
    <button class="del" data-act="del">DEL</button>
    <button class="op" data-op="÷">÷</button>
    <button class="op" data-op="×">×</button>
    <button data-num="7">7</button>
    <button data-num="8">8</button>
    <button data-num="9">9</button>
    <button class="op" data-op="−">−</button>
    <button data-num="4">4</button>
    <button data-num="5">5</button>
    <button data-num="6">6</button>
    <button class="op" data-op="+">+</button>
    <button data-num="1">1</button>
    <button data-num="2">2</button>
    <button data-num="3">3</button>
    <button class="eq" data-act="eq">=</button>
    <button class="zero" data-num="0">0</button>
    <button data-num=".">.</button>
  </div>
</main>
<script src="script.js"></script>
</body>
</html>
```
```
style.css
```
```
:root{--bg:#1d2b3a;--body:#12202d;--screen:#e9f1e4;--ink:#12202d;--key:#2b3f52;--keytext:#f2f5f7;--op:#f0a73a;--optext:#2a1a00;--clear:#d9534f;--eq:#3bb08f;--eqtext:#06241b}
@media (prefers-color-scheme: light){:root{--bg:#dfe7ee}}
:root[data-theme="dark"]{--bg:#1d2b3a}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--bg);display:flex;align-items:center;justify-content:center;font-family:"Trebuchet MS","Segoe UI",system-ui,sans-serif;padding:env(safe-area-inset-top,0px) 12px env(safe-area-inset-bottom,0px)}
.calc{width:100%;max-width:340px;background:var(--body);border-radius:22px;padding:18px;box-shadow:0 18px 40px rgba(0,0,0,.35)}
.screen{background:var(--screen);color:var(--ink);border-radius:12px;padding:12px 14px;min-height:92px;text-align:right;display:flex;flex-direction:column;justify-content:flex-end;overflow:hidden;margin-bottom:16px;box-shadow:inset 0 2px 6px rgba(0,0,0,.25)}
.expr{font-size:15px;min-height:20px;opacity:.65;word-break:break-all}
.result{font-size:34px;font-weight:700;font-family:"Courier New",monospace;word-break:break-all}
.result.error{color:#b3261e;font-size:22px}
.keys{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
button{font:inherit;font-size:20px;font-weight:600;border:0;border-radius:12px;padding:16px 0;background:var(--key);color:var(--keytext);cursor:pointer;transition:transform .08s,filter .15s}
button:hover{filter:brightness(1.15)}
button:active{transform:scale(.95)}
button:focus-visible{outline:3px solid #fff;outline-offset:2px}
.op{background:var(--op);color:var(--optext)}
.clear{background:var(--clear);color:#fff}
.del{background:#6b7c8c;color:#fff}
.eq{background:var(--eq);color:var(--eqtext);grid-row:span 2}
.zero{grid-column:span 2}
```
```
script.js
```
```
let current = "0";      // number being typed
let previous = null;    // stored first operand
let operator = null;    // pending operator
let justEvaluated = false;
let hasError = false;

const exprEl = document.getElementById("expr");
const resultEl = document.getElementById("result");

function update() {
  resultEl.textContent = current;
  resultEl.classList.toggle("error", hasError);
  exprEl.textContent = previous !== null && operator ? previous + " " + operator : "";
}

function clearAll() {
  current = "0"; previous = null; operator = null;
  justEvaluated = false; hasError = false;
  update();
}

function inputNumber(n) {
  if (hasError) clearAll();
  if (justEvaluated) { current = "0"; justEvaluated = false; }
  if (n === ".") {
    if (current.includes(".")) return;
    current += ".";
  } else {
    current = current === "0" ? n : current + n;
  }
  update();
}

function deleteLast() {
  if (hasError) { clearAll(); return; }
  if (justEvaluated) return;
  current = current.length > 1 ? current.slice(0, -1) : "0";
  if (current === "-") current = "0";
  update();
}

function calculate(a, b, op) {
  a = parseFloat(a); b = parseFloat(b);
  switch (op) {
    case "+": return a + b;
    case "−": return a - b;
    case "×": return a * b;
    case "÷": return b === 0 ? null : a / b;
  }
}

function format(n) {
  return String(parseFloat(n.toPrecision(12)));
}

function showError(msg) {
  current = msg; previous = null; operator = null; hasError = true;
  update();
}

function chooseOperator(op) {
  if (hasError) return;
  if (operator && !justEvaluated && previous !== null) {
    const res = calculate(previous, current, operator);
    if (res === null) { showError("Cannot divide by zero"); return; }
    previous = format(res);
  } else {
    previous = current;
  }
  operator = op;
  current = previous;
  justEvaluated = true; // next digit starts a new number
  update();
}

function equals() {
  if (hasError || operator === null || previous === null) return;
  const full = previous + " " + operator + " " + current + " =";
  const res = calculate(previous, current, operator);
  if (res === null) { showError("Cannot divide by zero"); return; }
  current = format(res);
  previous = null; operator = null; justEvaluated = true;
  update();
  exprEl.textContent = full;
}

document.querySelector(".keys").addEventListener("click", (e) => {
  const b = e.target.closest("button");
  if (!b) return;
  if (b.dataset.num !== undefined) inputNumber(b.dataset.num);
  else if (b.dataset.op) chooseOperator(b.dataset.op);
  else if (b.dataset.act === "clear") clearAll();
  else if (b.dataset.act === "del") deleteLast();
  else if (b.dataset.act === "eq") equals();
});

document.addEventListener("keydown", (e) => {
  const k = e.key;
  if (/^[0-9.]$/.test(k)) inputNumber(k);
  else if (k === "+") chooseOperator("+");
  else if (k === "-") chooseOperator("−");
  else if (k === "*") chooseOperator("×");
  else if (k === "/") { e.preventDefault(); chooseOperator("÷"); }
  else if (k === "Enter" || k === "=") { e.preventDefault(); equals(); }
  else if (k === "Backspace") deleteLast();
  else if (k === "Escape" || k.toLowerCase() === "c") clearAll();
});
update();
```
---
## OUTPUT:
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/e3edd6ac-eab3-4159-8bc2-b3fd8235e372" />
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/8a4e790c-636d-47dd-8295-e947b6e44077" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
