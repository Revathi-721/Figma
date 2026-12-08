# Ex09 Event Registration Web Application
## Date:23.12.2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
~~~

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SEC Hackathon</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #adc2bb;
}

/* Common Pages */
.page {
    display: none;
    min-height: 100vh;
    width: 100%;
}

.page.active {
    display: flex;
}

/* PAGE 1 - HOME */

#home {
    justify-content: center;
    align-items: center;
    text-align: center;
    flex-direction: column;
    background: linear-gradient(#adc2bb88, #adc2bb88),
    url("./image/7234972944e870e77b6e21fde247bc1d19f13b14.jpg")
    center/cover;
    padding: 30px;
}

.logo {
    width: 80%;
    max-width: 890px;
    height: 130px;
    object-fit: contain;
    margin-bottom: 30px;
}

#home h1 {
    font-size: 60px;
    margin-bottom: 60px;
}

.home-buttons {
    display: flex;
    justify-content: center;
    gap: 30px;
    flex-wrap: wrap;
}

.home-buttons button {
    padding: 16px 35px;
    font-size: 20px;
    cursor: pointer;
    border: none;
}

.login {
    background-color: #78e687;
}

.register {
    background-color: #ea3636;
}

/* PAGE 2 - REGISTRATION */

#registration {
    justify-content: center;
    align-items: center;
    padding: 30px 15px;
}

.form-container {
    width: 750px;
    max-width: 100%;
    padding: 35px;
}

.form-container h2 {
    text-align: center;
    font-size: 32px;
    margin-bottom: 35px;
}

.form-logo {
    display: block;
    width: 80%;
    height: 100px;
    object-fit: contain;
    margin: auto;
}

.form-group {
    display: grid;
    grid-template-columns: 190px 1fr;
    gap: 15px;
    align-items: center;
    margin: 20px 0;
}

.form-group label {
    font-size: 20px;
    color: #411d54;
    font-weight: bold;
}

.form-group input,
.form-group select {
    width: 100%;
    height: 40px;
    background-color: #efe1e1;
    border: none;
    padding: 10px;
}

.submit-container {
    text-align: right;
    margin-top: 30px;
}

.submit-container button {
    background-color: #78ed77;
    padding: 12px 35px;
    border: none;
    font-size: 18px;
    cursor: pointer;
}

/* PAGE 3 - SUCCESS */

#success {
    justify-content: center;
    align-items: center;
    text-align: center;
    flex-direction: column;
    padding: 30px;
    background: linear-gradient(#adc2bb99, #adc2bb99),
    url("./image/543560fb74be4862b05529074f97576414948187.avif")
    center/cover;
}

.success-image {
    width: 350px;
    max-width: 90%;
    max-height: 300px;
    object-fit: cover;
}

#success h1 {
    font-size: 55px;
    margin: 30px 0;
}

.back {
    padding: 15px 30px;
    background-color: #78e687;
    border: none;
    font-size: 18px;
    cursor: pointer;
}

/* MOBILE RESPONSIVE */

@media(max-width: 600px) {

    #home h1 {
        font-size: 38px;
    }

    .home-buttons {
        flex-direction: column;
    }

    .form-container {
        padding: 15px;
    }

    .form-container h2 {
        font-size: 23px;
    }

    .form-group {
        grid-template-columns: 1fr;
        gap: 8px;
    }

    .form-group label {
        font-size: 17px;
    }

    .submit-container button {
        width: 100%;
    }

    #success h1 {
        font-size: 35px;
    }
}
</style>
</head>

<body>

<!-- PAGE 1: HOME PAGE -->

<div id="home" class="page active">

    <img class="logo"
    src="./image/2ae73838ed7aa269e6e95b5afbc92519b73573b2.png"
    alt="SEC Logo">

    <h1>SEC HACKATHON</h1>

    <div class="home-buttons">

        <button class="login"
        onclick="showPage('registration')">
        LOGIN
        </button>

        <button class="register"
        onclick="showPage('registration')">
        REGISTER NOW
        </button>

    </div>
</div>


<!-- PAGE 2: REGISTRATION PAGE -->

<div id="registration" class="page">

    <form class="form-container"
    onsubmit="submitRegistration(event)">

        <img class="form-logo"
        src="./image/2ae73838ed7aa269e6e95b5afbc92519b73573b2.png"
        alt="SEC Logo">

        <h2>REGISTRATION FOR SEC HACKATHON</h2>

        <div class="form-group">
            <label for="name">NAME:</label>
            <input type="text" id="name" required>
        </div>

        <div class="form-group">
            <label for="phone">PHONE NO:</label>
            <input type="tel" id="phone" required>
        </div>

        <div class="form-group">
            <label for="email">EMAIL ID:</label>
            <input type="email" id="email" required>
        </div>

        <div class="form-group">
            <label for="specialisation">SPECIALISATION:</label>
            <input type="text" id="specialisation" required>
        </div>

        <div class="form-group">
            <label for="college">COLLEGE:</label>
            <input type="text" id="college" required>
        </div>

        <div class="form-group">
            <label for="year">YEAR:</label>
            <select id="year" required>
                <option value="">Select Year</option>
                <option>1st Year</option>
                <option>2nd Year</option>
                <option>3rd Year</option>
                <option>4th Year</option>
            </select>
        </div>

        <div class="submit-container">
            <button type="submit">SUBMIT</button>
        </div>

    </form>
</div>


<!-- PAGE 3: SUCCESS PAGE -->

<div id="success" class="page">

    <img class="success-image"
    src="./image/befef6ca150f73cd03c206cc80d2f8475e807af9.jpg"
    alt="Success">

    <h1>
        REGISTERED<br>
        SUCCESSFULLY
    </h1>

    <button class="back"
    onclick="showPage('home')">
        BACK TO HOME
    </button>

</div>


<!-- JAVASCRIPT -->

<script>

function showPage(pageId) {

    let pages = document.querySelectorAll(".page");

    pages.forEach(function(page) {
        page.classList.remove("active");
    });

    document.getElementById(pageId).classList.add("active");

    window.scrollTo(0, 0);
}

function submitRegistration(event) {

    event.preventDefault();

    showPage("success");

}

</script>

</body>
</html>

~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-08 213455.png>)

![alt text](<Screenshot 2026-12-08 215958.png>)
![alt text](<Screenshot 2026-12-08 230529.png>)
## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
