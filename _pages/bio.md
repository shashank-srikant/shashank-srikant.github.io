---
layout: default
title: bio
permalink: /bio
nav: false
---

<div style="display: flex; gap: 2rem; align-items: flex-start; flex-wrap: wrap; margin-top: 1rem;">
  <img src="/assets/img/prof_pic_headshot.png" alt="Shashank Srikant" style="width: 180px; border-radius: 6px; flex-shrink: 0;">
  <div class="bio-text">

<p>Shashank runs Manana Labs, a boutique AI consulting group for teams that build. He helps CxOs plan their AI strategy and takes product teams' prototypes to production: agents, chatbots, data pipelines, on-prem inference, reinforcement learning, forecasting and formal methods. With over a decade of experience leading both engineering and business teams, he specializes in translating ambiguous problem spaces into clear product and technical strategies. He has worked with Global 500 organizations including Amazon, Microsoft, JD.com, and Tencent to embed AI-driven products and workflows at scale.</p>

<p>Shashank has a Ph.D. in computer science from the department of electrical engineering and computer science at MIT. His PhD focused on topics at the intersection of machine learning, program analysis, and cognitive neuroscience. Prior to graduate school, he led a research group at a startup developing AI-driven tools for assessing a wide range of human skills.</p> 

<p>He is also interested in governance. To understand the nuances of how state governments deliver benefits to people, he worked for a year in rural Bihar in India with Seva Setu, an organization which helped people avail government welfare services. He is also interested in, and actively contributes to, local civic administration.</p>

<p>You can find more information about his work on his webpage: <a href="https://shashank-srikant.github.io/">https://shashank-srikant.github.io/</a></p>
  </div>
</div>

<button id="copy-bio-btn" onclick="copyBio()" style="margin-top: 1.25rem; padding: 0.4rem 1rem; font-size: 0.85rem; cursor: pointer; border: 1px solid #bbb; border-radius: 5px; background: #f5f5f5;">Copy bio</button>

<script>
function copyBio() {
  var text = document.querySelector('.bio-text').innerText;
  navigator.clipboard.writeText(text).then(function() {
    var btn = document.getElementById('copy-bio-btn');
    btn.textContent = 'Copied!';
    setTimeout(function() { btn.textContent = 'Copy bio'; }, 2000);
  });
}
</script>
