# Ex09 Event Registration Web Application
# Date:05\12\2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:a
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# CODE
index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">
        <h1>College Tech Fest 2026</h1>
        <p>Register now for our exciting event!</p>

        <form id="eventForm">
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <input type="tel" placeholder="Phone Number" required>
            
            <select required>
                <option value="">Select Department</option>
                <option>CSE</option>
                <option>ECE</option>
                <option>IT</option>
                <option>EEE</option>
            </select>

            <button type="submit">Register Now</button>
        </form>
    </div>

    <script src="script.js"></script>
</body>
</html>
```
script.js
```
document.getElementById("eventForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    alert("Registration Successful!");

});
```
style.css
```
body {
    font-family: Arial;
    background: #eaf0ff;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.container {
    background: white;
    padding: 30px;
    width: 350px;
    text-align: center;
    border-radius: 15px;
}

input, select {
    width: 90%;
    padding: 12px;
    margin: 10px;
}

button {
    background: blue;
    color: white;
    padding: 12px 25px;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}
```

# OUTPUT:


![alt text](<Screenshot 2026-12-05 104941.png>)


# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
