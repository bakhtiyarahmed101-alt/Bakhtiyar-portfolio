<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Bakhtiyar Ahmed | Mendix Developer Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Montserrat', sans-serif; background: #f6f8fa; color: #181d27; margin: 0; }
    header { background: #181d27; color: #fff; padding: 2rem 0; text-align: center; }
    .headshot { width: 120px; border-radius: 60px; margin-bottom: 20px; }
    nav { background: #fff; box-shadow: 0 2px 6px #eee; padding: 1rem 0; text-align: center; }
    nav a { margin: 0 18px; color: #181d27; text-decoration: none; font-weight: bold; }
    section { max-width: 900px; margin: 2rem auto; background: #fff; padding: 2rem; border-radius: 14px; box-shadow: 0 2px 24px #b4c8da30; }
    h1, h2 { font-weight: 700; margin-top: 0; }
    .skills ul { list-style: none; padding: 0; display: flex; flex-wrap: wrap; gap: 1rem; }
    .skills li { background: #eaecef; padding: 0.8rem 1.2rem; border-radius: 8px; }
    .project-list { display: grid; grid-template-columns: repeat(auto-fit,minmax(245px,1fr)); gap: 2rem; }
    .project-card { background: #f6f8fa; padding: 1rem; border-radius: 12px; box-shadow: 0 1px 12px #b4c8da20; }
    .project-card img { max-width: 100%; border-radius: 8px; }
    .testimonial { font-style: italic; background: #eaecef; margin: 1rem 0; padding: 1rem; border-radius: 10px; }
    footer { text-align: center; padding: 2rem 0; background: #181d27; color: #fff; }
    .contact-links a { color: #3073ec; margin: 0 0.6rem; text-decoration: none; }
    .resume-link { margin: 1rem 0 0.5rem 0; display: inline-block; }
    form { background: #f6f8fa; padding: 1rem; border-radius: 10px; }
    form input, form textarea { width: 95%; margin: 0.5rem 0; padding:0.7rem; border-radius: 8px; border: 1px solid #b4c8da; }
    form button { background: #181d27; color: #fff; padding: 0.7rem 2rem; border-radius: 8px; border: none; font-weight: bold; cursor: pointer; }
    @media (max-width:600px){section{padding:1rem;}nav{padding:0.6rem 0;}nav a{margin:0 7px;}.project-list{grid-template-columns:1fr;}}
  </style>
</head>
<body>
  <header>
    <img src="profile.jpg" alt="Bakhtiyar Ahmed Headshot" class="headshot">
    <h1>Bakhtiyar Ahmed</h1>
    <p>Mendix Developer | LMS Specialist | Low-Code Innovator</p>
  </header>
  <nav>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#blog">Blog</a>
    <a href="#testimonials">Testimonials</a>
    <a href="#resume">Resume</a>
    <a href="#contact">Contact</a>
  </nav>
  
  <section id="about">
    <h2>About Me</h2>
    <p>I’m a Mendix Developer with 4+ years of experience delivering enterprise-grade applications across multiple domains. 
       I specialize in low-code solutions, LMS development, workflow automation, and cloud deployments. 
       I’ve worked with clients such as MRPL and Dr. Reddy’s, taking lead roles in application development, training, and mentoring teams. 
       My focus is on building scalable, user-friendly solutions that solve real business problems.</p>
  </section>
  
  <section id="skills" class="skills">
    <h2>Skills</h2>
    <ul>
      <li>Mendix (Advanced)</li>
      <li>Domain Modeling & Microflows</li>
      <li>Workflows & Security</li>
      <li>REST / SOAP API Integration</li>
      <li>Java & JavaScript Customizations</li>
      <li>Cloud Deployment (Mendix Cloud, GCP)</li>
      <li>Agile / Scrum</li>
      <li>SEO & Content Creation</li>
    </ul>
  </section>
  
  <section id="projects" class="project-list">
    <h2>Featured Projects</h2>
    <div class="project-card">
      <img src="project-lms.png" alt="LMS Application Screenshot" />
      <h3>EduTrack LMS</h3>
      <p>Designed and developed a robust LMS with course management, surveys, proctoring, and workflow-based enrollment approvals.</p>
    </div>
    <div class="project-card">
      <img src="property-mgmt.png" alt="Property Management App" />
      <h3>Property Management</h3>
      <p>Created a property management system including tenant info, lease details, digital signature, and approval workflows.</p>
    </div>
    <div class="project-card">
      <img src="claims-app.png" alt="Claims Application Screenshot" />
      <h3>Claims Application</h3>
      <p>Built a claims processing app with end-to-end workflow automation and approval processes for faster settlements.</p>
    </div>
    <div class="project-card">
      <img src="soccer-squad.png" alt="Soccer Squad Application Screenshot" />
      <h3>Soccer Squad App</h3>
      <p>Developed a team management platform with approval workflows and performance tracking features.</p>
    </div>
  </section>
  
  <section id="blog">
    <h2>Blog / Insights</h2>
    <article>
      <h3>
        <a href="https://medium.com/@bakhtiyarahmed101/integration-mastery-connecting-your-mendix-app-to-the-world-9ccbe1c3e1e9" 
           target="_blank">
          Integration Mastery: Connecting Your Mendix App to the World
        </a>
      </h3>
      <p>
        In this article, I explore how Mendix applications can seamlessly integrate with 
        external systems using REST, SOAP, and other connectors. 
        This guide helps developers unlock the full potential of Mendix by making apps smarter, scalable, and connected to the digital ecosystem.
      </p>
    </article>
  </section>
  
  <section id="testimonials">
    <h2>Testimonials</h2>
    <div class="testimonial">
      "Bakhtiyar’s Mendix solutions streamlined our training process and accelerated delivery. His low-code expertise is top-notch!"
    </div>
    <div class="testimonial">
      "A true team player and mentor — he guided us in building scalable Mendix apps and integrating complex workflows."
    </div>
  </section>
  
  <section id="resume">
    <h2>Resume Download</h2>
    <a href="Bakhtiyar_Ahmed_Resume.pdf" class="resume-link">Download My CV (PDF)</a>
  </section>
  
  <section id="contact">
    <h2>Contact</h2>
    <p>Email: <a href="mailto:bakhtiyar@example.com">bakhtiyar@example.com</a></p>
    <p>
      <a href="https://linkedin.com/in/bakhtiyarahmed">LinkedIn</a> | 
      <a href="https://github.com/bakhtiyarahmed">GitHub</a>
    </p>
    <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
      <label for="name">Name:</label><br>
      <input type="text" id="name" name="name" required><br>
      <label for="email">Email:</label><br>
      <input type="email" id="email" name="email" required><br>
      <label for="message">Message:</label><br>
      <textarea id="message" name="message" rows="4" required></textarea><br>
      <button type="submit">Send Message</button>
    </form>
  </section>
  
  <footer>
    &copy; 2025 Bakhtiyar Ahmed. Built with Mendix expertise, code, and creativity.
  </footer>
</body>
</html>
