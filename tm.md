
<!DOCTYPE html>
<html>
<head>
    <title>Task Manager</title>
    <style>
        body {
            font-family: Arial;
            background: #f2f2f2;
            text-align: center;
        }

        .container {
            width: 350px;
            margin: 80px auto;
            padding: 20px;
            background: white;
            border-radius: 10px;
        }

        input {
            padding: 10px;
            width: 65%;
        }

        button {
            padding: 10px;
            cursor: pointer;
            background: blue;
            color: white;
            border: none;
        }

        li {
            list-style: none;
            margin: 10px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .done {
            text-decoration: line-through;
            color: gray;
        }

        .delete {
            background: red;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Task Manager</h2>

    <input type="text" id="taskInput" placeholder="Enter task">
    <button onclick="addTask()">Add</button>

    <ul id="taskList"></ul>
</div>

<script>
    function addTask() {
        let input = document.getElementById("taskInput");
        let task = input.value.trim();

        if (task === "") {
            alert("Please enter a task!");
            return;
        }

        let li = document.createElement("li");

        let span = document.createElement("span");
        span.innerText = task;

        // Mark task as completed
        span.onclick = function() {
            span.classList.toggle("done");
        };

        // Delete button
        let del = document.createElement("button");
        del.innerText = "Delete";
        del.className = "delete";

        del.onclick = function() {
            li.remove();
        };

        li.appendChild(span);
        li.appendChild(del);

        document.getElementById("taskList").appendChild(li);

        input.value = "";
    }
</script>

</body>
</html>
