---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

## <span class="section-mark" aria-hidden="true">👋</span> About {#about}

I am a PhD candidate at the University of California, Santa Cruz, advised by <a href="https://cgraywang.github.io/">Prof. Chenguang Wang</a> and very fortunate to closely work with <a href="https://dawnsong.io/">Prof. Dawn Song</a>. I completed my Bachelor’s degree in Data Science from the Mathematics Department at Washington University in St. Louis, graduating with Highest Distinction. You can find my full CV [here]({{ '/cv/' | relative_url }}).

My research is on the security of LLM agents: formalizing what it means for an agent to be secure, and building evaluations and defenses from those definitions. I also study model internals, using interpretability to understand the mechanisms behind how models refuse and act, and to control them.

<div class="about-extras">
<p class="topic-filter">
{%- for topic in site.data.topics %}
<a class="topic topic--{{ topic.key }}" href="#publications" data-topic-filter="{{ topic.key }}">{{ topic.name }}</a>
{%- endfor %}
</p>

<div class="badges" aria-label="Industry experience">
{%- assign orgs = site.data.experience | group_by: "org" %}
{%- for org in orgs %}
<a class="badge" href="#experience" title="{{ org.name }}: {{ org.items | map: "when" | reverse | join: ', ' }}" aria-label="{{ org.name }}"><span class="badge__face"><span class="badge__mark" style="--mark: url('{{ '/images/orgs/marks/' | append: org.items.first.logo | relative_url }}')"></span></span>{% if org.size > 1 %}<span class="badge__count">×{{ org.size }}</span>{% endif %}</a>
{%- endfor %}
</div>
<button type="button" class="about-dog" aria-label="Pat my corgi"><span class="about-dog__note" aria-hidden="true">my dog!<svg viewBox="0 0 40 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M2 4 C14 2 26 6 34 18"/><path d="M27 17 L34 18 L35 11"/></svg></span><img class="about-dog__img" src="{{ '/images/dog.png' | relative_url }}" alt="My corgi"></button>
</div>

## <span class="section-mark" aria-hidden="true">📚</span> Publications {#publications}

{% include publication-list.html %}

## <span class="section-mark" aria-hidden="true">💼</span> Experience {#experience}

<ul class="entry-list">
{%- for job in site.data.experience %}
<li class="entry">
<div class="entry__label">{{ job.when }}</div>
<div class="entry__body">
<div class="job__logo-row"><span class="affiliation__logo job__logo"><img src="{{ '/images/orgs/' | append: job.logo | relative_url }}" alt="{{ job.org }}"></span></div>
<div class="entry__title">{{ job.role }}</div>
{%- if job.area %}
<div class="entry__meta">{{ job.area }}</div>
{%- endif %}
{%- if job.note %}
<div class="entry__note">{{ job.note }}</div>
{%- endif %}
{%- if job.work %}
<div class="entry__links">
{%- for w in job.work %}<a href="{{ w.url }}">{{ w.title }}</a>{% endfor %}
</div>
{%- endif %}
</div>
</li>
{%- endfor %}
</ul>

## <span class="section-mark" aria-hidden="true">📰</span> Media Coverage {#media}

<div class="tile-grid">
{%- for item in site.data.media %}
<a class="tile" href="{{ item.url }}">
<span class="tile__logo" role="img" aria-label="{{ item.outlet }}" style="--logo: url('{{ '/images/media/' | append: item.logo | relative_url }}')"></span>
<span class="tile__title">{{ item.title }}</span>
<span class="tile__meta">{{ item.date }}</span>
</a>
{%- endfor %}
</div>

## <span class="section-mark" aria-hidden="true">🤝</span> Service {#service}

<h3 class="entry-group">Agents in the Wild: Safety, Security, and Beyond <span class="entry-group__note">workshop series</span></h3>
<div class="tile-grid">
<a class="tile" href="https://agentwild-workshop.github.io/neurips2026/">
<img class="tile__flag" src="{{ '/images/flags/au.svg' | relative_url }}" alt="Flag of Australia">
<span class="tile__kicker venue"><span class="venue__icon"><img src="{{ '/images/venues/neurips.png' | relative_url }}" alt=""></span>NeurIPS 2026</span>
<span class="tile__title">Core Organizer</span>
<span class="tile__meta">Sydney, Australia</span>
</a>
<a class="tile" href="https://agentwild-workshop.github.io/icml2026/">
<img class="tile__flag" src="{{ '/images/flags/kr.svg' | relative_url }}" alt="Flag of South Korea">
<span class="tile__kicker venue"><span class="venue__icon"><img src="{{ '/images/venues/icml.png' | relative_url }}" alt=""></span>ICML 2026</span>
<span class="tile__title">Workshop Staff</span>
<span class="tile__meta">Seoul, South Korea</span>
</a>
<a class="tile" href="https://agentwild-workshop.github.io/">
<img class="tile__flag" src="{{ '/images/flags/br.svg' | relative_url }}" alt="Flag of Brazil">
<span class="tile__kicker venue"><span class="venue__icon"><img src="{{ '/images/venues/iclr.png' | relative_url }}" alt=""></span>ICLR 2026</span>
<span class="tile__title">Co-Organizer</span>
<span class="tile__meta">Rio de Janeiro, Brazil</span>
</a>
</div>
<p class="entry-note">Sponsored by Scale AI, Skywork, Lambda, AG2, Snorkel AI, Donut Labs, and Aveo Research Labs.</p>

<h3 class="entry-group">Open Source</h3>
<div class="tile-grid">
<a class="tile" href="https://github.com/Leezekun/MassGen">
<span class="tile__kicker"><i class="fa-brands fa-github" aria-hidden="true"></i> Contributor</span>
<span class="tile__title">MassGen</span>
<span class="tile__meta"><i class="fa-solid fa-star" aria-hidden="true"></i> 1k+ GitHub stars</span>
</a>
</div>

<script>
/* Highlights the masthead tab for the section currently in view. */
(function () {
  var links = [].slice.call(document.querySelectorAll('#site-nav a[href*="#"]'));
  var sections = links.map(function (a) { return document.getElementById(a.hash.slice(1)); });
  function update() {
    var current = -1;
    sections.forEach(function (s, i) {
      if (s && s.getBoundingClientRect().top < 140) { current = i; }
    });
    links.forEach(function (a, i) { a.classList.toggle('is-current', i === current); });
  }
  window.addEventListener('scroll', update, { passive: true });
  update();
})();

/* Topic chips filter the publication list; clicking the active chip shows All.
   The list opens on "Selected", the only view that shows each paper's tldr. */
(function () {
  var chips = [].slice.call(document.querySelectorAll('[data-topic-filter]'));
  var papers = [].slice.call(document.querySelectorAll('[data-topics]'));
  var list = document.querySelector('.entry-list--pubs');
  var active = '';
  function apply(topic) {
    active = topic;
    if (list) { list.classList.toggle('is-selected-view', active === 'selected'); }
    chips.forEach(function (chip) {
      var on = chip.getAttribute('data-topic-filter') === active;
      chip.classList.toggle('is-active', on);
      if (chip.hasAttribute('aria-pressed')) { chip.setAttribute('aria-pressed', on); }
    });
    papers.forEach(function (paper) {
      paper.hidden = active !== '' && paper.getAttribute('data-topics').split(' ').indexOf(active) === -1;
    });
  }
  chips.forEach(function (chip) {
    chip.addEventListener('click', function () {
      var topic = chip.getAttribute('data-topic-filter');
      apply(chip.tagName === 'BUTTON' && topic === active ? '' : topic);
    });
  });
  apply('selected');
})();


/* Clicking the dog pats her: a hand drops in, she squishes, and "PAT" bursts apart.
   Each click spawns its own hand and letters (removed when done), so pats stack. */
(function () {
  var dog = document.querySelector('.about-dog');
  if (!dog) { return; }
  var img = dog.querySelector('.about-dog__img');
  var still = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  function spawn(el, ms) {
    dog.appendChild(el);
    setTimeout(function () { el.remove(); }, ms);
  }
  function jitter(range) { return (Math.random() - 0.5) * range; }
  dog.addEventListener('click', function () {
    var hand = document.createElement('span');
    hand.className = 'about-dog__hand';
    hand.setAttribute('aria-hidden', 'true');
    hand.textContent = '🫳';
    hand.style.marginLeft = jitter(0.3) + 'em';
    spawn(hand, 1000);

    var pat = document.createElement('span');
    pat.className = 'about-dog__pat';
    pat.setAttribute('aria-hidden', 'true');
    pat.style.marginTop = jitter(1.2) + 'em';
    pat.style.marginRight = jitter(1) + 'em';
    'PAT'.split('').forEach(function (letter, i) {
      var span = document.createElement('span');
      var spread = i - 1;  /* -1, 0, 1: left, middle, right */
      span.textContent = letter;
      span.style.setProperty('--dx', (spread * 1.4 + jitter(0.8)) + 'em');
      span.style.setProperty('--dy', -(1.1 + Math.random() * 0.9) + 'em');
      span.style.setProperty('--rot', (spread * 28 + jitter(24)) + 'deg');
      pat.appendChild(span);
    });
    spawn(pat, 1500);

    /* squish when this pat's hand lands, starting from her current shape so
       rapid pats chain into each other instead of resetting */
    if (!still) {
      setTimeout(function () {
        var from = getComputedStyle(img).transform;
        img.getAnimations().forEach(function (a) { a.cancel(); });
        img.animate([
          { transform: from === 'none' ? 'none' : from },
          { transform: 'scale(1.12, 0.6)', offset: 0.14 },
          { transform: 'scale(0.95, 1.07)', offset: 0.36 },
          { transform: 'scale(1.03, 0.97)', offset: 0.55 },
          { transform: 'none', offset: 0.72 },
          { transform: 'none' }
        ], { duration: 720, easing: 'ease-out' });
      }, 230);
    }
  });
})();
</script>
