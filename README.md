<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shri Ram Classes | Coaching Institute</title>
  <meta name="description" content="Shri Ram Classes - Class 6 se 12 aur competitive exams ki coaching.">
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header class="header">
    <div class="container nav">
      <a href="#home" class="logo"><span>श्री</span> Shri Ram Classes</a>
      <button class="menu-btn" id="menuBtn" aria-label="Menu" aria-expanded="false">☰</button>
      <nav id="navMenu">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#courses">Courses</a>
        <a href="#timing">Timing</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container">
        <p class="tag">Admission Open</p>
        <h1>Mehnat Aapki, <span>Margdarshan Hamara</span></h1>
        <p>Class 6 se 12 tak aur competitive exams ki taiyari — saral bhasha mein, dhyan ke saath.</p>
        <a href="#contact" class="btn">Admission Lein</a>
        <a href="#courses" class="btn btn-outline">Courses Dekhein</a>
      </div>
    </section>

    <section class="section" id="about">
      <div class="container reveal">
        <h2>Hamare Baare Mein</h2>
        <p class="lead">Shri Ram Classes ka lakshya hai har vidyarthi ko concept clear karke aatmvishwas dena.</p>
        <div class="grid">
          <article class="card"><div class="icon">👨‍🏫</div><h3>Anubhavi Margdarshan</h3><p>Har topic aasan udaharan ke saath.</p></article>
          <article class="card"><div class="icon">📝</div><h3>Weekly Test</h3><p>Niyamit test se taiyari ki jaanch.</p></article>
          <article class="card"><div class="icon">🙋</div><h3>Doubt Class</h3><p>Har sawaal poochhne ka poora mauka.</p></article>
          <article class="card"><div class="icon">📚</div><h3>Study Notes</h3><p>Revision ke liye saaf aur chhote notes.</p></article>
        </div>
      </div>
    </section>

    <section class="section alt" id="courses">
      <div class="container reveal">
        <h2>Hamare Courses</h2>
        <div class="filters">
          <button class="filter active" data-filter="all">Sabhi</button>
          <button class="filter" data-filter="school">School</button>
          <button class="filter" data-filter="exam">Competitive</button>
        </div>
        <div class="grid">
          <article class="card course" data-type="school"><h3>Class 6 – 8</h3><p>Maths, Science, English, Hindi</p><button class="btn enquire" data-course="Class 6-8">Enquiry</button></article>
          <article class="card course" data-type="school"><h3>Class 9 – 10</h3><p>Board exam ki poori taiyari</p><button class="btn enquire" data-course="Class 9-10">Enquiry</button></article>
          <article class="card course" data-type="school"><h3>Class 11 – 12</h3><p>Science aur Commerce stream</p><button class="btn enquire" data-course="Class 11-12">Enquiry</button></article>
          <article class="card course" data-type="exam"><h3>Competitive Exams</h3><p>Navodaya, SSC, Railway aadi</p><button class="btn enquire" data-course="Competitive Exams">Enquiry</button></article>
        </div>
      </div>
    </section>

    <section class="section" id="timing">
      <div class="container reveal">
        <h2>Batch Timing</h2>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Batch</th><th>Class</th><th>Samay</th></tr></thead>
            <tbody>
              <tr><td>Subah</td><td>11 – 12</td><td>7:00 – 9:00 AM</td></tr>
              <tr><td>Dopahar</td><td>6 – 8</td><td>3:00 – 4:30 PM</td></tr>
              <tr><td>Shaam</td><td>9 – 10</td><td>4:30 – 6:30 PM</td></tr>
              <tr><td>Special</td><td>Competitive</td><td>6:30 – 8:00 PM</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section class="section alt" id="contact">
      <div class="container reveal">
        <h2>Sampark Karein</h2>
        <div class="contact">
          <div>
            <p>📍 <strong>Pata:</strong> [Apna poora pata likhein]</p>
            <p>📞 <strong>Phone:</strong> [Apna mobile number]</p>
            <p>✉️ <strong>Email:</strong> [Apna email]</p>
            <p>🕒 <strong>Office:</strong> Somvaar – Shanivaar, 7 AM – 8 PM</p>
          </div>
          <form id="enquiryForm">
            <label for="name">Naam</label>
            <input type="text" id="name" required placeholder="Vidyarthi ka naam">
            <label for="phone">Mobile Number</label>
            <input type="tel" id="phone" required pattern="[6-9][0-9]{9}" maxlength="10" placeholder="10 ank ka number" title="Sahi 10 ank ka mobile number likhein">
            <label for="course">Course</label>
            <select id="course" required>
              <option value="">-- Chunein --</option>
              <option>Class 6-8</option>
              <option>Class 9-10</option>
              <option>Class 11-12</option>
              <option>Competitive Exams</option>
            </select>
            <label for="message">Sandesh</label>
            <textarea id="message" rows="3" placeholder="Aapka sawaal (optional)"></textarea>
            <button type="submit" class="btn">WhatsApp par Bhejein</button>
            <p id="formStatus" role="status"></p>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <p>© <span id="year"></span> Shri Ram Classes. All rights reserved.</p>
  </footer>

  <button id="topBtn" aria-label="Upar jaayein">↑</button>

  <script src="script.js"></script>
</body>
</html>
