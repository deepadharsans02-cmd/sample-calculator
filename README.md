<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            margin-top: 100px;
        }

        .calculator {
            width: 300px;
            margin: auto;
            padding: 20px;
            border: 2px solid black;
            border-radius: 10px;
        }

        input, select, button {
            padding: 10px;
            margin: 5px;
        }

        button {
            cursor: pointer;
        }

        #result {
            font-size: 25px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <div class="calculator">

        <h1>Calculator</h1>

        <input type="number" id="num1" placeholder="Enter first number">

        <input type="number" id="num2" placeholder="Enter second number">

        <br>

        <select id="operation">
            <option value="add">+</option>
            <option value="subtract">−</option>
            <option value="multiply">×</option>
            <option value="divide">÷</option>
        </select>

        <button onclick="calculate()">Calculate</button>

        <div id="result">Result: 0</div>

    </div>

    <script>

        function calculate() {

            let num1 = Number(document.getElementById("num1").value);
            let num2 = Number(document.getElementById("num2").value);
            let operation = document.getElementById("operation").value;

            let result;

            if (operation === "add") {
                result = num1 + num2;
            }
            else if (operation === "subtract") {
                result = num1 - num2;
            }
            else if (operation === "multiply") {
                result = num1 * num2;
            }
            else if (operation === "divide") {

                if (num2 === 0) {
                    result = "Cannot divide by zero";
                }
                else {
                    result = num1 / num2;
                }
            }

            document.getElementById("result").innerText =
                "Result: " + result;
        }

    </script>

</body>
</html>
