# Ex.06 Design of a Standard Calculator
## Date:03-12-26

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
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f2f1e9">
  <title>Daylight Calculator</title>
  <style>
    :root {
      color-scheme: light;
      font-family: "Segoe UI", ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      background: #f2f1e9;
      color: #222b26;
      font-synthesis: none;
    }

    * { box-sizing: border-box; }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      padding: 32px 20px;
      background:
        radial-gradient(ellipse at 14% 12%, rgba(232, 174, 105, .2), transparent 34%),
        radial-gradient(ellipse at 90% 86%, rgba(90, 139, 113, .16), transparent 38%),
        #f2f1e9;
    }

    .calculator {
      width: min(100%, 390px);
      padding: 25px;
      border: 1px solid #e6e3d8;
      border-radius: 30px;
      background: #fbfaf6;
      box-shadow: 0 24px 70px rgba(48, 57, 48, .13), 0 3px 10px rgba(48, 57, 48, .05);
    }

    .heading {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin: 1px 2px 22px;
    }

    .brand {
      color: #55725f;
      font-size: 11px;
      font-weight: 750;
      letter-spacing: .16em;
    }

    h1 { margin: 0; font-size: 16px; font-weight: 700; letter-spacing: -.025em; }
    .subtitle { margin: 4px 0 0; color: #81877d; font-size: 12px; }
    .edition {
      padding: 7px 10px;
      border: 1px solid #e9e5d9;
      border-radius: 999px;
      color: #7d8277;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: .08em;
      white-space: nowrap;
    }

    .screen {
      min-height: 136px;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      align-items: flex-end;
      overflow: hidden;
      margin-bottom: 18px;
      padding: 17px 18px 19px;
      border: 1px solid #29382f;
      border-radius: 20px;
      background: #29382f;
      text-align: right;
      box-shadow: inset 0 1px 0 rgba(255,255,255,.07);
    }

    .expression {
      min-height: 22px;
      max-width: 100%;
      overflow: hidden;
      color: #b7c4b8;
      font-size: 13px;
      font-variant-numeric: tabular-nums;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .display {
      max-width: 100%;
      overflow: hidden;
      color: #fbfaf4;
      font-size: clamp(38px, 12vw, 50px);
      font-variant-numeric: tabular-nums;
      font-weight: 450;
      letter-spacing: -.055em;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .keys {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 9px;
    }

    button {
      min-width: 0;
      min-height: 58px;
      border: 1px solid #eeece4;
      border-radius: 18px;
      background: #f2f0e9;
      color: #303a33;
      cursor: pointer;
      font: inherit;
      font-size: 19px;
      font-weight: 600;
      transition: background .15s ease, border-color .15s ease, transform .15s ease, box-shadow .15s ease;
    }

    button:hover {
      border-color: #d8d9cc;
      background: #e9e8dd;
      box-shadow: 0 3px 8px rgba(48, 57, 48, .06);
    }
    button:active { transform: translateY(1px) scale(.97); }
    button:focus-visible { outline: 3px solid #d69a58; outline-offset: 2px; }
    button.utility {
      border-color: #e8dfcb;
      background: #eee8d8;
      color: #786548;
    }
    button.utility:hover { background: #e6dcc5; }
    button.operator {
      border-color: #dce5dc;
      background: #e5ece4;
      color: #55725f;
      font-size: 22px;
    }
    button.operator:hover { background: #d9e5d9; }
    button.equals {
      border-color: #d88b4d;
      background: #d88b4d;
      color: #fffaf1;
      font-size: 22px;
      box-shadow: 0 5px 12px rgba(176, 103, 47, .2);
    }
    button.equals:hover {
      border-color: #c97b3e;
      background: #c97b3e;
    }

    .hint {
      margin: 17px 0 0;
      color: #92958b;
      font-size: 11px;
      text-align: center;
    }

    @media (max-width: 420px) {
      .calculator { padding: 20px; border-radius: 26px; }
      .keys { gap: 8px; }
      button { min-height: 55px; border-radius: 16px; }
    }

    @media (max-width: 340px) {
      .calculator { padding: 16px; }
      button { min-height: 51px; }
    }
  </style>
</head>
<body>
  <main class="calculator" aria-label="Calculator">
    <header class="heading">
      <div>
        <h1>Daylight</h1>
        <p class="subtitle">A little clarity for the numbers</p>
      </div>
      <div>
        <div class="brand" aria-hidden="true">CALC / 01</div>
      </div>
      <span class="edition" aria-hidden="true">STANDARD</span>
    </header>

    <section class="screen" aria-live="polite" aria-atomic="true">
      <div class="expression" id="expression"></div>
      <output class="display" id="display" aria-label="Result">0</output>
    </section>

    <section class="keys" aria-label="Calculator keys">
      <button class="utility" data-action="clear" aria-label="Clear">AC</button>
      <button class="utility" data-action="sqrt" aria-label="Square root">√</button>
      <button class="utility" data-action="percent" aria-label="Percent">%</button>
      <button class="operator" data-operator="/" aria-label="Divide">÷</button>

      <button data-digit="7">7</button>
      <button data-digit="8">8</button>
      <button data-digit="9">9</button>
      <button class="operator" data-operator="*" aria-label="Multiply">×</button>

      <button data-digit="4">4</button>
      <button data-digit="5">5</button>
      <button data-digit="6">6</button>
      <button class="operator" data-operator="-" aria-label="Subtract">−</button>

      <button data-digit="1">1</button>
      <button data-digit="2">2</button>
      <button data-digit="3">3</button>
      <button class="operator" data-operator="+" aria-label="Add">+</button>

      <button class="utility" data-action="sign" aria-label="Change sign">±</button>
      <button data-digit="0">0</button>
      <button data-action="decimal" aria-label="Decimal point">.</button>
      <button class="equals" data-action="equals" aria-label="Equals">=</button>
    </section>
    <p class="hint">Use your keyboard or click the keys</p>
  </main>

  <script>
    const display = document.querySelector("#display");
    const expression = document.querySelector("#expression");
    let currentValue = "0";
    let storedValue = null;
    let pendingOperator = null;
    let replaceCurrent = false;

    const symbols = { "+": "+", "-": "−", "*": "×", "/": "÷" };

    function render() {
      display.textContent = currentValue;
    }

    function formatResult(value) {
      if (!Number.isFinite(value)) {
        throw new Error("Result is outside the supported range.");
      }
      return String(Number(value.toPrecision(12)));
    }

    function calculate(left, right, operator) {
      if (operator === "/" && right === 0) {
        throw new Error("Cannot divide by zero");
      }
      const operations = {
        "+": () => left + right,
        "-": () => left - right,
        "*": () => left * right,
        "/": () => left / right
      };
      return formatResult(operations[operator]());
    }

    function showError(message) {
      currentValue = message;
      storedValue = null;
      pendingOperator = null;
      replaceCurrent = true;
      expression.textContent = "";
      render();
    }

    function inputDigit(digit) {
      if (replaceCurrent || currentValue === "0") {
        currentValue = digit;
        replaceCurrent = false;
      } else if (currentValue.length < 14) {
        currentValue += digit;
      }
      render();
    }

    function inputDecimal() {
      if (replaceCurrent) {
        currentValue = "0";
        replaceCurrent = false;
      }
      if (!currentValue.includes(".")) {
        currentValue += ".";
      }
      render();
    }

    function chooseOperator(operator) {
      if (pendingOperator && !replaceCurrent) {
        try {
          currentValue = calculate(storedValue, Number(currentValue), pendingOperator);
        } catch (error) {
          showError(error.message);
          return;
        }
      }
      storedValue = Number(currentValue);
      pendingOperator = operator;
      replaceCurrent = true;
      expression.textContent = `${currentValue} ${symbols[operator]}`;
      render();
    }

    function evaluate() {
      if (!pendingOperator || storedValue === null || replaceCurrent) return;
      const left = storedValue;
      const right = Number(currentValue);
      const operator = pendingOperator;
      try {
        currentValue = calculate(left, right, operator);
        expression.textContent = `${left} ${symbols[operator]} ${right} =`;
        storedValue = null;
        pendingOperator = null;
        replaceCurrent = true;
        render();
      } catch (error) {
        showError(error.message);
      }
    }

    function performAction(action) {
      if (action === "clear") {
        currentValue = "0";
        storedValue = null;
        pendingOperator = null;
        replaceCurrent = false;
        expression.textContent = "";
      } else if (action === "backspace") {
        if (replaceCurrent || currentValue.startsWith("Cannot")) return;
        currentValue = currentValue.length > 1 ? currentValue.slice(0, -1) : "0";
        if (currentValue === "-") currentValue = "0";
      } else if (action === "sign") {
        if (currentValue !== "0" && !currentValue.startsWith("Cannot")) {
          currentValue = String(-Number(currentValue));
        }
      } else if (action === "percent") {
        if (!currentValue.startsWith("Cannot")) {
          currentValue = formatResult(Number(currentValue) / 100);
        }
      } else if (action === "sqrt") {
        if (Number(currentValue) < 0) {
          showError("Invalid input");
          return;
        }
        expression.textContent = `√(${currentValue})`;
        currentValue = formatResult(Math.sqrt(Number(currentValue)));
        replaceCurrent = true;
      } else if (action === "decimal") {
        inputDecimal();
        return;
      } else if (action === "equals") {
        evaluate();
        return;
      }
      render();
    }

    document.querySelector(".keys").addEventListener("click", (event) => {
      const button = event.target.closest("button");
      if (!button) return;
      if (button.dataset.digit !== undefined) inputDigit(button.dataset.digit);
      else if (button.dataset.operator) chooseOperator(button.dataset.operator);
      else if (button.dataset.action) performAction(button.dataset.action);
    });

    document.addEventListener("keydown", (event) => {
      if (/^\d$/.test(event.key)) inputDigit(event.key);
      else if (event.key === ".") inputDecimal();
      else if (["+", "-", "*", "/"].includes(event.key)) chooseOperator(event.key);
      else if (event.key === "Enter" || event.key === "=") evaluate();
      else if (event.key === "Backspace") performAction("backspace");
      else if (event.key === "Escape") performAction("clear");
      else return;
      event.preventDefault();
    });

    render();
  </script>
</body>
</html>

```
## OUTPUT:
![alt text](image-1.png)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
