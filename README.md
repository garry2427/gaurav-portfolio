# gaurav-portfolio
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<!-- EDIT ME: page title and description (shown in browser tab and search results) -->
<title>Gaurav Suresh Tupsamudre – Portfolio</title>
<meta name="description" content="Gaurav Suresh Tupsamudre is a third-year student building web applications and data analytics projects.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,800&family=Instrument+Sans:wght@400;500&display=swap" rel="stylesheet">
<style>
  /* EDIT ME: colors live here. Change these and the whole site updates. */
  :root {
    --bg: #eef1f4;
    --ink: #172033;
    --muted: #566073;
    --line: #c5cdd8;
    --accent: #2447e0;
    --display: "Bricolage Grotesque", "Helvetica Neue", Arial, sans-serif;
    --body: "Instrument Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
    color-scheme: light;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #11161f;
      --ink: #e8ecf3;
      --muted: #9aa5b8;
      --line: #2b3444;
      --accent: #7f9bff;
      color-scheme: dark;
    }
  }
  * { box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font: 400 1.0625rem/1.6 var(--body);
  }
  a { color: inherit; }
  a:focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }
  .wrap { max-width: 64rem; margin: 0 auto; padding: 0 1.5rem; }

  header.top { display: flex; justify-content: space-between; align-items: center; padding: 1.5rem 0; }
  header.top .mark { font-family: var(--display); font-weight: 800; text-decoration: none; }
  header.top nav { display: flex; gap: 1.5rem; }
  header.top nav a { text-decoration: none; color: var(--muted); }
  header.top nav a:hover { color: var(--ink); }

  .hero { padding: 5rem 0 4rem; }
  .hero h1 {
    font-family: var(--display);
    font-weight: 800;
    font-size: clamp(3.25rem, 11vw, 8.5rem);
    line-height: .92;
    letter-spacing: -.035em;
    margin: 0 0 2rem;
  }
  .hero p { max-width: 34rem; font-size: 1.25rem; color: var(--muted); margin: 0; }
  .hero p strong { color: var(--ink); font-weight: 500; }

  section { padding: 3rem 0; }
  h2 { font-family: var(--display); font-weight: 500; font-size: 1.5rem; margin: 0 0 1.5rem; }

  .work { border-top: 1px solid var(--line); }
  .project {
    display: grid;
    grid-template-columns: 1fr 2fr auto;
    gap: 1rem 2rem;
    align-items: baseline;
    padding: 1.5rem 0;
    border-bottom: 1px solid var(--line);
    text-decoration: none;
  }
  .project h3 { font-family: var(--display); font-weight: 800; font-size: 1.5rem; line-height: 1.15; margin: 0; }
  .project p { margin: 0; color: var(--muted); max-width: 36rem; }
  .project .meta { color: var(--muted); font-size: .9375rem; white-space: nowrap; }
  .project:hover h3 { color: var(--accent); }

  .about { display: grid; grid-template-columns: 1fr 2fr; gap: 2rem; border-top: 1px solid var(--line); }
  .about p { margin: 0 0 1rem; max-width: 38rem; }

  .contact { border-top: 1px solid var(--line); }
  .contact a.big {
    font-family: var(--display);
    font-weight: 800;
    font-size: clamp(1.75rem, 5vw, 3.25rem);
    letter-spacing: -.02em;
    text-decoration-thickness: 3px;
    text-underline-offset: 6px;
    text-decoration-color: var(--accent);
    overflow-wrap: anywhere;
  }
  .contact ul { list-style: none; padding: 0; margin: 2rem 0 0; display: flex; flex-wrap: wrap; gap: 1.5rem; }
  footer { padding: 2rem 0 3rem; color: var(--muted); font-size: .9375rem; }

  @media (max-width: 40rem) {
    .project, .about { grid-template-columns: 1fr; }
    .hero { padding-top: 3rem; }
    header.top nav { gap: 1rem; }
  }
</style>
</head>
<body>
<div class="wrap">

  <header class="top">
    <!-- EDIT ME: your name or initials -->
    <a class="mark" href="#top">Gaurav Tupsamudre</a>
    <nav aria-label="Main">
      <a href="#work">Work</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main id="top">
    <div class="hero">
      <!-- EDIT ME: your name -->
      <h1>Gaurav Tupsamudre</h1>
      <!-- EDIT ME: one or two sentences on what you do -->
      <p><strong>I'm a third-year student</strong> developing web applications and data analytics projects. I also build hardware and AI projects, from RFID bus fares to a voice assistant.</p>
    </div>

    <section id="work" class="work" aria-labelledby="work-h">
      <h2 id="work-h" style="padding-top:2rem">Selected work</h2>
    </section>
    <div style="margin-top:-3rem; border-top:1px solid var(--line)">
      <!-- EDIT ME: one block per project. Copy a whole <a> block to add more.
           Change href to a GitHub repo, live demo, or write-up. -->
      <a class="project" href="#">
        <h3>Automated bus fare system</h3>
        <p>Cards tap in and out with RFID, GPS tracks the trip, and the fare is calculated from the distance travelled using the Haversine formula and fare slabs.</p>
        <span class="meta">2026 · Arduino Mega, RFID, GPS</span>
      </a>
      <a class="project" href="#">
        <h3>Ultron voice assistant</h3>
        <p>A personal voice AI assistant that listens, answers with Gemini, and speaks back using ElevenLabs.</p>
        <span class="meta">2026 · Gemini, ElevenLabs, Vercel</span>
      </a>
      <a class="project" href="#">
        <h3>Web or data analytics project</h3>
        <p>Replace this with your best web app or data analysis: what problem it solves and what you found or built.</p>
        <span class="meta">2026 · Your tools</span>
      </a>
    </div>

    <section id="about" class="about" aria-labelledby="about-h" style="margin-top:3rem">
      <h2 id="about-h">About</h2>
      <div>
        <!-- EDIT ME: a short bio. Say what you care about and what you're looking for. -->
        <p>I'm Gaurav Suresh Tupsamudre, a third-year student focused on web development and data analytics. I like turning data into something people can use, whether that's a working web app or a clear analysis.</p>
        <p>Alongside coursework I build hands-on projects that combine hardware, software, and AI. I'm open to internships and collaborations.</p>
      </div>
    </section>

    <section id="contact" class="contact" aria-labelledby="contact-h">
      <h2 id="contact-h">Contact</h2>
      <!-- EDIT ME: your email -->
      <a class="big" href="mailto:you@example.com">you@example.com</a>
      <ul>
        <!-- EDIT ME: your links. Delete any you don't use. -->
        <li><a href="https://github.com/yourname">GitHub</a></li>
        <li><a href="https://www.linkedin.com/in/yourname">LinkedIn</a></li>
        <li><a href="#">Résumé (PDF)</a></li>
      </ul>
    </section>
  </main>

  <footer>
    <!-- EDIT ME: your name -->
    © <span id="year">2026</span> Gaurav Suresh Tupsamudre
  </footer>
</div>
<script>
  document.getElementById("year").textContent = new Date().getFullYear();
</script>
</body>
</html>
