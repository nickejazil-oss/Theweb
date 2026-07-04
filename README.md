<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Theweb.com — Your channel never sleeps</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Anton&family=IBM+Plex+Mono:wght@400;500&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#121110;
    --ink-2:#1b1a17;
    --paper:#edeae2;
    --paper-dim:#a9a59a;
    --tally:#e8482c;
    --chalk:#f5d033;
    --stone:#6b6a63;
    --line: rgba(237,234,226,0.12);
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--ink);
    color:var(--paper);
    font-family:'Inter',sans-serif;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  h1,h2,h3{
    font-family:'Anton',sans-serif;
    font-weight:400;
    text-transform:uppercase;
    letter-spacing:0.01em;
    margin:0;
  }
  .mono{font-family:'IBM Plex Mono',monospace;}
  a{color:inherit;}
  .wrap{max-width:1120px;margin:0 auto;padding:0 24px;}

  /* sprocket strip */
  .sprockets{
    height:14px;
    display:flex;
    align-items:center;
    gap:22px;
    padding:0 24px;
    background:var(--ink-2);
    border-top:1px solid var(--line);
    border-bottom:1px solid var(--line);
    overflow:hidden;
  }
  .sprockets span{
    width:7px;height:7px;flex:0 0 auto;
    background:var(--ink);
    border-radius:2px;
    opacity:0.7;
  }

  /* nav */
  header{
    position:sticky;top:0;z-index:50;
    background:rgba(18,17,16,0.9);
    backdrop-filter:blur(6px);
  }
  nav{
    display:flex;align-items:center;justify-content:space-between;
    padding:18px 24px;
    max-width:1120px;margin:0 auto;
  }
  .logo{
    font-family:'Anton',sans-serif;
    font-size:22px;
    letter-spacing:0.02em;
    display:flex;align-items:center;gap:10px;
  }
  .logo .dot{
    width:10px;height:10px;border-radius:50%;
    background:var(--tally);
    box-shadow:0 0 10px var(--tally);
    animation:pulse 1.8s ease-in-out infinite;
  }
  @keyframes pulse{
    0%,100%{opacity:1;}
    50%{opacity:0.35;}
  }
  .navlinks{display:flex;gap:32px;font-size:14px;color:var(--paper-dim);}
  .navlinks a{text-decoration:none;transition:color .2s;}
  .navlinks a:hover{color:var(--paper);}
  .cta-btn{
    font-family:'IBM Plex Mono',monospace;
    font-size:13px;
    letter-spacing:0.04em;
    background:var(--tally);
    color:var(--ink);
    border:none;
    padding:11px 20px;
    border-radius:3px;
    cursor:pointer;
    text-decoration:none;
    display:inline-flex;align-items:center;gap:8px;
    font-weight:500;
    transition:transform .15s ease, box-shadow .15s ease;
  }
  .cta-btn:hover{transform:translateY(-1px);box-shadow:0 6px 20px rgba(232,72,44,0.35);}
  .cta-btn::before{
    content:'';
    width:8px;height:8px;border-radius:50%;
    background:var(--ink);
  }

  /* hero */
  .hero{
    padding:100px 24px 60px;
    text-align:center;
    position:relative;
  }
  .eyebrow{
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;
    letter-spacing:0.18em;
    color:var(--chalk);
    margin-bottom:22px;
    display:inline-flex;
    gap:10px;
    align-items:center;
  }
  .eyebrow::before,.eyebrow::after{
    content:'';
    width:26px;height:1px;
    background:var(--stone);
  }
  h1.headline{
    font-size:clamp(38px,7vw,84px);
    line-height:0.98;
    max-width:900px;
    margin:0 auto;
  }
  h1.headline .accent{color:var(--tally);}
  .sub{
    max-width:540px;margin:26px auto 40px;
    color:var(--paper-dim);
    font-size:17px;
    line-height:1.6;
  }
  .hero-ctas{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;margin-bottom:70px;}
  .ghost-btn{
    font-family:'IBM Plex Mono',monospace;
    font-size:13px;
    padding:11px 20px;
    border:1px solid var(--line);
    border-radius:3px;
    text-decoration:none;
    color:var(--paper);
    transition:border-color .2s;
  }
  .ghost-btn:hover{border-color:var(--paper-dim);}

  /* timeline signature */
  .timeline-wrap{
    max-width:880px;
    margin:0 auto;
    background:var(--ink-2);
    border:1px solid var(--line);
    border-radius:8px;
    padding:28px 28px 22px;
    text-align:left;
  }
  .timeline-head{
    display:flex;justify-content:space-between;align-items:center;
    margin-bottom:20px;
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;
    color:var(--paper-dim);
  }
  .timeline-head .rec{color:var(--tally);display:flex;align-items:center;gap:6px;}
  .timeline-head .rec span{
    width:7px;height:7px;border-radius:50%;background:var(--tally);
    animation:pulse 1.2s ease-in-out infinite;
  }
  .timeline-track{
    position:relative;
    height:56px;
    background:linear-gradient(180deg, rgba(237,234,226,0.04), rgba(237,234,226,0.01));
    border-radius:4px;
    overflow:hidden;
  }
  .timeline-track svg{position:absolute;top:0;left:0;width:100%;height:100%;opacity:0.55;}
  .playhead{
    position:absolute;top:0;bottom:0;width:2px;
    background:var(--paper);
    left:0%;
    box-shadow:0 0 8px rgba(237,234,226,0.6);
    animation:scrub 8s linear infinite;
  }
  @keyframes scrub{
    0%{left:0%;}
    100%{left:100%;}
  }
  .mark{
    position:absolute;
    bottom:0;
    width:2px;
    background:var(--chalk);
    opacity:0;
    animation-name:markIn;
    animation-duration:.4s;
    animation-fill-mode:forwards;
    animation-timing-function:ease-out;
  }
  .mark-label{
    position:absolute;
    bottom:100%;
    margin-bottom:6px;
    left:50%;
    transform:translateX(-50%);
    font-family:'IBM Plex Mono',monospace;
    font-size:10px;
    color:var(--chalk);
    white-space:nowrap;
    opacity:0;
    animation-name:labelIn;
    animation-duration:.4s;
    animation-fill-mode:forwards;
  }
  @keyframes markIn{ to{opacity:1;height:100%;} }
  @keyframes labelIn{ to{opacity:1;} }
  .timeline-caption{
    margin-top:14px;
    font-family:'IBM Plex Mono',monospace;
    font-size:11px;
    color:var(--stone);
    display:flex;justify-content:space-between;
  }

  @media (prefers-reduced-motion: reduce){
    .playhead, .logo .dot, .timeline-head .rec span{animation:none;}
    .mark, .mark-label{animation:none;opacity:1;}
    .mark{height:100%;}
  }

  /* stats strip */
  .stats{
    border-top:1px solid var(--line);
    border-bottom:1px solid var(--line);
    padding:36px 24px;
  }
  .stats .wrap{display:flex;justify-content:space-between;flex-wrap:wrap;gap:24px;}
  .stat{text-align:center;flex:1;min-width:140px;}
  .stat .num{font-family:'Anton',sans-serif;font-size:clamp(28px,4vw,44px);color:var(--paper);}
  .stat .label{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--stone);letter-spacing:0.06em;margin-top:6px;}

  /* how it works — timecoded steps */
  section{padding:100px 24px;}
  .section-head{max-width:640px;margin:0 auto 64px;text-align:center;}
  .section-head .eyebrow{color:var(--tally);}
  .section-head h2{font-size:clamp(30px,5vw,50px);margin-top:14px;}
  .section-head p{color:var(--paper-dim);margin-top:16px;font-size:16px;line-height:1.6;}

  .steps{
    max-width:880px;margin:0 auto;
    border-left:1px solid var(--line);
  }
  .step{
    display:grid;
    grid-template-columns:110px 1fr;
    gap:28px;
    padding:34px 0 34px 32px;
    position:relative;
    border-bottom:1px solid var(--line);
  }
  .step:last-child{border-bottom:none;}
  .step::before{
    content:'';
    position:absolute;
    left:-5px;top:40px;
    width:9px;height:9px;
    background:var(--chalk);
    border-radius:50%;
  }
  .step .tc{
    font-family:'IBM Plex Mono',monospace;
    font-size:14px;color:var(--chalk);
    padding-top:2px;
  }
  .step h3{font-size:22px;margin-bottom:8px;}
  .step p{color:var(--paper-dim);font-size:15px;line-height:1.6;max-width:480px;}

  /* feature filmstrip */
  .filmstrip{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:1px;
    background:var(--line);
    border:1px solid var(--line);
    max-width:1080px;
    margin:0 auto;
    border-radius:8px;
    overflow:hidden;
  }
  .frame{
    background:var(--ink-2);
    padding:34px 28px;
    position:relative;
  }
  .frame::before,.frame::after{
    content:'';
    position:absolute;left:0;right:0;
    height:10px;
    background-image:repeating-linear-gradient(90deg, var(--ink) 0 6px, transparent 6px 16px);
    opacity:0.5;
  }
  .frame::before{top:0;}
  .frame::after{bottom:0;}
  .frame h3{font-size:19px;margin:10px 0 10px;}
  .frame p{color:var(--paper-dim);font-size:14px;line-height:1.6;}
  .frame .icon{
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;color:var(--tally);
    letter-spacing:0.08em;
  }

  @media (max-width:760px){
    .filmstrip{grid-template-columns:1fr;}
    .step{grid-template-columns:70px 1fr;}
  }

  /* pricing / final cta */
  .final-cta{
    text-align:center;
    background:var(--ink-2);
    border-top:1px solid var(--line);
    border-bottom:1px solid var(--line);
  }
  .final-cta h2{font-size:clamp(32px,6vw,56px);max-width:700px;margin:0 auto;}
  .final-cta p{color:var(--paper-dim);margin:18px auto 34px;max-width:480px;}

  footer{
    padding:40px 24px;
    display:flex;justify-content:space-between;align-items:center;
    flex-wrap:wrap;gap:16px;
    color:var(--stone);
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;
  }
  footer a{text-decoration:none;color:var(--stone);}
  footer a:hover{color:var(--paper-dim);}

  :focus-visible{
    outline:2px solid var(--chalk);
    outline-offset:3px;
  }
</style>
</head>
<body>

<header>
  <nav>
    <div class="logo"><span class="dot"></span>Theweb<span class="mono" style="color:var(--stone);font-size:14px;">.com</span></div>
    <div class="navlinks">
      <a href="#how">How it works</a>
      <a href="#features">Features</a>
      <a href="#pricing">Pricing</a>
    </div>
    <a href="#start" class="cta-btn">START FREE</a>
  </nav>
</header>
<div class="sprockets" aria-hidden="true">
  <span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span>
</div>

<main>
  <section class="hero">
    <div class="eyebrow">AUTO-CLIP · AUTO-POST</div>
    <h1 class="headline">Your channel<br>never sleeps.<br><span class="accent">Now your clips don't either.</span></h1>
    <p class="sub">Connect one YouTube channel. Theweb.com watches every upload, finds the moments people share, and posts the clips to TikTok, Reels, and Shorts — before you've finished your coffee.</p>
    <div class="hero-ctas">
      <a href="#start" class="cta-btn">START FREE TRIAL</a>
      <a href="#how" class="ghost-btn">SEE HOW IT CUTS →</a>
    </div>

    <div class="timeline-wrap">
      <div class="timeline-head">
        <span>channel: <span style="color:var(--paper)">@yourshow</span></span>
        <span class="rec"><span></span>SCANNING NEW UPLOAD</span>
      </div>
      <div class="timeline-track" id="track">
        <svg viewBox="0 0 100 56" preserveAspectRatio="none">
          <polyline points="0,40 5,32 10,44 15,20 20,36 25,28 30,42 35,18 40,34 45,46 50,24 55,38 60,30 65,44 70,20 75,36 80,26 85,42 90,32 95,40 100,30" fill="none" stroke="#6b6a63" stroke-width="0.6"/>
        </svg>
        <div class="playhead"></div>
        <div class="mark" style="left:14%; animation-delay:1.0s;">
          <div class="mark-label" style="animation-delay:1.0s;">0:42 reaction spike</div>
        </div>
        <div class="mark" style="left:38%; animation-delay:2.4s;">
          <div class="mark-label" style="animation-delay:2.4s;">2:11 punchline</div>
        </div>
        <div class="mark" style="left:63%; animation-delay:4.0s;">
          <div class="mark-label" style="animation-delay:4.0s;">4:56 hot take</div>
        </div>
        <div class="mark" style="left:85%; animation-delay:5.6s;">
          <div class="mark-label" style="animation-delay:5.6s;">6:30 payoff</div>
        </div>
      </div>
      <div class="timeline-caption">
        <span>00:00:00:00</span>
        <span>4 clips marked · 3 platforms queued</span>
        <span>00:08:12:00</span>
      </div>
    </div>
  </section>

  <div class="stats">
    <div class="wrap">
      <div class="stat"><div class="num">75K+</div><div class="label">CREATORS CONNECTED</div></div>
      <div class="stat"><div class="num">&lt;5 min</div><div class="label">FIRST CLIP POSTED</div></div>
      <div class="stat"><div class="num">3</div><div class="label">PLATFORMS, ONE UPLOAD</div></div>
      <div class="stat"><div class="num">0</div><div class="label">HOURS OF YOUR TIME</div></div>
    </div>
  </div>

  <section id="how">
    <div class="section-head">
      <div class="eyebrow mono">THE CUT</div>
      <h2>Set once. Let it run.</h2>
      <p>No editing software. No export queue. No manual posting. Just the moments worth watching, found and shipped automatically.</p>
    </div>
    <div class="steps">
      <div class="step">
        <div class="tc">00:00</div>
        <div><h3>Connect a channel</h3><p>Paste a YouTube URL or sign in with Google. Theweb.com starts watching for new uploads immediately.</p></div>
      </div>
      <div class="step">
        <div class="tc">00:04</div>
        <div><h3>Detect the moment</h3><p>The AI scans the full video for the reactions, punchlines, and hooks that tend to get shared.</p></div>
      </div>
      <div class="step">
        <div class="tc">00:09</div>
        <div><h3>Cut the clip</h3><p>Each moment is trimmed, reframed for vertical, and captioned — ready for short-form, automatically.</p></div>
      </div>
      <div class="step">
        <div class="tc">00:15</div>
        <div><h3>Post everywhere</h3><p>Clips publish straight to TikTok, Instagram, and YouTube Shorts. No downloading, no re-uploading.</p></div>
      </div>
    </div>
  </section>

  <section id="features">
    <div class="section-head">
      <div class="eyebrow mono">WHAT'S ON THE REEL</div>
      <h2>Built for the channel that already posts too much to clip by hand.</h2>
    </div>
    <div class="filmstrip">
      <div class="frame">
        <div class="icon">DETECT</div>
        <h3>Moment scoring</h3>
        <p>Every upload is scored for pacing, reaction, and payoff — not just cut at fixed intervals.</p>
      </div>
      <div class="frame">
        <div class="icon">REFRAME</div>
        <h3>Vertical by default</h3>
        <p>Faces and action stay in frame with automatic reframing, no manual cropping required.</p>
      </div>
      <div class="frame">
        <div class="icon">CAPTION</div>
        <h3>Auto captions</h3>
        <p>Burned-in captions generated from the audio, styled to match short-form norms.</p>
      </div>
      <div class="frame">
        <div class="icon">SCHEDULE</div>
        <h3>Posting cadence</h3>
        <p>Space clips out over the week instead of dumping them all at once.</p>
      </div>
      <div class="frame">
        <div class="icon">MULTI-CHANNEL</div>
        <h3>Run more than one show</h3>
        <p>Add additional channels as your roster grows, each with its own posting rules.</p>
      </div>
      <div class="frame">
        <div class="icon">EARN</div>
        <h3>Rewards campaigns</h3>
        <p>Opt into paid creator campaigns and get compensated for clips that perform.</p>
      </div>
    </div>
  </section>

  <section class="final-cta" id="start">
    <h2>Stop cutting your own clips.</h2>
    <p>Start a free trial, connect a channel, and watch the first clip go out before your next upload does.</p>
    <a href="#" class="cta-btn">START FREE TRIAL</a>
  </section>
</main>

<footer>
  <span>© 2026 Theweb.com</span>
  <span>
    <a href="#">Privacy</a> &nbsp;·&nbsp; <a href="#">Terms</a> &nbsp;·&nbsp; <a href="#">Support</a>
  </span>
</footer>

</body>
</html>
