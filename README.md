# Ex03 To-Do List using JavaScript
## Date: 07/12/2026

## AIM
To create a To-do Application with all features using JavaScript.

## ALGORITHM
### STEP 1
Build the HTML structure (index.html).

### STEP 2
Style the App (style.css).

### STEP 3
Plan the features the To-Do App should have.

### STEP 4
Create a To-do application using Javascript.

### STEP 5
Add functionalities.

### STEP 6
Test the App.

### STEP 7
Open the HTML file in a browser to check layout and functionality.

### STEP 8
Fix styling issues and refine content placement.

### STEP 9
Deploy the website.

### STEP 10
Upload to GitHub Pages for free hosting.

## PROGRAM
### index.html
```.html

<!DOCTYPE html>
<html>
<head>
    <title>To-Do List</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h2>My To-Do List</h2>
        <div class="input-box">
            <input type="text" id="task" placeholder="Enter a task">
            <button onclick="addTask()">Add</button>
        </div>
        <ul id="taskList"></ul>
    </div>
    <script src="script.js"></script>
</body>
</html>

```

### style.css
```.css

body {
    font-family: Arial;
    background: #e3f2fd;
    display: flex;
    justify-content: center;
    padding-top: 80px;
}
.container {
    background: white;
    padding: 25px;
    width: 350px;
    border-radius: 10px;
}
h2 {
    text-align: center;
}
.input-box {
    display: flex;
    gap: 5px;
}
input {
    padding: 10px;
    flex: 1;
}
button {
    padding: 10px;
    background: #2196f3;
    color: white;
    border: none;
    cursor: pointer;
}
li {
    padding: 10px;
    margin-top: 8px;
    background: #f1f1f1;
    display: flex;
    justify-content: space-between;
}
.completed {
    text-decoration: line-through;
    color: gray;
}

```

### script.js
```.js

function addTask() {
    let task = document.getElementById("task").value;

    if (task.trim() === "") {
        alert("Please enter a task");
        return;
    }

    let li = document.createElement("li");
    let span = document.createElement("span");
    span.textContent = task;

    span.onclick = function() {
        span.classList.toggle("completed");
    };

    let btn = document.createElement("button");
    btn.textContent = "Delete";

    btn.onclick = function() {
        li.remove();
    };

    li.appendChild(span);
    li.appendChild(btn);

    document.getElementById("taskList").appendChild(li);
    document.getElementById("task").value = "";
}

```

## OUTPUT
<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/0a5d28b2-c4c1-45ff-ac51-48fa32b21e20" />


## RESULT
The program for creating To-do list using JavaScript is executed successfully.
