
<!DOCTYPE html>
<html>
<head>
    <title>Dark Light Mode</title>

    <style>
        body {
            background: white;
            color: black;
            font-family: Arial;
            text-align: center;
            transition: 0.3s;
            padding: 50px;
        }

        .dark {
            background: #222;
            color: white;
        }

        button {
            padding: 12px 20px;
            cursor: pointer;
            border: none;
            border-radius: 5px;
        }
    </style>
</head>
<body>

    <h1>Dark / Light Mode</h1>
    <p>Click the button to change theme.</p>

    <button onclick="changeMode()" id="btn">
        Dark Mode
    </button>

    <script>
        function changeMode() {
            document.body.classList.toggle("dark");

            let btn = document.getElementById("btn");

            if (document.body.classList.contains("dark")) {
                btn.innerText = "Light Mode";
            } else {
                btn.innerText = "Dark Mode";
            }
        }
    </script>

</body>
</html>
