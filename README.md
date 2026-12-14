# Ex03 To-Do List using JavaScript
## Date: 06.12.2026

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

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My To-Do List</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Main Container -->
    <div class="container">

        <h1>My To-Do List</h1>
        <p class="subtitle">Organize your daily tasks efficiently!</p>

        <!-- Task Input Section -->
        <div class="input-section">
            <input type="text" id="taskInput"
                   placeholder="Enter your task...">

            <button class="add-btn" onclick="addTask()">
                + Add Task
            </button>
        </div>

        <!-- Task Filter Section -->
        <div class="filter-section">
            <button class="filter-btn active"
                    onclick="filterTasks('all')">
                All
            </button>

            <button class="filter-btn"
                    onclick="filterTasks('pending')">
                Pending
            </button>

            <button class="filter-btn"
                    onclick="filterTasks('completed')">
                Completed
            </button>
        </div>

        <!-- Task List -->
        <ul id="taskList"></ul>

        <!-- Task Count -->
        <div class="task-count">
            <p id="taskCount">
                Total: 0 | Pending: 0 | Completed: 0
            </p>
        </div>

    </div>

    <!-- JavaScript File -->
    <script src="script.js"></script>

</body>
</html>
```
### style.css

```css

/* General Styling */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background-color: #e0f2f1;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 20px;
}

/* Main Container */
.container {
    background-color: white;
    width: 90%;
    max-width: 450px;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 4px 15px #004d4030;
    text-align: center;
}

h1 {
    color: #00695c;
    margin-bottom: 10px;
    font-size: 30px;
}

.subtitle {
    color: #607d78;
    margin-bottom: 25px;
    font-size: 14px;
}

/* Input Section */
.input-section {
    display: flex;
    gap: 10px;
    margin-bottom: 25px;
}

input {
    flex: 1;
    min-width: 0;
    padding: 12px;
    border: 1px solid #80cbc4;
    border-radius: 5px;
    outline: none;
    font-size: 14px;
}

input:focus {
    border-color: #00897b;
}

/* Add Button */
button {
    padding: 12px 15px;
    background-color: #00897b;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background-color: #004d40;
}

/* Filter Section */
.filter-section {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-bottom: 20px;
}

.filter-btn {
    background-color: #b2dfdb;
    color: #004d40;
    padding: 9px 15px;
    border-radius: 5px;
    font-size: 13px;
}

.filter-btn:hover,
.filter-btn.active {
    background-color: #00897b;
    color: white;
}

/* Task List */
ul {
    list-style: none;
}

li {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #e0f2f1;
    padding: 12px;
    margin-bottom: 10px;
    border-radius: 5px;
    gap: 10px;
    border-left: 4px solid #00897b;
}

/* Task Text */
.task-text {
    flex: 1;
    min-width: 0;
    text-align: left;
    overflow-wrap: anywhere;
    cursor: pointer;
    color: #004d40;
}

.completed {
    text-decoration: line-through;
    color: #90a4ae;
}

/* Delete Button */
.delete-btn {
    background-color: #ef5350;
    padding: 8px 12px;
    font-size: 13px;
}

.delete-btn:hover {
    background-color: #c62828;
}

/* Task Count */
.task-count {
    margin-top: 20px;
    padding: 12px;
    background-color: #e0f2f1;
    border-radius: 5px;
}

#taskCount {
    color: #00695c;
    font-weight: bold;
    font-size: 14px;
}

/* Responsive Design */
@media (max-width: 480px) {

    .container {
        padding: 22px;
    }

    h1 {
        font-size: 25px;
    }

    .input-section {
        flex-direction: column;
    }

    .add-btn {
        width: 100%;
    }

    .filter-section {
        gap: 6px;
    }

    .filter-btn {
        padding: 9px 10px;
        font-size: 12px;
    }
}

```

### script.js

```js

// Add a new task
function addTask() {

    let input = document.getElementById("taskInput");
    let task = input.value.trim();

    if (task === "") {
        alert("Please enter a task!");
        return;
    }

    let li = document.createElement("li");

    // Create task text
    let span = document.createElement("span");
    span.textContent = task;
    span.className = "task-text";

    // Mark task as completed
    span.onclick = function() {
        span.classList.toggle("completed");
    };

    // Create delete button
    let deleteBtn = document.createElement("button");
    deleteBtn.textContent = "Delete";
    deleteBtn.className = "delete-btn";

    deleteBtn.onclick = function() {
        li.remove();
        updateCount();
    };

    // Add elements to list
    li.appendChild(span);
    li.appendChild(deleteBtn);

    document.getElementById("taskList").appendChild(li);

    input.value = "";

    updateCount();
}

// Update total task count
function updateCount() {
    let count = document.getElementById("taskList").children.length;
    document.getElementById("taskCount").textContent =
        "Total Tasks: " + count;
}
```


## OUTPUT

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6180cb55-0093-4be4-8ebc-22d3eab41943" />




## RESULT
The program for creating To-do list using JavaScript is executed successfully.
