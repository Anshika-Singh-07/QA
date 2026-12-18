
<!DOCTYPE html>
<html>
<head>
    <title>Password Strength Checker</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #f2f2f2;
            padding: 60px;
        }

        .container {
            background: white;
            padding: 25px;
            width: 320px;
            margin: auto;
            border-radius: 10px;
        }

        input {
            padding: 12px;
            width: 85%;
            margin: 15px 0;
        }

        #result {
            font-weight: bold;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Password Checker</h2>

    <input type="password" id="pass"
           placeholder="Enter password"
           oninput="checkPassword()">

    <p id="result"></p>
</div>

<script>
    function checkPassword() {

        let password = document.getElementById("pass").value;
        let result = document.getElementById("result");

        let score = 0;

        if (password.length >= 8)
            score++;

        if (/[A-Z]/.test(password))
            score++;

        if (/[a-z]/.test(password))
            score++;

        if (/[0-9]/.test(password))
            score++;

        if (/[^A-Za-z0-9]/.test(password))
            score++;

        if (password.length === 0) {
            result.innerText = "";
        }
        else if (score <= 2) {
            result.innerText = "Weak Password";
            result.style.color = "red";
        }
        else if (score <= 4) {
            result.innerText = "Medium Password";
            result.style.color = "orange";
        }
        else {
            result.innerText = "Strong Password";
            result.style.color = "green";
        }
    }
</script>

</body>
</html>
