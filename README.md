<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Samyak Computer Classes</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  
  <!-- Bootstrap -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    .hero {
      background: linear-gradient(to right, #000000, #2c3e50);
      color: white;
      padding: 80px 0;
      text-align: center;
    }
    .course-card {
      transition: 0.3s;
    }
    .course-card:hover {
      transform: scale(1.05);
    }
    footer {
      background: #000;
      color: white;
      padding: 15px;
      text-align: center;
    }
  </style>
</head>

<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container">
    <a class="navbar-brand" href="#">Samyak Classes</a>
   
  </div>
  
</nav>

<!-- Hero Section -->
<section class="hero">
  <h1>Welcome to Samyak Computer Classes</h1>
  <p>Learn Web Development & Build Your Career</p>
</section>

<!-- Courses -->
<div class="container my-5">
  <h2 class="text-center mb-4">Our Courses</h2>
  
  <div class="row">
    
    <div class="col-md-4">
      <div class="card course-card">
        <div class="card-body">
          <h5>ADWDD</h5>
          <p>Advance Diploma in Web Design & Development</p>
        </div>
      </div>
    </div>
    
    <div class="col-md-4">
      <div class="card course-card">
        <div class="card-body">
          <h5>Frontend Development</h5>
          <p>HTML, CSS, Bootstrap, JavaScript</p>
        </div>
      </div>
    </div>
    
    <div class="col-md-4">
      <div class="card course-card">
        <div class="card-body">
          <h5>Backend Basics</h5>
          <p>Python & MySQL Introduction</p>
        </div>
      </div>
    </div>

  </div>
</div>

<div class="container my-5">
  <h2 class="text-center mb-4">Contact Us</h2>
  
  <form>
    <div class="mb-3">
      <input type="text" class="form-control" placeholder="Your Name">
    </div>
    <div class="mb-3">
      <input type="email" class="form-control" placeholder="Your Email">
    </div>
    <div class="mb-3">
      <textarea class="form-control" placeholder="Your Message"></textarea>
    </div>
    <button class="btn btn-dark">Send</button>
  </form>

  <div class="text-center mt-4">
    <p><strong>Phone:</strong> 8058865004</p>
    <p><strong>Email:</strong> kuldeepgarsa0@gmail.com</p>
  </div>
</div>

<!-- Footer -->
<footer>
  
  <p><p>© 2026 Samyak Computer Classes | Developed by Kuldeep Garsa</p></p>
</footer>

</body>
</html>
