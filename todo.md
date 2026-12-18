
<!DOCTYPE html>
<html>
<head>
  <title>Todo List</title>
  <style>
    body {
      font-family: Arial;
      background: #f2f2f2;
      display: flex;
      justify-content: center;
      padding: 50px;
    }

    .container {
      background: white;
      padding: 20px;
      width: 350px;
      border-radius: 10px;
    }

    input {
      padding: 10px;
      width: 65%;
    }

    button {
      padding: 10px;
      cursor: pointer;
    }

    li {
      margin: 12px 0;
      display: flex;
      justify-content: space-between;
    }

    .completed {
      text-decoration: line-through;
      color: gray;
    }
  </style>
</head>

<body>
  <div class="container">
    <h2>My Todo List</h2>

    <input type="text" id="taskInput" placeholder="Enter a task">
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
      span.textContent = task;

      // Mark task as completed
      span.onclick = function() {
        span.classList.toggle("completed");
      };

      // Delete button
      let deleteBtn = document.createElement("button");
      deleteBtn.textContent = "Delete";

      deleteBtn.onclick = function() {
        li.remove();
      };

      li.appendChild(span);
      li.appendChild(deleteBtn);

      document.getElementById("taskList").appendChild(li);

      input.value = "";
    }
  </script>
</body>
</html>
