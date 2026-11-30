# BSP-gold

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BSP Gold Screen</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, sans-serif;
}

body{
  background:#080808;
  color:white;
}

header{
  text-align:center;
  padding:35px 15px;
  background:linear-gradient(135deg,#111,#242424);
  border-bottom:2px solid #d4af37;
}

.logo{
  font-size:34px;
  font-weight:bold;
  color:#ffd700;
  letter-spacing:2px;
}

.tagline{
  margin-top:10px;
  color:#ddd;
  font-size:14px;
}

nav{
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:20px;
  padding:15px;
  background:#111;
}

nav a{
  color:#d4af37;
  text-decoration:none;
  font-weight:bold;
}

nav a:hover{
  color:white;
}

.container{
  max-width:850px;
  margin:25px auto;
  padding:20px;
}

.card{
  background:#151515;
  padding:25px;
  border:1px solid #383838;
  border-radius:15px;
  margin-bottom:25px;
  box-shadow:0 0 15px rgba(212,175,55,.08);
}

h2{
  color:#ffd700;
  margin-bottom:20px;
  border-bottom:1px solid #444;
  padding-bottom:10px;
}

.owner-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:15px;
}

.owner-box{
  background:#202020;
  padding:15px;
  border-radius:10px;
  border-left:3px solid #d4af37;
}

.owner-box p{
  margin-top:8px;
  color:#ddd;
  line-height:1.5;
}

label{
  display:block;
  margin:15px 0 8px;
  font-weight:bold;
}

input,select{
  width:100%;
  padding:13px;
  background:#222;
  color:white;
  border:1px solid #555;
  border-radius:8px;
  outline:none;
}

input:focus,select:focus{
  border-color:#ffd700;
}

.radio-group{
  display:flex;
  flex-wrap:wrap;
  gap:15px;
}

.radio-option{
  background:#222;
  padding:12px;
  border-radius:8px;
  border:1px solid #444;
  flex:1;
  min-width:100px;
}

.radio-option input{
  width:auto;
  margin-right:6px;
}

.radio-option label{
  display:inline;
  margin:0;
}

button{
  width:100%;
  margin-top:25px;
  padding:15px;
  background:linear-gradient(90deg,#b8860b,#ffd700);
  color:black;
  border:none;
  border-radius:8px;
  font-size:18px;
  font-weight:bold;
  cursor:pointer;
}

button:hover{
  opacity:.85;
}

.notice{
  color:#bbb;
  font-size:13px;
  margin-top:15px;
  line-height:1.5;
}

#result{
  display:none;
  margin-top:20px;
  padding:15px;
  background:#18351e;
  color:#c8f7d0;
  border-radius:8px;
  line-height:1.6;
}

footer{
  text-align:center;
  padding:25px;
  background:#111;
  color:#aaa;
  border-top:1px solid #333;
}

footer a{
  color:#ffd700;
  text-decoration:none;
}

@media(max-width:600px){
  .owner-grid{
    grid-template-columns:1fr;
  }
  .logo{
    font-size:28px;
  }
  .container{
    padding:12px;
  }
  .card{
    padding:18px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">BSP GOLD SCREEN</div>
  <p class="tagline">A New Vision • A New Experience</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#owners">Owners</a>
  <a href="#form">Registration</a>
  <a href="#about">About</a>
  <a href="#help">Help</a>
</nav>

<div class="container" id="home">

<section class="card" id="owners">
  <h2>Company Leadership</h2>

  <div class="owner-grid">

    <div class="owner-box">
      <strong>Owner</strong>
      <p>Shiva Jaiswal</p>
    </div>

    <div class="owner-box">
      <strong>Subowner</strong>
      <p>Akansh Pal</p>
    </div>

    <div class="owner-box">
      <strong>Special Partners</strong>
      <p>Amul Factory &amp; 2 More Partners</p>
    </div>

    <div class="owner-box">
      <strong>Producer</strong>
      <p>Bhaskar Pratap Singh</p>
    </div>

  </div>
</section>

<section class="card" id="form">
  <h2>Registration Form</h2>

  <form id="registrationForm">

    <label for="name">Full Name *</label>
    <input type="text" id="name" placeholder="Enter your name" required>

    <label for="phone">Phone Number</label>
    <input type="tel" id="phone"
      placeholder="Enter phone number"
      pattern="[0-9]{10}"
      maxlength="10">

    <label for="age">Age *</label>
    <input type="number" id="age"
      placeholder="Enter your age"
      min="1" max="120" required>

    <label>Gender *</label>
    <div class="radio-group">
      <div class="radio-option">
        <input type="radio" id="male" name="gender"
          value="Male" required>
        <label for="male">Male</label>
      </div>

      <div class="radio-option">
        <input type="radio" id="female" name="gender"
          value="Female">
        <label for="female">Female</label>
      </div>

      <div class="radio-option">
        <input type="radio" id="other" name="gender"
          value="Other">
        <label for="other">Other</label>
      </div>
    </div>

    <label>Subscription Plan *</label>
    <div class="radio-group">

      <div class="radio-option">
        <input type="radio" id="gold" name="plan"
          value="Gold" required>
        <label for="gold">Gold</label>
      </div>

      <div class="radio-option">
        <input type="radio" id="premium" name="plan"
          value="Premium">
        <label for="premium">Premium</label>
      </div>

      <div class="radio-option">
        <input type="radio" id="silver" name="plan"
          value="Silver">
        <label for="silver">Silver</label>
      </div>

      <div class="radio-option">
        <input type="radio" id="normal" name="plan"
          value="Normal">
        <label for="normal">Normal</label>
      </div>

    </div>

    <button type="submit">Submit Registration</button>

    <p class="notice">
      This demo form does not send or save your information to a server.
      Do not enter private or sensitive personal information.
    </p>

  </form>

  <div id="result"></div>
</section>

<section class="card" id="about">
  <h2>About BSP Gold Screen</h2>

  <p style="line-height:1.8;color:#ddd;">
    BSP Gold Screen is a brand concept built around creativity,
    teamwork and a modern digital experience. Our aim is to create
    a professional platform with a premium design and simple user interface.
  </p>

  <p style="line-height:1.8;color:#ddd;margin-top:15px;">
    Company Owner: Shiva Jaiswal<br>
    Subowner: Akansh Pal<br>
    Special Partners: Amul Factory &amp; 2 More Partners<br>
    Producer: Bhaskar Pratap Singh
  </p>
</section>

<section class="card" id="help">
  <h2>Help &amp; Support</h2>

  <p style="line-height:1.8;color:#ddd;">
    If you need help with this demo registration page,
    please contact the website administrator.
  </p>

  <p style="margin-top:15px;color:#ffd700;">
    Thank you for visiting BSP Gold Screen.
  </p>
</section>

</div>

<footer>
  <p>© 2026 BSP Gold Screen</p>
  <p style="margin-top:10px;">Designed with a Gold &amp; Black Theme</p>
</footer>

<script>
document.getElementById("registrationForm")
.addEventListener("submit",function(event){

  event.preventDefault();

  const name = document.getElementById("name").value;
  const phone = document.getElementById("phone").value;
  const age = document.getElementById("age").value;
  const gender = document.querySelector(
    'input[name="gender"]:checked'
  ).value;
  const plan = document.querySelector(
    'input[name="plan"]:checked'
  ).value;

  const result = document.getElementById("result");

  result.style.display = "block";
  result.textContent =
    "Thank you, " + name +
    "! Your demo form was completed. " +
    "Selected plan: " + plan +
    ". This information has not been sent or saved.";

  this.reset();

});

</script>

</body>
</html>
