
<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #eee;
        }

        .calculator {
            width: 280px;
            margin: 80px auto;
            padding: 20px;
            background: #222;
            border-radius: 10px;
        }

        input {
            width: 90%;
            padding: 15px;
            margin-bottom: 15px;
            font-size: 22px;
            text-align: right;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 3px;
            font-size: 18px;
            cursor: pointer;
        }
    </style>
</head>

<body>

<div class="calculator">

    <h2 style="color:white">Calculator</h2>

    <input type="text" id="display" readonly>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="addValue('/')">/</button>
    <button onclick="addValue('*')">*</button>
    <button onclick="addValue('-')">-</button>

    <br>

    <button onclick="addValue('7')">7</button>
    <button onclick="addValue('8')">8</button>
    <button onclick="addValue('9')">9</button>
    <button onclick="addValue('+')">+</button>

    <br>

    <button onclick="addValue('4')">4</button>
    <button onclick="addValue('5')">5</button>
    <button onclick="addValue('6')">6</button>
    <button onclick="addValue('.')">.</button>

    <br>

    <button onclick="addValue('1')">1</button>
    <button onclick="addValue('2')">2</button>
    <button onclick="addValue('3')">3</button>
    <button onclick="calculate()">=</button>

    <br>

    <button onclick="addValue('0')">0</button>

</div>

<script>

    let display = document.getElementById("display");

    function addValue(value) {
        display.value += value;
    }

    function clearDisplay() {
        display.value = "";
    }

    function calculate() {
        try {
            display.value = eval(display.value);
        }
        catch {
            display.value = "Error";
        }
    }

</script>

</body>
</html>
