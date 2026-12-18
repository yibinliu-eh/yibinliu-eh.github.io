---
permalink: /
title: "Yibin Liu 刘怡玢"
author_profile: true
header:
  overlay_image: https://images.unsplash.com/photo-1477959858617-67f85cf4f1df
  overlay_filter: 0.3
excerpt: "About me"
redirect_from:
  - /about/
  - /about.html
---

<div id="bio-en" lang="en">
  <p>Welcome to My Website!</p>
  <p>My research focused on Financial History.</p>
  <p>My PhD examines Hong Kong’s financial history between 1866 and 2010. My thesis comprehensively reconstructs the long-run financial ecosystem of Hong Kong by examining its financial institutions, investors, and connections with international capital markets. It shows that Hong Kong’s colonial financial system was shaped not only by international banks and colonial institutions, but also by local financial networks, alongside the flows of capital and information that connected the colony to overseas markets.</p>
  <p>My PhD is funded by <a href="https://ceph.ie/">Centre for Economics, Policy and History (CEPH)</a>, an economic history lab collaboration between Queen's University Belfast and Trinity College Dublin. My supervisors are <a href="https://pure.qub.ac.uk/en/persons/john-turner/">Prof. John Turner</a> and <a href="https://pure.qub.ac.uk/en/persons/chris-colvin/">Dr. Chris Colvin</a>.</p>
  <p>Before I came to Belfast, I completed BSc in Economics at University College London and MSc Economic History (Research) at London School of Economics.</p>
  <p>You can reach me at <a href="mailto:yibinliu27@hotmail.com">yibinliu27@hotmail.com</a>.</p>
</div>

<div id="bio-zh" lang="zh-Hans" hidden="hidden">
  <p>你好！我是刘怡玢！</p>
  <p>我的研究领域是金融史。我的博士论文研究1866年至2010年间的香港金融史。通过分析金融机构、投资者及其与国际资本市场的联系，论文重构了香港的十九至二十世纪的金融生态。</p>
  <p>我的博士研究由经济、政策与历史研究中心（Centre for Economics, Policy and History, CEPH）资助。该中心是贝尔法斯特女王大学与都柏林圣三一学院合作建立的经济史研究机构。我的导师是 John Turner 教授和 Chris Colvin 博士。</p>
  <p>在来到贝尔法斯特求学之前，我在伦敦大学学院（UCL）获得经济学理学学士学位，在伦敦政治经济学院（LSE）获得经济史（研究型）理学硕士学位。</p>
  <p>联系邮箱：yibinliu27@hotmail.com</p>
</div>

<style>
.sidebar.sticky { position: relative; top: 0; }
.author__avatar { margin-top: -60px; }
#bio-en[hidden], #bio-zh[hidden] { display: none; }
#site-nav #bio-language { cursor: pointer; text-align: center; min-width: 3.4em; }
#bio-language:focus-visible { outline: 2px solid currentColor; }
@media (max-width: 30em) {
  #site-nav #bio-language { margin-inline: .35em; font-size: .9em; }
}
</style>

<script>
(function () {
  const en = document.getElementById('bio-en');
  const zh = document.getElementById('bio-zh');
  const theme = document.getElementById('theme-toggle');
  const item = document.createElement('li');
  item.className = 'masthead__menu-item persist';
  const toggle = document.createElement('a');
  toggle.id = 'bio-language';
  toggle.setAttribute('role', 'button');
  toggle.setAttribute('aria-controls', 'bio-en bio-zh');
  toggle.tabIndex = 0;
  function showChinese(active) {
    en.hidden = active;
    zh.hidden = !active;
    toggle.lang = active ? 'en' : 'zh-Hans';
    toggle.textContent = active ? 'English' : '中文';
  }
  showChinese(false);
  toggle.addEventListener('click', () => showChinese(zh.hidden));
  toggle.addEventListener('keydown', event => {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      toggle.click();
    }
  });
  if (theme) {
    item.appendChild(toggle);
    theme.after(item);
  } else {
    en.before(toggle);
  }
})();
</script>


<script>
(function () {
  const heading = document.querySelector('#main .author__name');
  if (!heading || heading.children.length) return;
  const label = heading.textContent.trim();
  const start = label.indexOf('/');
  if (start < 1) return;
  const ipa = document.createElement('span');
  ipa.textContent = label.slice(start);
  ipa.style.cssText = 'display:block;white-space:nowrap;font-size:85%;margin-top:.2em';
  heading.replaceChildren(label.slice(0, start).trim(), ipa);
})();
</script>
