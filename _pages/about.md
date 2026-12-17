---
layout: default
permalink: /
title: "Research in Statistics and Data Science"
excerpt: "Bin Liu studies change-point detection, statistical inference for AI decisions, and online monitoring with auxiliary predictions."
redirect_from:
  - /about/
  - /about.html
---

<main id="main-content" class="research-home">
  <header class="research-home__intro">
    <div class="research-home__intro-text">
      <h1>Bin Liu <span lang="zh-Hans">刘彬</span></h1>
      <p class="research-home__affiliation">Associate Professor of Statistics and Data Science<br>
        <a href="https://www.fdsm.fudan.edu.cn/">School of Management, Fudan University</a>
      </p>
      <p class="research-home__lead">When has a complex system changed, and how should we respond?</p>
      <p>I develop statistical methods to detect and locate changes in high-dimensional data, and to quantify uncertainty about when they occurred.</p>
      <p lang="zh-Hans">我研究如何从复杂数据中发现结构变化，并判断这些变化有多可靠。近期，我尤其关注如何用变点分析辅助 AI 决策，也在探索如何借鉴预测驱动推断（PPI），利用预测等辅助信息，在控制误报的同时更快发现在线数据流中的变化。</p>
      <div class="research-home__actions">
        <a class="research-home__button" href="#current-research">Explore my research</a>
        <a class="research-home__button research-home__button--outline" href="#for-students">For Students <span lang="zh-Hans">学生入口</span></a>
      </div>
    </div>
    <img class="research-home__portrait" src="{{ '/images/research/bin-liu.jpg' | relative_url }}" width="426" height="640" alt="Bin Liu">
  </header>

  <section class="research-home__section" id="current-research" aria-labelledby="current-research-title">
    <h2 id="current-research-title">Current Research <span lang="zh-Hans">近期关注</span></h2>
    <div class="research-home__directions">
      <article class="research-home__direction">
        <h3>Change-point detection for AI decisions</h3>
        <p>Can changes in an AI system's data or evaluation results tell us when to act? In self-evolving language-model systems, I study how evidence that performance gains are levelling off can guide when to stop updating and which earlier version to return.</p>
        <a href="https://arxiv.org/abs/2610.04756">Paper · When Is Enough Enough in Self-Evolving LLM Systems?</a>
      </article>
      <article class="research-home__direction">
        <h3>Online change-point detection with auxiliary information</h3>
        <p>Can we detect a change sooner when reliable labels are scarce? Inspired by prediction-powered inference (PPI), I am exploring how to use model predictions and proxy signals as early evidence, and calibrate that evidence with a smaller stream of trusted observations, to shorten detection delays while controlling false alarms.</p>
        <a href="https://arxiv.org/abs/2301.09633">Background · Prediction-Powered Inference</a>
      </article>
    </div>
  </section>

  <section class="research-home__section" id="case-studies" aria-labelledby="case-studies-title">
    <h2 id="case-studies-title">Research in Real Data <span lang="zh-Hans">真实数据案例</span></h2>

    <article class="research-home__case">
      <div class="research-home__case-text">
        <h3>When does the brain move between sleep stages?</h3>
        <p>In an overnight EEG recording from ANPHY-Sleep, we compared changes detected across 83 electrodes and five frequency bands with expert-labelled sleep stages. The comparison shows which transitions different frequency bands pick up.</p>
        <p class="research-home__links">
          <a href="{{ '/files/decouple.pdf' | relative_url }}#page=29">Paper and figure</a>
          <a href="https://osf.io/r26fh/">ANPHY-Sleep data</a>
        </p>
      </div>
      <figure>
        <a href="{{ '/files/decouple.pdf' | relative_url }}#page=29" aria-label="Open the full sleep EEG figure from the paper">
          <img src="{{ '/images/research/sleep-eeg.png' | relative_url }}" width="1017" height="620" loading="lazy"
            alt="Overnight EEG band power and detected changes, with expert-labelled sleep stages shown as coloured backgrounds">
        </a>
        <figcaption>Expert-labelled sleep stages and estimated changes, from Figure 3.</figcaption>
      </figure>
    </article>

    <article class="research-home__case">
      <div class="research-home__case-text">
        <h3>Do countries and products change together in China’s import network?</h3>
        <p>Using annual import data from 1995 to 2024, we found a shared change at the end of 2010. The next change was estimated in 2016 for the source-country network and in 2017 for the product network.</p>
        <p class="research-home__links">
          <a href="https://arxiv.org/html/2612.21680v1#S7">Paper and data analysis</a>
        </p>
      </div>
      <figure>
        <img src="{{ '/images/research/china-import-regimes.png' | relative_url }}" width="1080" height="618" loading="lazy"
          alt="Country network change points in 2010 and 2016, and product network change points in 2007, 2010, and 2017">
        <figcaption>Estimated change points in the two networks, from Table 4.</figcaption>
      </figure>
    </article>

    <article class="research-home__case">
      <div class="research-home__case-text">
        <h3>Where does DNA copy number change along the genome?</h3>
        <p>In public bladder tumour data, two statistical contrasts jointly supported 19 change points. We used confidence intervals to show how precisely the changes could be located.</p>
        <p class="research-home__links">
          <a href="https://arxiv.org/html/2607.11256v1#S5">Paper and data analysis</a>
          <a href="https://github.com/liubin0145/R-codes-UPRA">U-PRA R code</a>
        </p>
      </div>
      <figure>
        <img src="{{ '/images/research/genome-copy-number.png' | relative_url }}" width="1080" height="618" loading="lazy"
          alt="A bladder tumour copy-number profile across ordered genomic loci with dashed lines at the 19 change points supported by both contrasts">
        <figcaption>One observed profile, with change points estimated from all 43 profiles.</figcaption>
      </figure>
    </article>
  </section>

  <section class="research-home__section research-home__students" id="for-students" aria-labelledby="for-students-title">
    <h2 id="for-students-title">For Students <span lang="zh-Hans">给感兴趣的同学</span></h2>
    <p lang="zh-Hans">如果你想了解变点分析，可以先跑一遍 U-PRA 的 R 示例，试着调大噪声，观察变点位置估计和置信区间怎么变。也欢迎邮件告诉我你对哪个数据问题感兴趣、已经尝试了什么，以及想继续探索什么。</p>
    <div class="research-home__links">
      <a href="https://github.com/liubin0145/R-codes-UPRA">Try the U-PRA R example</a>
      <a href="mailto:bin_liu@fudan.edu.cn">bin_liu@fudan.edu.cn</a>
    </div>
  </section>

  <section class="research-home__about" aria-labelledby="background-title">
    <h2 id="background-title">Academic Background</h2>
    <p>I received my PhD in Mathematical Statistics from Fudan University, advised by Xinsheng Zhang, and was a postdoctoral fellow at the Chinese University of Hong Kong with Qiman Shao.</p>
    <div class="research-home__links">
      <a href="{{ '/publications/' | relative_url }}">Full publication list</a>
      <a href="{{ '/teaching/' | relative_url }}">Teaching</a>
      <a href="{{ '/cv/' | relative_url }}">CV and research projects</a>
    </div>
  </section>
</main>
