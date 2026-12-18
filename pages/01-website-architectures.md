---
layout: section
transition: view-transition
---

# Why are we building websites? {.inline.view-transition-title}

---
clicks: 1
---

## Why are we building websites? {.inline.view-transition-title}

<section text-6xl mt-30 text-center>
<span inline-block
  v-motion
  :initial="{x: 134}"
  :click-1="{x: -14}">to provide</span>
<span inline-block 
  v-motion
  :initial="{opacity: 0}"
  :click-1="{opacity: 1}">interactive</span>
<span inline-block
  v-motion
  :initial="{x: -134}"
  :click-1="{x: 14}">content</span>
<br/>
<button @click="$slidev.nav.next" title="Next slide" class="slidev-icon-btn" v-motion :initial="{opacity: 1}" :click-1="{opacity: 0}">
  <carbon:caret-right />
</button>
</section>

---

Modern websites became apps you re-download every time you open them

<img m-auto src="https://imgs.xkcd.com/comics/installing.png">

---

# Websites provide a common platform

to render pixels on all kinds of screens

<section mt-20 flex justify-center gap-20>
<logos-html5 w-40 h-40
  v-motion
  :initial="{x: -500}"
  :enter="{x: 0, transition: {delay: 500}}"/>
<logos-css3 w-40 h-40
  v-motion
  :initial="{y: 500}"
  :enter="{y: 0, transition:{ delay: 1000}}"/>
<logos-javascript w-32 h-32 mt-8
  v-motion
  :initial="{x: 500}"
  :enter="{x: 0, transition: {delay: 1700}}"/>
</section>

---
layout: section
transition: view-transition
---

# When and where do we render the HTML, CSS and JS? {.inline.view-transition-title}

---

## When and where do we render the HTML, CSS and JS? {.inline.view-transition-title}

There are so many options

<v-clicks mt-10 text-xl>

<li>Server side rendering (SSR) <small ml-5>← how the web worked in the beginning</small></li>
<li>Client side rendering (CSR) <small ml-5>← how <logos-angular/> and <logos-react/> worked in the beginning</small></li>
<li>Static site generation (SSG) <small ml-5>← how <logos-astro/> / <logos-eleventy/> / <logos-hugo/> / <logos-jekyll/> work </small></li>
<li>All of the above <small ml-31>← how most of the web should work</small></li>

</v-clicks>

<img abs-br src="../assets/why-not-both.png" width=400 v-click=4 />

---

## It depends...

on your specific use case

<v-clicks text-xl>

<li>How often is your content changing</li>
<li>How personalized is the content</li>
<li>How big is your website / individual pages</li>
<li>How much compute is available</li>
<li>How high is the bandwidth</li>
<li>Does it need to work without <logos-javascript /></li>

</v-clicks>

<img abs-tr m-5 v-click=1 width=500 src="../assets/dimensions.png"/>

---

## What to use when

The two main questions: **how often** does the content change, and **for whom** is it rendered?

<div class="text-center text-sm opacity-60 mt-4">uniform <small>(same for everyone)</small> ↑</div>

<div class="flex items-center gap-3 my-1">
  <div class="w-20 text-right text-sm opacity-60">← static</div>
  <div class="grid grid-cols-2 gap-3 flex-1 text-sm">
    <div v-click class="rounded-lg border-2 border-green-400 bg-green-50 p-3">
      <div class="font-bold text-base">SSG</div>
      <div>Blog, docs, marketing pages, this slide deck</div>
      <div class="opacity-60">build once, serve from a CDN</div>
    </div>
    <div v-click class="rounded-lg border-2 border-amber-400 bg-amber-50 p-3">
      <div class="font-bold text-base">SSR + caching / ISR*</div>
      <div>News front page, sports results, product prices</div>
      <div class="opacity-60">render on the server, cache for a short time</div>
    </div>
    <div v-click class="rounded-lg border-2 border-sky-400 bg-sky-50 p-3">
      <div class="font-bold text-base">SSR <span class="font-normal">(or CSR behind a login)</span></div>
      <div>Account settings, order history, invoices</div>
      <div class="opacity-60">render per request for the logged-in user</div>
    </div>
    <div v-click class="rounded-lg border-2 border-violet-400 bg-violet-50 p-3">
      <div class="font-bold text-base">CSR</div>
      <div>Chat, dashboards, social feed, online editors</div>
      <div class="opacity-60">load the app once, update in the browser</div>
    </div>
  </div>
  <div class="w-20 text-sm opacity-60">real-time →</div>
</div>

<div class="text-center text-sm opacity-60">personalized <small>(different per user)</small> ↓</div>

<div v-click class="mt-4 text-sm">

💡 The other questions shift the choice: **no JavaScript** or **slow devices** → more SSR / SSG · **little server compute** → more SSG / CSR · real apps mix all four, per page

</div>

<small abs-br m-5 opacity-60>*ISR = Incremental Static Regeneration: static pages rebuilt in the background every few seconds/minutes</small>

---
layout: full
---

<script setup>
// BASE_URL keeps the link working in presenter mode and on GitHub Pages (/react-intro/)
const flowsUrl = import.meta.env.BASE_URL + "rendering-flows.html";
</script>

<iframe :src="flowsUrl" class="absolute inset-0 w-full h-full border-0" title="SSG vs SSR vs CSR: interactive flows" />

<a :href="flowsUrl" target="_blank" class="absolute bottom-1 right-3 text-[10px] opacity-40 hover:opacity-100">open in new tab ↗</a>
