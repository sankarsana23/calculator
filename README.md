# Ex.No:06 JavaScript Calculator
## Date:26/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
calc.html

<head>
    <title>CASIO Calculator</title>
    <link rel="stylesheet" href="cstyle.css">

    <script>
        function Append(x)
        {
            document.getElementById('display').value+=x;
        }

        function Result()
        {
        var expr=document.getElementById('display').value;
        var result=eval(expr);
        document.getElementById('display').value=result;
        }
    </script>
</head>

<body>
    <center>
    <h1 bg-color = black >SANKARSANA AGM - [26014567]</h2>
    </center>
<div class="calculator">
    <h2>CASIO</h2>
    <p>ELECTRONIC CALCULATOR</p>

    <input type="text" id="display" readonly>

    <br><br>

    <button onclick="Append()" class="red">AC</button>
    <button onclick="Append()" class="red">DEL</button>
    <button onclick="Append('%')" class="red">%</button>
    <button onclick="Append('/')" class="orange">/</button>

    <br><br>

    <button onclick="Append('7')">7</button>
    <button onclick="Append('8')">8</button>
    <button onclick="Append('9')">9</button>
    <button onclick="Append('*')" class="orange">x</button>

    <br><br>

    <button onclick="Append('4')">4</button>
    <button onclick="Append('5')">5</button>
    <button onclick="Append('6')">6</button>
    <button onclick="Append('-')" class="orange">-</button>

    <br><br>

    <button onclick="Append('1')">1</button>
    <button onclick="Append('2')">2</button>
    <button onclick="Append('3')">3</button>
    <button onclick="Append('+')" class="orange">+</button>

    <br><br>

    <button onclick="Append('00')">00</button>
    <button onclick="Append('0')">0</button>
    <button onclick="Append('.')">.</button>
    <button onclick="Result()" class="green">=</button>

</div>

</body>
</html>

cstyle.css

body {
    background-color: lightblue;
    text-align: center;
}

.calculator {
    background-color: black;
    width: 310px;
    padding: 25px;
    margin: 50px auto;
    border: 3px solid gray;
    border-radius: 35px;
    box-shadow: 5px 8px 12px gray;
}

h2 {
    color: white;
    text-align: left;
    margin-left: 15px;
}

p {
    color: silver;
    font-size: 10px;
    text-align: left;
    margin-left: 15px;
}

#display {
    width: 280px;
    height: 55px;
    background-color: lightyellow;
    font-size: 25px;
    text-align: right;
    border: 3px solid gray;
    border-radius: 8px;
    margin-bottom: 5px;
}

button {
    width: 62px;
    height: 52px;
    font-size: 18px;
    font-weight: bold;
    border-radius: 12px;
    border: 2px solid gray;
    background-color: lightgray;
    box-shadow: 2px 3px 3px black;
}

.red {
    background-color: gray;
    color: white;
}

.orange {
    background-color: darkgoldenrod;
    color: white;
}

.green {
    background-color: forestgreen;
    color: white;
}
```


## OUTPUT

<img width="2096" height="1184" alt="image" src="https://github.com/user-attachments/assets/2d96b369-b29d-4a42-9e5e-6675224128e9" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
