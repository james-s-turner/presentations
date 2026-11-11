---
marp: true
title: Building WebApps with AI tools
author: James Turner — Esparter
paginate: true
size: 16:9
---

<!-- @format -->

<style>
/* ---------- Esparter theme (extracted from "Real World AI Impl on AWS") ---------- */
:root {
  --esp-blue:   #397BB8;   /* primary */
  --esp-bright: #278FD8;   /* accent  */
  --esp-teal:   #0097A7;   /* links   */
  --esp-green:  #2E9E8E;   /* logo teal-green */
  --esp-ink:    #23303a;
  --esp-grey:   #5b6b78;
  --esp-red:    #c0392b;
  --esp-orange: #d97a1e;
  --esp-gold:   #b5880f;
  --esp-footer-h: 64px;
}

section {
  font-family: Arial, Helvetica, sans-serif;
  font-size: 26px;
  color: var(--esp-ink);
  background: #ffffff;
  padding: 60px 72px 96px;   /* bottom padding clears the footer bar */
  line-height: 1.45;
}

/* ---------- Footer bar: blue band carrying the Esparter mark ---------- */
section::before {
  content: "";
  display: block;            /* the base theme sets display:table, which shrink-wraps to 0 */
  position: absolute;
  left: 0; right: 0; bottom: 0;
  height: var(--esp-footer-h);
  background-color: var(--esp-blue);
  background-image: url("assets/esparter-logo.png");
  background-repeat: no-repeat;
  background-position: right 40px center;
  background-size: auto 26px;
}

h1 { color: var(--esp-blue);   font-size: 46px; margin: 0 0 6px; font-weight: 800; }
h2 { color: var(--esp-blue);   font-size: 38px; margin: 0 0 18px; font-weight: 800;
     border-bottom: 3px solid var(--esp-bright); padding-bottom: 10px; }
h3 { color: var(--esp-bright); font-size: 27px; margin: 18px 0 4px; font-weight: 700; }

strong { color: var(--esp-blue); }
a { color: var(--esp-teal); }

ul, ol { margin-top: 6px; }
li { margin: 7px 0; }
ul > li::marker { color: var(--esp-bright); }

section.lead::before { display: none; }           /* the ribbon already provides the blue shelf */
footer { color: rgba(255,255,255,.7); font-size: 15px; }

/* page number — centred in the footer bar */
section::after {
  left: 0; right: 0; bottom: 0;
  height: var(--esp-footer-h);
  padding: 0;
  display: flex; align-items: center; justify-content: center;
  color: rgba(255,255,255,.9);
  font-size: 18px;
}

/* ---------- Title slide ---------- */
section.lead {
  background: url("assets/ribbon.png") no-repeat center center;
  background-size: cover;
  color: var(--esp-blue);
  display: block;
  padding: 54px 72px;
}
section.lead h1 {
  position: absolute; top: 110px; right: 72px;
  color: var(--esp-blue); font-size: 50px; line-height: 1.2;
  width: max-content; max-width: 62%; text-align: left; margin: 0;
}
section.lead h3 { color: var(--esp-blue); font-weight: 600; }
section.lead .who {
  position: absolute; left: 72px; top: 56px;
  font-size: 26px; line-height: 1.5; color: var(--esp-blue);
}
/* Cartoon filling the white space below the name */
section.lead .lead-pic {
  position: absolute; left: 72px; top: 170px;
  width: 330px;
}

/* Esparter mark sitting on the blue shelf of the ribbon image */
section.lead .lead-logo {
  position: absolute; right: 60px; bottom: 46px;
  width: 340px;
}

/* ---------- Prev / next buttons, in the footer bar ---------- */
.nav {
  position: absolute;
  left: 40px; bottom: 0; height: var(--esp-footer-h);
  display: flex; align-items: center; gap: 10px; z-index: 5;
}
.nav a {
  width: 34px; height: 34px; border-radius: 50%;
  border: 2px solid rgba(255,255,255,.8); color: #fff;
  display: flex; align-items: center; justify-content: center;
  font-size: 25px; font-weight: 700; line-height: 1; padding-bottom: 4px;
  text-decoration: none;
}

/* ---------- Section divider ---------- */
section.section {
  background: linear-gradient(135deg, #21486b 0%, var(--esp-blue) 100%);
  color: #fff; display: flex; flex-direction: column; justify-content: center;
}
section.section h1 { color: #fff; font-size: 52px; }
section.section p  { color: rgba(255,255,255,.85); font-size: 24px; }

/* closing statement */
section.section .ampl { max-width: 1000px; margin: 30px auto 0; }
section.section .ampl p { color: #fff; font-size: 31px; line-height: 1.4; margin: 0 0 26px; }
section.section .ampl p:last-child { margin-bottom: 0; }
section.section .ampl b { color: #fff; font-weight: 800; }
section.section .ampl .up   { color: #7fe3cf; font-weight: 800; }
section.section .ampl .down { color: #ffb0a0; font-weight: 800; }
section.section .amp-pic { display: block; margin: 30px auto 0; width: 300px;
                           border-radius: 10px; box-shadow: 0 8px 22px rgba(0,0,0,.28); }

/* ---------- Bio timeline row ---------- */
.timeline { display: flex; gap: 26px; margin-top: 80px; align-items: center; }
.timeline figure { flex: 1; margin: 0; text-align: center; }
.timeline img { width: 100%; height: 300px; object-fit: cover; border-radius: 8px;
                box-shadow: 0 6px 18px rgba(33,72,107,.18); }
.timeline img.left { object-position: left center; }

/* ---------- Two columns ---------- */
.cols { display: flex; gap: 44px; }
.cols > div { flex: 1; }
.good h3 { color: var(--esp-green); }
.bad  h3 { color: var(--esp-red); }

strong.warn { color: var(--esp-red); }

/* ---------- Phase badge, top-right of a slide ---------- */
.badge {
  position: absolute; top: 22px; right: 40px;
  background: var(--esp-green); color: #fff;
  font-size: 17px; font-weight: 800; letter-spacing: 1.6px;
  padding: 6px 18px; border-radius: 999px;
  box-shadow: 0 3px 10px rgba(33,72,107,.20);
}
.badge.build  { background: var(--esp-orange); }
.badge.verify { background: var(--esp-red); }
.badge.deploy { background: var(--esp-gold); }

/* inline pill: the phase badges, used as step titles in a list */
.pill {
  display: inline-block; background: var(--esp-blue); color: #fff;
  font-size: 19px; font-weight: 800; letter-spacing: 1.5px;
  padding: 4px 15px; border-radius: 999px; margin-right: 4px;
  box-shadow: 0 3px 10px rgba(33,72,107,.20);
}
.pill.specify { background: var(--esp-green); }
.pill.build   { background: var(--esp-orange); }
.pill.verify  { background: var(--esp-red); }
.pill.deploy  { background: var(--esp-gold); }

/* ---------- Centred statement slide ---------- */
.no-agents { display: block; margin: 26px auto 0; width: 140px; height: 140px;
             filter: drop-shadow(0 4px 10px rgba(33,72,107,.25)); }
.statement { text-align: center; margin: 26px 0 0; font-size: 40px;
             font-weight: 800; line-height: 1.35; color: var(--esp-ink); }
.statement b  { color: var(--esp-blue); }
.statement .no { color: var(--esp-red); }

/* ---------- Executable-spec name cloud ---------- */
.subline { text-align: center; color: var(--esp-grey); font-size: 19px;
           letter-spacing: .06em; margin: -6px 0 0; }
.aka { text-align: center; color: var(--esp-grey); font-size: 20px; margin: 20px 0 0; }
.aka b { color: var(--esp-blue); font-weight: 800; }
.warnline { text-align: center; color: var(--esp-red); font-size: 22px;
            font-weight: 800; letter-spacing: .02em; margin: 12px 0 0; }
.capline { text-align: center; color: var(--esp-blue); font-size: 22px;
           font-weight: 800; letter-spacing: .02em; margin: 12px 0 0; }

/* ---------- Side-by-side road scenes ---------- */
.roads { margin-top: 26px; align-items: center; gap: 34px; }
.roads img { display: block; margin: 0 auto; border-radius: 10px;
             box-shadow: 0 5px 16px rgba(33,72,107,.16); }
.roads p { margin: 0; }
.roads p + p { margin-top: 22px; }
.roads div + p { margin-top: 26px; }
.roads .scene { flex: 0 0 auto; }
.roads .entropy { flex: 1; text-align: center; }

/* a big red cross struck over an image */
.crossed { position: relative; display: inline-block; }
.crossed .x { position: absolute; left: 0; top: 0; width: 100%; height: 100%; }
.crossed .x line { stroke: var(--esp-red); stroke-width: 15; stroke-linecap: round;
                   vector-effect: non-scaling-stroke; opacity: .92; }
.specset { display: flex; flex-wrap: wrap; justify-content: center; align-items: center;
           gap: 15px 17px; max-width: 1040px; margin: 26px auto 0; }
.sbadge {
  --a: 0deg;
  background: #fff; border: 2px solid #d7e3ee; border-radius: 12px;
  padding: 9px 17px; box-shadow: 0 5px 14px rgba(33,72,107,.13);
  display: flex; flex-direction: column; align-items: center; gap: 2px;
  transform: rotate(var(--a));
}
.sbadge .acr  { font-size: 21px; font-weight: 800; line-height: 1.15; color: var(--esp-ink); }
.sbadge .full { font-size: 12px; color: var(--esp-grey); letter-spacing: .04em; }
.sbadge.core { border-color: var(--esp-blue); }
.sbadge.core .acr { color: var(--esp-blue); }
.sbadge.rel  { border-color: var(--esp-green); }
.sbadge.rel .acr  { color: var(--esp-green); }
.sbadge.tool { border-color: var(--esp-orange); }
.sbadge.tool .acr { color: var(--esp-orange); }

/* ---------- Numbered property rows ---------- */
.props { max-width: 900px; margin: 26px auto 0; display: flex; flex-direction: column; gap: 15px; }
.prop  { display: flex; align-items: center; gap: 22px;
         background: #f7fbfe; border: 2px solid #d7e3ee; border-left: 7px solid var(--esp-bright);
         border-radius: 14px; padding: 14px 24px; box-shadow: 0 4px 12px rgba(33,72,107,.10); }
.prop-num { flex: none; width: 46px; height: 46px; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 20px; font-weight: 800; color: #fff; background: var(--esp-blue); }
.prop-text { font-size: 25px; font-weight: 700; line-height: 1.2; color: var(--esp-ink); }
.prop-text small { display: block; font-size: 15px; font-weight: 400;
                   color: var(--esp-grey); letter-spacing: .03em; margin-top: 4px; }
.prop-icon { flex: none; margin-left: auto; width: 60px; height: 60px;
             filter: drop-shadow(0 3px 6px rgba(33,72,107,.25)); }
.prop-text .truth { color: var(--esp-ink); font-size: 16px; letter-spacing: .04em; margin-top: 3px; }
.prop-text .truth b { color: var(--esp-red); font-weight: 800; letter-spacing: .08em; }
.prop:nth-child(2) { border-left-color: var(--esp-orange); }
.prop:nth-child(2) .prop-num { background: var(--esp-orange); }
.prop:nth-child(3) { border-left-color: var(--esp-green); }
.prop:nth-child(3) .prop-num { background: var(--esp-green); }
.prop:nth-child(4) { border-left-color: var(--esp-blue); }
.prop:nth-child(4) .prop-num { background: var(--esp-bright); }
.prop:nth-child(5) { border-left-color: var(--esp-orange); }
.prop:nth-child(5) .prop-num { background: var(--esp-orange); }
.prop:nth-child(6) { border-left-color: var(--esp-green); }
.prop:nth-child(6) .prop-num { background: var(--esp-green); }
.prop:nth-child(7) { border-left-color: var(--esp-blue); }
.prop:nth-child(7) .prop-num { background: var(--esp-bright); }

/* compact variant: more rows, no sub-lines */
.props.tight { gap: 8px; margin-top: 18px; }
.props.tight .prop { padding: 8px 20px; gap: 18px; }
.props.tight .prop-num { width: 34px; height: 34px; font-size: 17px; }
.props.tight .prop-text { font-size: 23px; }

.muted { color: var(--esp-grey); }
small { color: var(--esp-grey); }

/* ---------- Attention: "mole" example ---------- */
.moletag { font-size: 22px; color: var(--esp-grey); margin: 14px 0 2px; }
.moletag b { color: var(--esp-blue); }
.mole-rows { display: flex; flex-direction: column; gap: 9px; margin: 12px 0 8px; }
.mole-row { display: flex; align-items: center; gap: 18px; }
.mole-row:nth-child(odd)  { justify-content: flex-start; }
.mole-row:nth-child(even) { justify-content: flex-end; }
.mole-row .sent { font-size: 25px; }
.mole-row .drv  { background: var(--esp-bright); color: #fff; padding: 2px 10px; border-radius: 6px; font-weight: 700; }
.mole-row .mole { border: 3px solid var(--esp-blue); color: var(--esp-blue); padding: 1px 10px; border-radius: 6px; font-weight: 800; }
.mole-row .pic { width: 164px; height: 92px; object-fit: cover; border-radius: 8px;
                 box-shadow: 0 4px 12px rgba(33,72,107,.20); }
.legend { font-size: 18px; color: var(--esp-grey); }
.legend b { color: var(--esp-blue); }

/* ---------- OrderWhizz code-size table ---------- */
.kloc { align-items: flex-start; }
.kloc .tbl { flex: 1 1 auto; }
.kloc .shot { flex: 0 0 300px; text-align: center; }
.kloc .shot img { border-radius: 8px; box-shadow: 0 6px 18px rgba(33,72,107,.18); }
.kloc table { border-collapse: collapse; font-size: 19px; width: 100%; }
.kloc th { color: var(--esp-blue); border-bottom: 2px solid var(--esp-bright); }
.kloc th, .kloc td { padding: 5px 12px; }
.kloc tbody tr:nth-child(even) { background: #f7fbfe; }

/* ---------- Context window stack ---------- */
.ctx { max-width: 780px; margin: 20px auto 0; }
.ctx .win { border: 3px solid var(--esp-bright); border-radius: 12px; padding: 14px 16px; background: #f7fbfe; }
.ctx .win-label { text-align: center; color: var(--esp-blue); font-weight: 800; font-size: 20px; margin-bottom: 10px; letter-spacing: .5px; }
.ctx .layer { background: #eef5fb; border-left: 6px solid var(--esp-bright); border-radius: 6px; padding: 10px 16px; margin: 8px 0; font-size: 21px; }
.ctx .layer b { color: var(--esp-blue); }
.ctx .layer small { color: var(--esp-grey); }

/* ---------- Very large centred link ---------- */
.biglink { text-align: center; margin: 18px 0 0; }
.biglink a { color: var(--esp-bright); font-size: 40px; font-weight: 800; text-decoration: none; }

/* ---------- Two pictures side by side ---------- */
.pair { display: flex; gap: 44px; align-items: center; justify-content: center; margin-top: 8px; }
.pair p { margin: 0; }
.pair img { border-radius: 8px; box-shadow: 0 6px 18px rgba(33,72,107,.18); }

/* ---------- Labelled arrow between a pair of images ---------- */
.cope { display: flex; flex-direction: column; align-items: center; gap: 10px; flex: none; }
.cope .lbl { color: var(--esp-red); font-size: 22px; font-weight: 800; white-space: nowrap; }
.cope svg { width: 130px; height: 34px; }

/* ---------- Oversized single numeral ---------- */
.bigzero { display: flex; align-items: center; justify-content: center; height: 480px; }
.bigzero span { color: var(--esp-red); font-size: 620px; font-weight: 800; line-height: 0.78; }
</style>

<!-- _class: lead -->
<!-- _paginate: false -->

# Building WebApps<br>with AI tools

<div class="who">James Turner<br>Technical Director, Esparter</div>

<img class="lead-pic" src="assets/meaningless-stats.png" alt="Museum of Meaningless Metrics cartoon">

<img class="lead-logo" src="assets/esparter-logo.png" alt="Esparter">

<div class="nav"><a href="#2" title="Next slide">&rsaquo;</a></div>

---

## A bit about me — what I've built

<div class="timeline">
  <figure>
    <img src="assets/zx81.png" alt="Sinclair ZX81">
  </figure>
  <figure>
    <img src="assets/green-screens.png" alt="Green-screen terminals">
  </figure>
  <figure>
    <img src="assets/sun-sparcstation.jpg" class="left" alt="Sun SPARCstation Unix workstation">
  </figure>
  <figure>
    <img src="assets/caplin-fx.png" alt="Caplin FX trading web app">
  </figure>
</div>

<div class="nav"><a href="#1" title="Previous slide">&lsaquo;</a><a href="#3" title="Next slide">&rsaquo;</a></div>

---

## Lines of PHP I have written

<div class="bigzero"><span>0</span></div>

<div class="nav"><a href="#2" title="Previous slide">&lsaquo;</a><a href="#4" title="Next slide">&rsaquo;</a></div>

---

## What we'll cover

<div class="props">
  <div class="prop"><div class="prop-num">1</div><div class="prop-text">How LLMs actually work<small>Vectors, attention, and why context is everything</small></div></div>
  <div class="prop"><div class="prop-num">2</div><div class="prop-text">Some pitfalls<small>Where these tools fall down, and how to spot it</small></div></div>
  <div class="prop"><div class="prop-num">3</div><div class="prop-text">Building web apps with it<small>Specify, build, verify, deploy</small></div></div>
  <div class="prop"><div class="prop-num">4</div><div class="prop-text">Summary and questions<small>AI is an amplifier — it magnifies the discipline you already have</small></div></div>
</div>

<div class="nav"><a href="#3" title="Previous slide">&lsaquo;</a><a href="#5" title="Next slide">&rsaquo;</a></div>

---

<!-- _class: section -->

# First — how LLMs actually work

Three ideas that explain _why_ these tools behave the way they do — and how to get the best out of them.

<div class="nav"><a href="#4" title="Previous slide">&lsaquo;</a><a href="#6" title="Next slide">&rsaquo;</a></div>

---

## 3brown1blue

![w:720 center](assets/3brown-1blue.png)

<div class="biglink"><a href="https://www.youtube.com/3blue1brown">https://www.youtube.com/3blue1brown</a></div>

<div class="nav"><a href="#5" title="Previous slide">&lsaquo;</a><a href="#7" title="Next slide">&rsaquo;</a></div>

---

## Meaning is encoded as vectors

![w:640 center](assets/embeddings.svg)

Every word becomes a point in space — **similar meanings sit close, and relationships become directions**: `king − man + woman ≈ queen`.

<div class="nav"><a href="#6" title="Previous slide">&lsaquo;</a><a href="#8" title="Next slide">&rsaquo;</a></div>

---

## Attention — meaning comes from context

<div class="mole-rows">
  <div class="mole-row">
    <div class="sent">American <span class="drv">shrew</span> <span class="mole">mole</span></div>    <img class="pic" src="assets/mole-animal.jpg" alt="the burrowing animal">
  </div>
  <div class="mole-row">
    <div class="sent">One <span class="mole">mole</span> of <span class="drv">carbon dioxide</span></div>    <img class="pic" src="assets/mole-chem.jpg" alt="a chemistry unit">
  </div>
  <div class="mole-row">
    <div class="sent">Take a <span class="drv">biopsy</span> of the <span class="mole">mole</span></div>    <img class="pic" src="assets/mole-skin.jpg" alt="a skin lesion">
  </div>
  <div class="mole-row">
    <div class="sent">The agency finally <span class="drv">exposed</span> the <span class="mole">mole</span></div>    <img class="pic" src="assets/mole-spy.jpg" alt="a spy">
  </div>
</div>

<div class="nav"><a href="#7" title="Previous slide">&lsaquo;</a><a href="#9" title="Next slide">&rsaquo;</a></div>

---

## …but attention isn't free — it grows as n²

![w:940 center](assets/cost-n2.svg)

<div class="nav"><a href="#8" title="Previous slide">&lsaquo;</a><a href="#10" title="Next slide">&rsaquo;</a></div>

---

## The dumb / smart zone

![w:920 center](assets/dumb-smart-zone.svg)

<div class="nav"><a href="#9" title="Previous slide">&lsaquo;</a><a href="#11" title="Next slide">&rsaquo;</a></div>

---

## OOOPs - forgets

![w:1000 center](assets/claude-snafu/claude-ignore-instructions.png)

<div class="nav"><a href="#10" title="Previous slide">&lsaquo;</a><a href="#12" title="Next slide">&rsaquo;</a></div>

---

## What Claude puts in the context

<div class="ctx">
  <div class="win">
    <div class="win-label">◗ THE CONTEXT WINDOW — rebuilt every turn</div>
    <div class="layer"><b>System prompt &amp; tools</b> &nbsp;<small>— what it is and what it's allowed to do</small></div>
    <div class="layer"><b>Your project rules</b> &nbsp;<small>— CLAUDE.md, conventions, do's &amp; don'ts</small></div>
    <div class="layer"><b>The files it chose to read</b> &nbsp;<small>— just the relevant ones, not the whole repo</small></div>
    <div class="layer"><b>Your request + the conversation so far</b></div>
    <div class="layer"><b>Tool results</b> &nbsp;<small>— command output, errors, test runs it fed back in</small></div>
  </div>
</div>

<div class="legend" style="margin-top:14px">Good prompting packing the SMART zone.</div>

<div class="nav"><a href="#11" title="Previous slide">&lsaquo;</a><a href="#13" title="Next slide">&rsaquo;</a></div>

---

## Subagents and skills

![w:760 center](assets/serverside-skill.png)

<div class="nav"><a href="#12" title="Previous slide">&lsaquo;</a><a href="#14" title="Next slide">&rsaquo;</a></div>

---

<!-- _class: section -->

# Some pitfalls

Where these tools fall down — and what it looks like when they do.

<div class="nav"><a href="#13" title="Previous slide">&lsaquo;</a><a href="#15" title="Next slide">&rsaquo;</a></div>

---

## OOOOPs — Skills still ignored

![w:1000 center](assets/claude-snafu/must-use-typecheck-macro.png)

![w:1000 center](assets/claude-snafu/type-macro-excuse.png)

<div class="nav"><a href="#14" title="Previous slide">&lsaquo;</a><a href="#16" title="Next slide">&rsaquo;</a></div>

---

## OOOOPs — bad training data

![w:850 center](assets/claude-snafu/bad-training-data.png)

<div class="nav"><a href="#15" title="Previous slide">&lsaquo;</a><a href="#17" title="Next slide">&rsaquo;</a></div>

---

## OOOOPs — does not "understand"

![w:850 center](assets/claude-snafu/does-not-understand.png)

<div class="nav"><a href="#16" title="Previous slide">&lsaquo;</a><a href="#18" title="Next slide">&rsaquo;</a></div>

---

## OOOOPs — Frequency Bias

![w:850 center](assets/claude-snafu/frequency-bias.png)

<div class="nav"><a href="#17" title="Previous slide">&lsaquo;</a><a href="#19" title="Next slide">&rsaquo;</a></div>

---

## OOOOPs — Code bloat

![w:1000 center](assets/claude-snafu/code-bloat.png)

<div class="nav"><a href="#18" title="Previous slide">&lsaquo;</a><a href="#20" title="Next slide">&rsaquo;</a></div>

---

## OOOOPs - addition bias

![w:850 center](assets/llm-additive-bias.png)

<div class="nav"><a href="#19" title="Previous slide">&lsaquo;</a><a href="#21" title="Next slide">&rsaquo;</a></div>

---

## Rube Goldberg, Heath Robinson

<div class="pair">

![w:500 a Rube Goldberg machine](assets/rube-goldberg.png)

![w:320 a Heath Robinson contraption](assets/heath-robinson.png)

</div>

<div class="nav"><a href="#20" title="Previous slide">&lsaquo;</a><a href="#22" title="Next slide">&rsaquo;</a></div>

---

## Never trust the output of an LLM

![w:430 center](assets/shoot-in-foot%20Small.jpeg)

<div class="nav"><a href="#21" title="Previous slide">&lsaquo;</a><a href="#23" title="Next slide">&rsaquo;</a></div>

---

<!-- _class: section -->

# So — building web apps with it

How I actually put this to work day to day.

<div class="nav"><a href="#22" title="Previous slide">&lsaquo;</a><a href="#24" title="Next slide">&rsaquo;</a></div>

---

## OrderWhizz

<div class="cols kloc">
<div class="shot">

![w:300](assets/orderwhizz-buy%20Small.jpeg)

</div>
<div class="tbl">

| App                   | Technology             |    KLOC | Test KLOC |
| --------------------- | ---------------------- | ------: | --------: |
| Seller Admin UI       | React 19, Tailwind     |      55 |        12 |
| OrderWhizz Admin UI   | React 19, Tailwind     |      15 |         4 |
| Buy UI                | Svelte 3, Tailwind     |      17 |         8 |
| QR Hardware scanner   | React 19               |       3 |    MANUAL |
| QR Phone scanner      | Svelte 4, Tailwind     |       2 |    MANUAL |
| Server Business Logic | TypeScript, AWS Lambda |      45 |        36 |
| Server Ancilliary     | TypeScript, AWS Lambda |      10 |         2 |
| **Total**             |                        | **147** |    **62** |

</div>
</div>

<div class="nav"><a href="#23" title="Previous slide">&lsaquo;</a><a href="#25" title="Next slide">&rsaquo;</a></div>

---

## My AI workflow

- **Small features** - agile!
- **Explore** - _throw-away_ UI prototypes, ask the model
- <span class="pill specify">SPECIFY</span> HITL (human in the loop)
- <span class="pill build">BUILD</span> automated, AFK (away from keyboard)
- <span class="pill verify">VERIFY + FIX</span> <strong class="warn">GUARD RAILS</strong>
- <span class="pill deploy">DEPLOY</span>

<div class="nav"><a href="#24" title="Previous slide">&lsaquo;</a><a href="#26" title="Next slide">&rsaquo;</a></div>

---

<div class="badge">SPECIFY</div>

## The Brief

![w:900 center](assets/members-brief.png)

<div class="nav"><a href="#25" title="Previous slide">&lsaquo;</a><a href="#27" title="Next slide">&rsaquo;</a></div>

---

<div class="badge">SPECIFY</div>

## SKILL: Grill Me

![w:900 center](assets/grill-with-docs.png)

<div class="nav"><a href="#26" title="Previous slide">&lsaquo;</a><a href="#28" title="Next slide">&rsaquo;</a></div>

---

<div class="badge">SPECIFY</div>

## Data Dictionary

![w:900 center](assets/data-dictionary.png)

<div class="aka">AKA <b>Ubiquitous Language</b> — <i>Domain Driven Design</i>, Eric Evans</div>

<div class="nav"><a href="#27" title="Previous slide">&lsaquo;</a><a href="#29" title="Next slide">&rsaquo;</a></div>

---

<div class="badge">SPECIFY</div>

## SKILL: Product Requirement Document (PRD)

![w:900 center](assets/to-prd.png)

<div class="nav"><a href="#28" title="Previous slide">&lsaquo;</a><a href="#30" title="Next slide">&rsaquo;</a></div>

---

<div class="badge">SPECIFY</div>

## Example PRD

![w:900 center](assets/member-prd.png)

<div class="nav"><a href="#29" title="Previous slide">&lsaquo;</a><a href="#31" title="Next slide">&rsaquo;</a></div>

---

<div class="badge">SPECIFY</div>

## SKILL: Generate tasks

![w:900 center](assets/to-issues.png)

<div class="nav"><a href="#30" title="Previous slide">&lsaquo;</a><a href="#32" title="Next slide">&rsaquo;</a></div>

---

<div class="badge">SPECIFY</div>

## Example Issue

![w:560 center](assets/edit-member-issue.png)

<div class="nav"><a href="#31" title="Previous slide">&lsaquo;</a><a href="#33" title="Next slide">&rsaquo;</a></div>

---

<div class="badge build">BUILD</div>

## The Ralph Wiggum loop

![w:475 center](assets/ralph-wiggum.png)

<div class="nav"><a href="#32" title="Previous slide">&lsaquo;</a><a href="#34" title="Next slide">&rsaquo;</a></div>

---

<div class="badge verify">VERIFY</div>

## Executable Specifications

<div class="subline">the spec and the tests become one artifact</div>

<div class="specset">
  <div class="sbadge core" style="--a:-7deg"><span class="acr">BDD</span><span class="full">Behaviour-Driven Development</span></div>
  <div class="sbadge core" style="--a:5deg"><span class="acr">ATDD</span><span class="full">Acceptance Test-Driven Development</span></div>
  <div class="sbadge core" style="--a:-4deg"><span class="acr">TDD</span><span class="full">Test-Driven Development</span></div>
  <div class="sbadge core" style="--a:6deg"><span class="acr">Specification by Example</span></div>
  <div class="sbadge rel" style="--a:4deg"><span class="acr">Executable Specifications</span></div>
  <div class="sbadge rel" style="--a:-6deg"><span class="acr">Living Documentation</span></div>
  <div class="sbadge rel" style="--a:7deg"><span class="acr">Example-Driven Development</span></div>
  <div class="sbadge rel" style="--a:-3deg"><span class="acr">Example Mapping</span></div>
  <div class="sbadge rel" style="--a:5deg"><span class="acr">Acceptance Testing</span></div>
  <div class="sbadge tool" style="--a:-5deg"><span class="acr">Story Testing</span></div>
  <div class="sbadge tool" style="--a:8deg"><span class="acr">Gherkin / Cucumber</span></div>
  <div class="sbadge tool" style="--a:-8deg"><span class="acr">Keyword-Driven Testing</span></div>
</div>

<div class="nav"><a href="#33" title="Previous slide">&lsaquo;</a><a href="#35" title="Next slide">&rsaquo;</a></div>

---

<div class="badge verify">VERIFY</div>

## Architected for Testing

![w:900 center](assets/spa-vs-server-rendered.svg)

<div class="nav"><a href="#34" title="Previous slide">&lsaquo;</a><a href="#36" title="Next slide">&rsaquo;</a></div>

---

<div class="badge verify">VERIFY</div>

## Properties of a good executable spec

<div class="props">
  <div class="prop">
    <div class="prop-num">1</div>
    <div class="prop-text">Understandable by a human <small>a domain expert can read it</small></div>
  </div>
  <div class="prop">
    <div class="prop-num">2</div>
    <div class="prop-text">Defines behaviour <small>no implementation details</small><small class="truth">Single source of <b>TRUTH</b></small></div>
    <svg class="prop-icon" viewBox="0 0 100 100" role="img" aria-label="No-AI sign: AI struck through">
      <circle cx="50" cy="50" r="38" fill="#ffffff" stroke="#c0392b" stroke-width="11"/>
      <text x="50" y="51" text-anchor="middle" dominant-baseline="central"
            font-family="Arial, Helvetica, sans-serif" font-size="46" font-weight="800" fill="#23303a">AI</text>
      <line x1="23.1" y1="23.1" x2="76.9" y2="76.9" stroke="#c0392b" stroke-width="6"/>
    </svg>
  </div>
  <div class="prop">
    <div class="prop-num">3</div>
    <div class="prop-text">Easily debuggable <small>fluent style, not GWT</small></div>
  </div>
  <div class="prop">
    <div class="prop-num">4</div>
    <div class="prop-text">Implemented as a DSL <small>Domain Specific Language</small></div>
  </div>
</div>

<div class="nav"><a href="#35" title="Previous slide">&lsaquo;</a><a href="#37" title="Next slide">&rsaquo;</a></div>

---

<div class="badge verify">VERIFY</div>

## Example Spec Test (PEST testing framework ?)

![w:860 center](assets/executable-spec.png)

<div class="capline">Tests the API</div>

<div class="nav"><a href="#36" title="Previous slide">&lsaquo;</a><a href="#38" title="Next slide">&rsaquo;</a></div>

---

<div class="badge verify">VERIFY</div>

## Deep modules, narrow APIs

![w:780 center](assets/deep-modules.svg)

<div class="warnline">Make sure AI does not break module architecture</div>

<div class="nav"><a href="#37" title="Previous slide">&lsaquo;</a><a href="#39" title="Next slide">&rsaquo;</a></div>

---

<div class="badge verify">VERIFY</div>

## Tunnel vision

![w:660 center](assets/view-with-tunnel-vision-704x472.jpg)

<div class="nav"><a href="#38" title="Previous slide">&lsaquo;</a><a href="#40" title="Next slide">&rsaquo;</a></div>

---

<div class="badge verify">VERIFY</div>

## Other verification

<div class="props tight">
  <div class="prop"><div class="prop-num">1</div><div class="prop-text">TypeScript / ESLint (PHP Stan ??)</div></div>
  <div class="prop"><div class="prop-num">2</div><div class="prop-text">Look for duplication</div></div>
  <div class="prop"><div class="prop-num">3</div><div class="prop-text">Create intention-revealing names for functions</div></div>
  <div class="prop"><div class="prop-num">4</div><div class="prop-text">Group related functions in the same file</div></div>
  <div class="prop"><div class="prop-num">5</div><div class="prop-text">Security</div></div>
  <div class="prop"><div class="prop-num">6</div><div class="prop-text">Cyclomatic complexity</div></div>
  <div class="prop"><div class="prop-num">7</div><div class="prop-text">Code coverage</div></div>
</div>

<div class="capline">Automate with skills and agents</div>

<div class="nav"><a href="#39" title="Previous slide">&lsaquo;</a><a href="#41" title="Next slide">&rsaquo;</a></div>

---

<div class="badge verify">VERIFY</div>

## Guard rails off

<div class="pair">

![h:300 entropy](assets/entropy.png)

<div class="cope">
  <div class="lbl">LLM can't cope</div>
  <svg viewBox="0 0 130 34" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <line x1="2" y1="17" x2="104" y2="17" stroke="#c0392b" stroke-width="9" stroke-linecap="round"/>
    <polygon points="100,2 128,17 100,32" fill="#c0392b"/>
  </svg>
</div>

![h:300 an explosion](assets/explosion.svg)

</div>

<div class="nav"><a href="#40" title="Previous slide">&lsaquo;</a><a href="#42" title="Next slide">&rsaquo;</a></div>

---

<div class="badge deploy">DEPLOY</div>

## Integrate Code

### Larger code changes than humans

<div class="roads">

![w:560 continuous integration](assets/ContinuousIntegration.png)

</div>

<div class="nav"><a href="#41" title="Previous slide">&lsaquo;</a><a href="#43" title="Next slide">&rsaquo;</a></div>

---

<div class="badge deploy">DEPLOY</div>

## Update Environment

<div class="cols roads">
<div class="scene">

![w:520 CDK deployment script](assets/cdk-script.png)

<div class="capline">AWS CDK config</div>

</div>
<div class="entropy">

<div class="statement">Build and run scripts</div>

<div class="warnline">DON'T give the harness production access</div>

</div>
</div>

<div class="nav"><a href="#42" title="Previous slide">&lsaquo;</a><a href="#44" title="Next slide">&rsaquo;</a></div>

---

## The effort has moved

<div class="roads">

<div class="capline">Previously</div>

![w:780 effort split, previously](assets/effort-split.svg)

![w:780 effort split, with AI](assets/effort-split-dumbbell.svg)

<div class="capline">With AI</div>

</div>

<div class="nav"><a href="#43" title="Previous slide">&lsaquo;</a><a href="#45" title="Next slide">&rsaquo;</a></div>

---

## DORA's software delivery performance metrics

<div class="subline"><a href="https://dora.dev/guides/dora-metrics/">https://dora.dev/guides/dora-metrics/</a></div>

<div class="roads">

![w:720 DORA metrics](assets/dora-stats.png)

</div>

<div class="nav"><a href="#44" title="Previous slide">&lsaquo;</a><a href="#46" title="Next slide">&rsaquo;</a></div>

---

<!-- _class: section -->

# Summary and questions

<div class="ampl">

<p>For teams with <b>solid foundations</b> and strong software engineering practices, AI is a <span class="up">force multiplier</span>.</p>

<p>For teams with <b>broken processes</b> and dysfunctional systems, AI <span class="down">magnifies the chaos</span>.</p>

</div>

<img class="amp-pic" src="assets/amplifier.png" alt="a hi-fi amplifier">

<div class="nav"><a href="#45" title="Previous slide">&lsaquo;</a></div>
