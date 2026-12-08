---
title: Random Joke Generator
layout: null
---
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#07111f">
  <meta name="description" content="A tiny laugh on demand. Get a random joke from an external API.">
  <title>Joke Break — Random Joke Generator</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{color-scheme:dark;--bg:#07111f;--panel:#0d1b2b;--blue:#8ebeff;--bright:#4f9cff;--muted:#a6b4c6;--line:rgba(193,216,243,.14);--white:#f4f8ff}
    *{box-sizing:border-box}html{min-height:100%;font-family:'DM Sans',sans-serif}body{margin:0;min-height:100vh;display:grid;place-items:center;padding:24px;color:var(--white);background:radial-gradient(ellipse at 50% 20%,#112c4a 0%,var(--bg) 62%)}button{font:inherit}.shell{width:min(100%,760px)}.topline{display:flex;align-items:center;justify-content:space-between;margin-bottom:24px;color:#c4d2e2;font-size:.78rem;letter-spacing:.08em;text-transform:uppercase}.brand{font-family:Manrope,sans-serif;font-weight:800;font-size:1.04rem;letter-spacing:-.04em;color:var(--white)}.brand span{color:var(--blue)}.status{display:flex;align-items:center;gap:8px;color:var(--muted);font-size:.75rem;letter-spacing:.04em}.dot{width:7px;height:7px;background:#67d8a4;border-radius:50%;box-shadow:0 0 12px #67d8a488}.card{position:relative;overflow:hidden;padding:clamp(28px,7vw,68px);border:1px solid var(--line);border-radius:8px;background:linear-gradient(145deg,rgba(17,38,61,.96),rgba(9,22,37,.98));box-shadow:0 26px 90px #02071180}.card:before{content:'“';position:absolute;top:-44px;right:26px;font-family:Georgia,serif;font-size:16rem;line-height:1;color:#8ebeff0c;pointer-events:none}.label{position:relative;color:var(--blue);font-size:.74rem;letter-spacing:.2em;text-transform:uppercase;font-weight:700}.title{position:relative;margin:15px 0 0;font:700 clamp(2.5rem,8vw,5.1rem)/1.02 Manrope,sans-serif;letter-spacing:-.075em}.title span{color:var(--blue)}.divider{height:1px;background:var(--line);margin:30px 0}.joke-area{position:relative;min-height:150px;display:flex;flex-direction:column;justify-content:center}.joke-text{font:500 clamp(1.35rem,3.8vw,2rem)/1.45 Georgia,serif;letter-spacing:-.02em;margin:0;max-width:590px}.punchline{margin:16px 0 0;color:var(--blue);font:500 clamp(1.15rem,3.2vw,1.55rem)/1.5 Georgia,serif;animation:appear .35s ease both}.placeholder{color:var(--muted);font-size:.95rem;line-height:1.7}.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:30px}.button{display:inline-flex;justify-content:center;align-items:center;gap:10px;min-height:50px;padding:0 20px;border:1px solid transparent;border-radius:4px;background:var(--blue);color:#07111f;font-weight:700;cursor:pointer;transition:transform .18s,background .18s,opacity .18s}.button:hover:not(:disabled){transform:translateY(-2px);background:#b4d4ff}.button:focus-visible{outline:3px solid #fff;outline-offset:3px}.button:disabled{opacity:.65;cursor:wait}.button.secondary{border-color:var(--line);background:transparent;color:var(--white)}.button.secondary:hover:not(:disabled){background:#ffffff0b}.spinner{width:15px;height:15px;border:2px solid #07111f55;border-top-color:#07111f;border-radius:50%;animation:spin .7s linear infinite}.foot{display:flex;justify-content:space-between;align-items:center;gap:14px;margin-top:19px;color:#91a2b7;font-size:.76rem}.foot a{color:#c9d8e9;text-decoration:none}.foot a:hover{color:var(--blue)}.error{color:#ffb6b6;font-size:.88rem}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}@keyframes spin{to{transform:rotate(360deg)}}@keyframes appear{from{opacity:0;transform:translateY(7px)}to{opacity:1;transform:translateY(0)}}@media(max-width:520px){body{padding:18px}.topline{margin-bottom:17px}.card{padding:29px 23px}.divider{margin:23px 0}.joke-area{min-height:175px}.actions{display:grid}.button{width:100%}.foot{align-items:flex-start;flex-direction:column}}@media(prefers-reduced-motion:reduce){*,*:before,*:after{scroll-behavior:auto!important;animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}}
  </style>
</head>
<body>
  <main class="shell">
    <div class="topline"><a class="brand" href="#" aria-label="Joke Break home">joke<span>.</span>break</a><div class="status"><span class="dot" aria-hidden="true"></span> Powered by Official Joke API</div></div>
    <section class="card" aria-labelledby="page-title">
      <div class="label">A little joy, on demand</div>
      <h1 class="title" id="page-title">Take a <span>joke</span><br>break.</h1>
      <div class="divider"></div>
      <div class="joke-area" aria-live="polite" aria-atomic="true">
        <p class="placeholder" id="message">Need a laugh? Grab a fresh joke and brighten up your day.</p>
        <p class="joke-text" id="setup" hidden></p>
        <p class="punchline" id="punchline" hidden></p>
      </div>
      <div class="actions">
        <button class="button" id="joke-button" type="button"><span id="button-icon" aria-hidden="true">✦</span><span id="button-label">Get a random joke</span></button>
        <button class="button secondary" id="reveal-button" type="button" hidden>Reveal punchline <span aria-hidden="true">↓</span></button>
      </div>
    </section>
    <footer class="foot"><span>Consider this your regularly scheduled laugh.</span><a href="https://official-joke-api.appspot.com/" target="_blank" rel="noopener noreferrer">About the API ↗</a></footer>
  </main>
  <script>
    (() => {
      const jokeButton = document.querySelector('#joke-button');
      const buttonIcon = document.querySelector('#button-icon');
      const buttonLabel = document.querySelector('#button-label');
      const revealButton = document.querySelector('#reveal-button');
      const message = document.querySelector('#message');
      const setup = document.querySelector('#setup');
      const punchline = document.querySelector('#punchline');
      let currentJoke = null;

      function showMessage(text, isError = false) {
        message.hidden = false;
        message.textContent = text;
        message.className = isError ? 'error' : 'placeholder';
        setup.hidden = true;
        punchline.hidden = true;
        revealButton.hidden = true;
      }

      async function getJoke() {
        jokeButton.disabled = true;
        buttonIcon.innerHTML = '<span class="spinner" aria-hidden="true"></span>';
        buttonLabel.textContent = 'Finding a joke…';
        revealButton.hidden = true;
        showMessage('One moment, finding something funny…');
        try {
          const response = await fetch('https://official-joke-api.appspot.com/random_joke', {
            headers: { Accept: 'application/json' },
            signal: AbortSignal.timeout(10000)
          });
          if (!response.ok) throw new Error('The joke service is unavailable right now.');
          const joke = await response.json();
          if (!joke || typeof joke.setup !== 'string' || typeof joke.punchline !== 'string') {
            throw new Error('The service sent an unexpected response. Please try again.');
          }
          currentJoke = joke;
          message.hidden = true;
          setup.textContent = joke.setup;
          setup.hidden = false;
          punchline.textContent = joke.punchline;
          punchline.hidden = true;
          revealButton.hidden = false;
          revealButton.focus();
        } catch (error) {
          const detail = error.name === 'TimeoutError'
            ? 'That took too long. Check your connection and try again.'
            : (error instanceof TypeError
              ? 'Could not reach the joke service. Check your connection and try again.'
              : error.message);
          showMessage(detail, true);
        } finally {
          jokeButton.disabled = false;
          buttonIcon.textContent = '✦';
          buttonLabel.textContent = 'Get another joke';
        }
      }

      jokeButton.addEventListener('click', getJoke);
      revealButton.addEventListener('click', () => {
        if (!currentJoke) return;
        punchline.hidden = false;
        revealButton.hidden = true;
      });
    })();
  </script>
</body>
</html>
