# techfest.html

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Explore events and register for TechFest 2027.">
  <title>TechFest 2027 | College of Technology</title>

  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <nav class="navbar navbar-expand-lg navbar-dark site-navbar">
      <div class="container">
        <a class="navbar-brand fw-bold" href="#home">
          🎓 TechFest <span>2027</span>
        </a>

        <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
          data-bs-target="#mainNav" aria-controls="mainNav" aria-expanded="false"
          aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="mainNav">
          <ul class="navbar-nav ms-auto align-items-lg-center gap-lg-3">
            <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
            <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
            <li class="nav-item"><a class="nav-link" href="#events">Events</a></li>
            <li class="nav-item"><a class="nav-link" href="#schedule">Schedule</a></li>
            <li class="nav-item"><a class="nav-link" href="#register">Register</a></li>
            <li class="nav-item">
              <a class="btn btn-sm btn-primary px-3" href="#contact">Contact</a>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-content">
        <p class="eyebrow">College of Technology presents</p>
        <h1>TechFest <span>2027</span></h1>
        <h2>Innovate <b>·</b> Learn <b>·</b> Explore</h2>
        <p class="hero-copy">
          Join the biggest technical fest of the year and take part in exciting
          events, competitions and more!
        </p>
        <a href="#register" class="btn btn-primary btn-lg rounded-pill">
          Register Now →
        </a>
      </div>
      <div class="hero-art" role="img" aria-label="Laptop displaying code"></div>
    </section>

    <section class="section-pad" id="about">
      <div class="container text-center narrow-copy">
        <p class="eyebrow text-primary mb-2">About the festival</p>
        <h2 class="section-title">Ideas become <span>innovation</span></h2>
        <p>
          TechFest 2027 brings students together to build, compete and share
          ideas. Meet fellow creators, learn from hands-on challenges and
          celebrate what technology can do.
        </p>
        <a href="https://www.example.edu/" target="_blank" rel="noopener noreferrer">
          Visit our college website
        </a>
      </div>
    </section>

    <section class="section-pad bg-light" id="events">
      <div class="container">
        <div class="text-center mb-4">
          <p class="eyebrow text-primary mb-2">Explore and join in</p>
          <h2 class="section-title">Upcoming Events</h2>
        </div>

        <div class="row g-4">
          <article class="col-md-6 col-lg-4">
            <div class="card event-card h-100">
              <div class="card-body">
                <div class="event-icon purple" aria-hidden="true">&lt;/&gt;</div>
                <h3 class="card-title h5">Coding Contest</h3>
                <p class="event-date">▣ &nbsp;15 Jan 2027</p>
                <p class="card-text">Show your coding skills and win exciting prizes.</p>
                <a class="btn btn-outline-primary btn-sm" href="#register">Know More</a>
              </div>
            </div>
          </article>

          <article class="col-md-6 col-lg-4">
            <div class="card event-card h-100">
              <div class="card-body">
                <div class="event-icon cyan" aria-hidden="true">▦</div>
                <h3 class="card-title h5">Tech Quiz</h3>
                <p class="event-date">▣ &nbsp;16 Jan 2027</p>
                <p class="card-text">Test your technical knowledge with your team.</p>
                <a class="btn btn-outline-primary btn-sm" href="#register">Know More</a>
              </div>
            </div>
          </article>

          <article class="col-md-6 col-lg-4">
            <div class="card event-card h-100">
              <div class="card-body">
                <div class="event-icon green" aria-hidden="true">✿</div>
                <h3 class="card-title h5">Design Hackathon</h3>
                <p class="event-date">▣ &nbsp;17 Jan 2027</p>
                <p class="card-text">Create, design and bring your idea to life.</p>
                <a class="btn btn-outline-primary btn-sm" href="#register">Know More</a>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section-pad" id="schedule">
      <div class="container">
        <div class="text-center mb-4">
          <p class="eyebrow text-primary mb-2">Plan your visit</p>
          <h2 class="section-title">Event Schedule</h2>
        </div>

        <div class="table-responsive schedule-wrap">
          <table class="table table-hover align-middle mb-0">
            <thead>
              <tr>
                <th scope="col">Date</th>
                <th scope="col">Time</th>
                <th scope="col">Event</th>
                <th scope="col">Venue</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>15 Jan 2027</td><td>10:00 AM</td>
                <td>Coding Contest</td><td>Innovation Lab</td>
              </tr>
              <tr>
                <td>16 Jan 2027</td><td>11:00 AM</td>
                <td>Tech Quiz</td><td>Auditorium</td>
              </tr>
              <tr>
                <td>17 Jan 2027</td><td>09:30 AM</td>
                <td>Design Hackathon</td><td>Design Studio</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section class="section-pad bg-light" id="register">
      <div class="container">
        <div class="text-center mb-4">
          <p class="eyebrow text-primary mb-2">Save your place</p>
          <h2 class="section-title">Student Registration</h2>
        </div>

        <div class="registration-card mx-auto">
          <div class="registration-heading">Student Registration</div>

          <form id="registrationForm" class="p-4" novalidate>
            <div class="row g-3">
              <div class="col-md-6">
                <label for="studentName" class="form-label">Student Name *</label>
                <input class="form-control" id="studentName" name="studentName"
                  type="text" placeholder="Enter your name" required minlength="2">
                <div class="invalid-feedback">Enter your name (at least 2 characters).</div>
              </div>

              <div class="col-md-6">
                <label for="eventChoice" class="form-label">Select Event *</label>
                <select class="form-select" id="eventChoice" name="eventChoice" required>
                  <option value="" disabled>Select an event</option>
                  <option selected>Coding Contest</option>
                  <option>Tech Quiz</option>
                  <option>Design Hackathon</option>
                </select>
                <div class="invalid-feedback">Please select an event.</div>
              </div>

              <div class="col-md-6">
                <label for="email" class="form-label">Email Address *</label>
                <input class="form-control" id="email" name="email" type="email"
                  placeholder="Enter your email" required>
                <div class="invalid-feedback">Enter a valid email address.</div>
              </div>

              <div class="col-md-6">
                <label for="birthDate" class="form-label">Date of Birth *</label>
                <input class="form-control" id="birthDate" name="birthDate" type="date" required>
                <div class="invalid-feedback">Please enter your date of birth.</div>
              </div>

              <div class="col-md-6">
                <label for="phone" class="form-label">Phone Number *</label>
                <input class="form-control" id="phone" name="phone" type="tel"
                  placeholder="Enter phone number" pattern="[0-9+() -]{7,20}" required>
                <div class="invalid-feedback">Enter a valid phone number.</div>
              </div>

              <fieldset class="col-md-6">
                <legend class="form-label">Gender *</legend>
                <div class="d-flex gap-3 flex-wrap pt-1">
                  <div class="form-check">
                    <input class="form-check-input" type="radio" name="gender"
                      id="genderMale" value="Male" required>
                    <label class="form-check-label" for="genderMale">Male</label>
                  </div>
                  <div class="form-check">
                    <input class="form-check-input" type="radio" name="gender"
                      id="genderFemale" value="Female">
                    <label class="form-check-label" for="genderFemale">Female</label>
                  </div>
                  <div class="form-check">
                    <input class="form-check-input" type="radio" name="gender"
                      id="genderOther" value="Other">
                    <label class="form-check-label" for="genderOther">Other</label>
                  </div>
                </div>
              </fieldset>

              <div class="col-12">
                <div class="form-check">
                  <input class="form-check-input" type="checkbox" id="terms" required>
                  <label class="form-check-label" for="terms">
                    I agree to the <a href="#termsInfo" data-bs-toggle="modal">terms and conditions</a>
                  </label>
                  <div class="invalid-feedback">Please agree before registering.</div>
                </div>
              </div>

              <div class="col-12 text-center pt-2">
                <button class="btn btn-primary px-4" type="submit">Register Now</button>
              </div>
            </div>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer" id="contact">
    <div class="container d-md-flex justify-content-between align-items-center gap-3">
      <div>
        <strong>TechFest 2027</strong>
        <p class="mb-0">College of Technology · 123 Campus Road</p>
        <a href="mailto:techfest@example.edu">techfest@example.edu</a>
      </div>
      <div class="social-links">
        <a href="https://www.instagram.com/" target="_blank" rel="noopener noreferrer">Instagram</a>
        <a href="https://www.linkedin.com/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
        <a href="https://www.youtube.com/" target="_blank" rel="noopener noreferrer">YouTube</a>
      </div>
      <small>© 2027 College of Technology</small>
    </div>
  </footer>

  <!-- Bootstrap modal component -->
  <div class="modal fade" id="termsInfo" tabindex="-1" aria-labelledby="termsTitle"
    aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content">
        <div class="modal-header">
          <h2 class="modal-title fs-5" id="termsTitle">Registration Terms</h2>
          <button type="button" class="btn-close" data-bs-dismiss="modal"
            aria-label="Close"></button>
        </div>
        <div class="modal-body">
          Your details are used for TechFest 2027 event coordination. Please provide
          accurate contact information.
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-primary" data-bs-dismiss="modal">Got it</button>
        </div>
      </div>
    </div>
  </div>

  <!-- Bootstrap success toast -->
  <div class="toast-container position-fixed bottom-0 end-0 p-3"
    aria-live="polite" aria-atomic="true">
    <div id="successToast" class="toast align-items-center text-bg-success border-0" role="status">
      <div class="d-flex">
        <div class="toast-body">
          <strong>Registration successful!</strong> Thanks for registering for TechFest 2027.
        </div>
        <button type="button" class="btn-close btn-close-white me-2 m-auto"
          data-bs-dismiss="toast" aria-label="Close"></button>
      </div>
    </div>
  </div>

  <!-- Bootstrap JavaScript -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
  <script>
    // Client-side validation demo; connect this to a backend to save registrations.
    const form = document.getElementById("registrationForm");

    form.addEventListener("submit", function (event) {
      event.preventDefault();

      if (!form.checkValidity()) {
        event.stopPropagation();
        form.classList.add("was-validated");
        return;
      }

      form.classList.remove("was-validated");
      form.reset();
      bootstrap.Toast.getOrCreateInstance(
        document.getElementById("successToast")
      ).show();
    });
  </script>
</body>
</html>
