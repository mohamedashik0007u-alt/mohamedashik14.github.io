<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name - Personal Portfolio</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Arial', sans-serif; line-height: 1.6; color: #333; }
        header { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; text-align: center; padding: 100px 20px; }
        header h1 { font-size: 3em; margin-bottom: 10px; }
        header p { font-size: 1.5em; opacity: 0.9; }
        nav { background: #333; padding: 1rem; position: sticky; top: 0; z-index: 10; }
        nav ul { list-style: none; display: flex; justify-content: center; flex-wrap: wrap; }
        nav li { margin: 0 15px; }
        nav a { color: white; text-decoration: none; font-weight: bold; transition: color 0.3s; }
        nav a:hover { color: #667eea; }
        section { padding: 80px 20px; max-width: 1200px; margin: 0 auto; }
        #about { background: #f4f4f4; }
        #projects { background: white; }
        .project-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; margin-top: 40px; }
        .project-card { background: #fff; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); overflow: hidden; transition: transform 0.3s; }
        .project-card:hover { transform: translateY(-10px); }
        .project-card img { width: 100%; height: 200px; object-fit: cover; }
        .project-card h3 { padding: 20px; font-size: 1.4em; }
        .project-card p { padding: 0 20px 20px; }
        #contact { background: #333; color: white; text-align: center; }
        #contact form { max-width: 600px; margin: 40px auto; }
        input, textarea { width: 100%; padding: 15px; margin: 10px 0; border: none; border-radius: 5px; }
        button { background: #667eea; color: white; padding: 15px 30px; border: none; border-radius: 5px; cursor: pointer; font-size: 1.1em; transition: background 0.3s; }
        button:hover { background: #764ba2; }
        footer { background: #222; color: white; text-align: center; padding: 20px; }
        @media (max-width: 768px) { header h1 { font-size: 2em; } nav ul { flex-direction: column; } }
    </style>
</head>
<body>
    <header>
        <h1 id="name">Your Name</h1>
        <p id="title">Web Developer & Designer | Coimbatore, India</p>
    </header>
    <nav>
        <ul>
            <li><a href="#about">About</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
    <section id="about">
        <h2>About Me</h2>
        <p id="bio">Passionate developer from Coimbatore creating innovative web solutions. Skilled in HTML, CSS, JS, and more. Let's build something great!</p>
    </section>
    <section id="projects">
        <h2>Projects</h2>
        <div class="project-grid" id="projectGrid"></div>
    </section>
    <section id="contact">
        <h2>Get In Touch</h2>
        <form id="contactForm">
            <input type="text" id="nameInput" placeholder="Your Name" required>
            <input type="email" id="emailInput" placeholder="Your Email" required>
            <textarea id="messageInput" placeholder="Your Message" rows="5" required></textarea>
            <button type="submit">Send Message</button>
        </form>
    </section>
    <footer>
        <p>&copy; 2026 Your Name. Built with ❤️ on GitHub Pages.</p>
    </footer>
    <script>
        // Customize your info here
        const profile = {
            name: "Your Name Here",
            title: "Full Stack Developer | Coimbatore, TN",
            bio: "I'm a software enthusiast based in Coimbatore, specializing in modern web technologies. Open to collaborations!"
        };
        const projects = [
            {
                title: "Project 1",
                desc: "A responsive e-commerce site built with React.",
                img: "https://via.placeholder.com/400x200?text=Project+1",
                link: "https://github.com/yourusername/project1"
            },
            {
                title: "Project 2",
                desc: "Portfolio app with Node.js backend.",
                img: "https://via.placeholder.com/400x200?text=Project+2",
                link: "https://github.com/yourusername/project2"
            },
            {
                title: "Project 3",
                desc: "Data visualization dashboard using D3.js.",
                img: "https://via.placeholder.com/400x200?text=Project+3",
                link: "https://github.com/yourusername/project3"
            }
        ];

        // Update profile
        document.getElementById('name').textContent = profile.name;
        document.getElementById('title').textContent = profile.title;
        document.getElementById('bio').textContent = profile.bio;

        // Render projects
        const grid = document.getElementById('projectGrid');
        projects.forEach(proj => {
            const card = document.createElement('div');
            card.className = 'project-card';
            card.innerHTML = `
                <img src="${proj.img}" alt="${proj.title}">
                <h3>${proj.title}</h3>
                <p>${proj.desc}</p>
                <a href="${proj.link}" target="_blank" style="display:block;padding:20px;background:#667eea;color:white;text-align:center;text-decoration:none;">View on GitHub</a>
            `;
            grid.appendChild(card);
        });

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
            });
        });

        // Form submit (demo alert)
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thanks for your message! (Demo - integrate with EmailJS or backend for real use.)');
            this.reset();
        });
    </script>
</body>
</html>
