---
class: text-center
---

# React <logos-react animate-spin animate-duration-5000/>

<div class="abs-bl m-6 text-2xl">
  <a href="slidev-exported.pdf" target="_blank" title="Download PDF" class="slidev-icon-btn border-none!">
    <carbon:document-pdf />
  </a>
</div>

<div class="abs-br m-6 text-2xl">
  <button @click="$slidev.nav.next" title="Next slide" class="slidev-icon-btn">
    <carbon:arrow-right />
  </button>
</div>

<div class="absolute bottom-6 left-0 right-0 text-sm opacity-70 text-center">
  Press <kbd>Right Arrow</kbd>, <kbd>Space</kbd>, or swipe to continue
</div>

---
layout: two-cols
layoutClass: gap-12
---

## <code>> whoami</code>

<div class="mt-10">

### Michael Neuhold

<div class="opacity-70">Michael Neuhold, MSc</div>

<div class="mt-8 flex flex-col gap-3">
  <div><carbon:code class="mr-2" /> Sr. Software Engineer · Vienna</div>
  <div><carbon:enterprise class="mr-2" /> Self-employed · building digital solutions</div>
  <div><carbon:education class="mr-2" /> Part-time lecturer @ FH OÖ</div>
  <div><carbon:link class="mr-2" /> <a href="https://michael-neuhold.com" target="_blank">michael-neuhold.com</a></div>
</div>

</div>

::right::

<QRCode mt-20 m-auto value="https://michael-neuhold.github.io/react-intro/" :size="300" :render-as="svg" :margin="1"/>

<p text-center>👆 Link to this slide deck</p>
