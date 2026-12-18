
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quiz App</title>

    <style>
        body {
            font-family: Arial;
            background: #f1f5f9;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background: white;
            padding: 25px;
            width: 350px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        h2 {
            text-align: center;
        }

        .option {
            display: block;
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            background: #e2e8f0;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            text-align: left;
        }

        .option:hover {
            background: #cbd5e1;
        }

        .selected {
            background: #93c5fd;
        }

        button {
            padding: 10px;
            background: #2563eb;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        #nextBtn {
            width: 100%;
            margin-top: 15px;
        }

        #result {
            text-align: center;
            font-weight: bold;
        }
    </style>
</head>

<body>

<div class="container">
    <h2>JavaScript Quiz</h2>

    <p id="question"></p>

    <div id="options"></div>

    <p id="result"></p>

    <button id="nextBtn" onclick="nextQuestion()">Next</button>
</div>

<script>

    let questions = [
        {
            question: "Which keyword declares a variable?",
            options: ["print", "let", "echo", "display"],
            answer: "let"
        },
        {
            question: "Which language is used for web styling?",
            options: ["HTML", "JavaScript", "CSS", "Python"],
            answer: "CSS"
        },
        {
            question: "Which method selects an element by ID?",
            options: ["querySelector", "getElementById", "getClass", "selectId"],
            answer: "getElementById"
        },
        {
            question: "Which operator checks strict equality?",
            options: ["=", "==", "===", "!="],
            answer: "==="
        },
        {
            question: "Which method adds an element to an array?",
            options: ["pop()", "push()", "shift()", "remove()"],
            answer: "push()"
        }
    ];

    let currentQuestion = 0;
    let score = 0;
    let selectedAnswer = "";

    function loadQuestion() {
        let q = questions[currentQuestion];

        document.getElementById("question").textContent =
            (currentQuestion + 1) + ". " + q.question;

        let optionsDiv = document.getElementById("options");
        optionsDiv.innerHTML = "";

        selectedAnswer = "";
        document.getElementById("result").textContent = "";

        q.options.forEach(function(option) {
            let btn = document.createElement("button");

            btn.textContent = option;
            btn.className = "option";

            btn.onclick = function() {
                selectedAnswer = option;

                document.querySelectorAll(".option").forEach(function(b) {
                    b.classList.remove("selected");
                });

                btn.classList.add("selected");
            };

            optionsDiv.appendChild(btn);
        });

        document.getElementById("nextBtn").textContent =
            currentQuestion === questions.length - 1 ? "Finish Quiz" : "Next";
    }

    function nextQuestion() {

        if (selectedAnswer === "") {
            alert("Please select an answer!");
            return;
        }

        if (selectedAnswer === questions[currentQuestion].answer) {
            score++;
        }

        currentQuestion++;

        if (currentQuestion < questions.length) {
            loadQuestion();
        } else {
            showResult();
        }
    }

    function showResult() {
        document.querySelector(".container").innerHTML = `
            <h2>Quiz Completed!</h2>
            <h3 id="result">Your Score: ${score}/${questions.length}</h3>
            <button onclick="location.reload()">Restart Quiz</button>
        `;
    }

    loadQuestion();

</script>

</body>
</html>
