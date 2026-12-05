# Figma

## Ex09: Event Registration Web Application

## Date:05-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:
Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
Home page
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Eventify - Home</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body class="home-body">
  <div class="home-page">

    <header class="navbar">
      <div class="logo">EVENTIFY</div>
      <nav class="nav-links">
        <a href="index.html">Home</a>
        <a href="#">About us</a>
        <a href="#events">Events</a>
        <a href="#">Services</a>
      </nav>
      <div class="nav-buttons">
        <a href="#" class="btn-signin">Sign in</a>
        <a href="#" class="btn-contact">Contact us</a>
      </div>
    </header>

    <section class="hero">
      <div class="date-pill">28 th January 2026</div>

      <h1 class="hero-title">Where Ideas Meet<br />Innovation!</h1>

      <p class="hero-sub">
        Join us for an exciting day of technology,<br />
        <span>creativity and innovation.</span>
      </p>

      <div class="info-row">
        <div class="info-pill">College Auditorium</div>
        <div class="info-pill time">09.00 A.M - 12.00 P.M</div>
      </div>

      <a href="register.html" class="btn-register-now">Register Now</a>
    </section>

    <section class="event-cards" id="events">
      <div class="event-card">AI<br />WORKSHOP</div>
      <div class="event-card">CODE<br />COMPETITION</div>
      <div class="event-card">TECH<br />QUIZ</div>
    </section>

  </div>
</body>
</html>
```
registration page
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Student Registration</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body class="reg-body">
  <div class="reg-page">
    <h1 class="reg-title">STUDENT REGISTRATION</h1>

    <form class="reg-form" onsubmit="event.preventDefault(); alert('Registration Successful!'); this.reset();">
      <input type="text" placeholder="Full Name" required />
      <input type="text" placeholder="Register number" required />
      <input type="email" placeholder="Email Address" required />
      <input type="text" placeholder="Department" required />
      <input type="text" placeholder="Event Name" required />

      <button type="submit" class="btn-register">Register</button>
    </form>
  </div>
</body>
</html>
```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (51)" src="https://github.com/user-attachments/assets/5617c457-affc-439e-ab38-1bcfdde61604" />
<img width="1920" height="1080" alt="Screenshot (52)" src="https://github.com/user-attachments/assets/b4bfa441-a6b5-469a-ae80-ef62a752d285" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
