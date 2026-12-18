---
permalink: /
title: "About me"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---
<img src="/images/IMG_2979.png" alt="Shuwei Li" class="about-photo">

<div class="about-intro" markdown="1">

My name is Shuwei Li (李书伟). I will soon be joining Prof. [Chen Change Loy](https://www.mmlab-ntu.com/person/ccloy/)'s [MMLab@NTU](https://www.mmlab-ntu.com/) at [Nanyang Technological University](https://www.ntu.edu.sg/) as a research fellow, working on parametric memory. I received my Ph.D. from the [National University of Singapore](https://www.nus.edu.sg/), where I was fortunate to be advised by Prof. [Robby T. Tan](https://tanrobby.github.io/). Prior to that, I received my bachelor’s degree from [Southeast University](https://www.seu.edu.cn/english/) and my master’s degree from [Boston University](https://www.bu.edu/).

My doctoral research focused on [color constancy](https://en.wikipedia.org/wiki/Color_constancy) via deep learning. I find color fascinating because it lies at the boundary between the world as it is and the world as we perceive it.

Outside of research, I find my peace and freedom in driving alone at nightfall.

</div>

<p class="about-links">
  <a href="mailto:shuwei@u.nus.edu"><i class="fas fa-envelope" aria-hidden="true"></i> Email</a>
  <a href="https://scholar.google.com/citations?user=qOiTDoIAAAAJ&hl=en"><i class="ai ai-google-scholar" aria-hidden="true"></i> Google Scholar</a>
  <a href="https://github.com/NothingIknow"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
</p>

## News

<div class="about-news" markdown="1">
- **[Dec 2026]** Juventus thrashed Udinese 4–0. Forza Juve!
- **[Nov 2026]** I can do 10 pull-ups in a row now. New personal SOTA!
- **[Oct 2026]** Finished reading *The Birth of Classical Europe: From Troy to Augustine*.
- **[Sep 2026]** Enjoyed a road trip in Sweden and went hiking on a small island.
- **[Aug 2026]** Back to Immortal 1 in Valorant before my new job starts.
</div>

## Publications

<p class="pub-legend">* equal contribution, <i class="fas fa-envelope corr-icon" aria-hidden="true"></i> corresponding author</p>

{% include base_path %}

{% for post in site.publications reversed %}
  {% unless post.hidden %}
    {% include archive-single.html %}
  {% endunless %}
{% endfor %}

## Photography

When I'm not working, I shoot [photos]({{ base_path }}/photography/) sometimes.