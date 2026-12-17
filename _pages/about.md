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
    <article class="research-home__featured" aria-labelledby="ai-decisions-title">
      <div>
        <h3 id="ai-decisions-title">Change-point detection for AI decisions</h3>
        <p>When should a self-evolving language model stop updating, and which version should it keep? In a SearchQA run with SkillOpt and DeepSeek V4 Flash, our method stopped at round 4 and returned the version from round 1.</p>
        <dl class="research-home__metrics">
          <div><dt>Rounds used</dt><dd>4 of 40</dd></div>
          <div><dt>Fewer tokens</dt><dd>91.6%</dd></div>
        </dl>
        <p class="research-home__result">Held-out accuracy was 82.43% with early stopping and 82.00% with the full run.</p>
        <div class="research-home__links">
          <a href="https://arxiv.org/abs/2610.04756">Read the AI stopping paper</a>
        </div>
      </div>
      <figure class="research-home__figure">
        <a href="https://arxiv.org/pdf/2610.04756v2#page=2" aria-label="Open Figure 1 in the AI stopping paper">
          <img src="{{ '/images/research/searchqa-early-stopping.png' | relative_url }}" width="1440" height="886" decoding="async"
            alt="SearchQA accuracy by update round, with the returned version at round 1, the stopping point at round 4, and the full budget at round 40">
        </a>
        <figcaption>Figure 1 shows where the method stopped and which earlier version it returned.</figcaption>
      </figure>
    </article>

    <div class="research-home__directions">
      <article class="research-home__direction">
        <h3>Online change-point detection with auxiliary information</h3>
        <p>Model predictions may arrive immediately, while human labels take days. Can those predictions flag a change sooner? Inspired by prediction-powered inference (PPI), I am exploring how to calibrate an online detector with a smaller stream of delayed, trusted labels while controlling false alarms.</p>
        <div class="research-home__links">
          <a href="https://arxiv.org/abs/2301.09633">Background on prediction-powered inference</a>
          <a href="#network-informed-detection">See the NetACD industry example</a>
        </div>
      </article>
      <article class="research-home__direction">
        <h3>Fast algorithms for large-scale change-point detection</h3>
        <p>I develop algorithms that limit expensive model fits to promising break locations. For dynamic low-rank matrices, we combine proximal updates with adaptive search. For high-dimensional networks, GRIP-Net uses provisional fits to locate candidates and then refines the break locations jointly.</p>
        <ul class="research-home__paper-links">
          <li><a href="{{ '/files/low_rank.pdf' | relative_url }}">Dynamic low-rank matrix recovery</a> <span>JASA · Under Major Revision</span></li>
          <li><a href="{{ '/files/DP_Graph_liu-0810.pdf' | relative_url }}">Structural breaks in dynamic networks</a> <span>JBES · Under First-Round Review</span></li>
        </ul>
        <p class="research-home__links"><a href="#algorithm-scalability">See how runtime scales</a></p>
      </article>
    </div>

    <article class="research-home__featured" id="network-informed-detection" aria-labelledby="netacd-title">
      <div>
        <h3 id="netacd-title">Can a network help detect changes in related time series?</h3>
        <p><strong>NetACD</strong> uses a supplied network as auxiliary information to estimate which series take part in a shared event. The Bayesian model allows related series to change at different times and learns how much to rely on the network for each event.</p>
        <p>In the Fama–French 49 Industry Portfolios, NetACD identified changes in five connected industries, including hardware and software, in June and July 1995 around the Windows 95 product cycle.</p>
        <div class="research-home__links">
          <a href="https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/det_49_ind_port.html">About the 49 Industry Portfolios</a>
        </div>
      </div>
      <figure class="research-home__figure">
        <a href="{{ '/images/research/netacd-industry-portfolios.png' | relative_url }}" aria-label="Open the full-size NetACD industry portfolios figure">
          <img src="{{ '/images/research/netacd-industry-portfolios.png' | relative_url }}" width="1437" height="630" loading="lazy"
            alt="Industry return series with estimated change points in June and July 1995, alongside the network linking participating industries">
        </a>
        <figcaption>Figure 1 from the working paper <em>NetACD: Network-informed Adaptive Change-Point Detection</em>.</figcaption>
      </figure>
    </article>

    <section class="research-home__scaling" id="algorithm-scalability" aria-labelledby="scalability-title">
      <h3 id="scalability-title">How does runtime scale? <span lang="zh-Hans">计算可扩展性</span></h3>

      <article class="research-home__scaling-study">
        <h4>LR-PGA · Dynamic low-rank matrix recovery</h4>
        <p>As sample size grows, the gap in mean runtime widens in both simulation settings. With 3,000 observations in compressed sensing, LR-PGA took <strong>17.5 seconds</strong> and the exhaustive two-step baseline running on 64 workers took <strong>480.9 seconds</strong>.</p>
        <figure class="research-home__figure">
          <a href="{{ '/files/low_rank.pdf' | relative_url }}#page=29" aria-label="Read the original LR-PGA runtime tables in the JASA manuscript">
            <img src="{{ '/images/research/lr-pga-runtime.png' | relative_url }}" width="1500" height="704" loading="lazy"
              alt="LR-PGA and exhaustive two-step runtime at increasing sample sizes. LR-PGA stays below the baseline in both compressed sensing and multiresponse regression.">
          </a>
          <figcaption>JASA manuscript, Tables 3 and 4. Matrix dimensions are fixed within each panel. The vertical axes are logarithmic.</figcaption>
        </figure>
      </article>

      <article class="research-home__scaling-study">
        <h4>GRIP-Net · High-dimensional network change points</h4>
        <p>GRIP-Net had the lowest mean runtime across the tested grids. Its runtime changed modestly as the sample size rose from <strong>400 to 1,200</strong> or the change-point count rose from <strong>2 to 10</strong>. The advantage persisted as network dimension increased from <strong>50 to 400</strong>.</p>
        <figure class="research-home__figure">
          <a href="{{ '/files/DP_Graph_liu-0810.pdf' | relative_url }}#page=31" aria-label="Read Figure 3 and the simulation settings in the JBES manuscript">
            <img src="{{ '/images/research/grip-net-runtime.png' | relative_url }}" width="1120" height="417" loading="lazy"
              alt="Three log-scale runtime comparisons of GRIP-Net, changepointsHD, and OBS as sample size, network dimension, and the number of change points increase.">
          </a>
          <figcaption>JBES manuscript, Figure 3. Each panel varies one factor. Points and error bars show means and standard deviations from 10 replications with fixed tuning parameters.</figcaption>
        </figure>
      </article>
    </section>
  </section>

  <section class="research-home__section" id="case-studies" aria-labelledby="case-studies-title">
    <h2 id="case-studies-title">Research in Real Data <span lang="zh-Hans">真实数据案例</span></h2>

    <article class="research-home__case">
      <div class="research-home__case-text">
        <h3>When does the brain move between sleep stages?</h3>
        <p>In an overnight recording from ANPHY-Sleep, we compared changes detected across 83 electrodes and five frequency bands with expert-labelled sleep stages. The illustrated delta band picks up several transitions, including between REM and non-REM sleep.</p>
        <p class="research-home__links">
          <a href="{{ '/files/decouple.pdf' | relative_url }}#page=29">Paper and figure</a>
          <a href="https://osf.io/r26fh/">ANPHY-Sleep data</a>
        </p>
      </div>
      <figure class="research-home__figure">
        <a href="{{ '/files/decouple.pdf' | relative_url }}#page=29" aria-label="Open the full sleep EEG figure from the paper">
          <img src="{{ '/images/research/sleep-eeg.png' | relative_url }}" width="1005" height="175" loading="lazy"
            alt="Delta-band power over one night, with expert-labelled sleep stages and markers for detected changes">
        </a>
        <figcaption>Delta-band detail from Figure 3. Background colours show expert-labelled sleep stages.</figcaption>
      </figure>
    </article>

    <article class="research-home__case" id="tensor-networks">
      <div class="research-home__case-text research-home__case-wide">
        <h3>When do networks change across the modes of a tensor?</h3>
        <p>Our dynamic tensor graphical model tracks a separate dependence network for each dimension of the data, whether each observation is a two-way matrix or a higher-order tensor. Change points can be shared across modes or occur at different times.</p>
        <p class="research-home__links">
          <a href="https://arxiv.org/abs/2612.21680">Tensor graphical models paper</a>
        </p>
      </div>
      <figure class="research-home__figure research-home__case-wide research-home__figure--method">
        <a href="https://arxiv.org/pdf/2612.21680v1#page=4" aria-label="Open Figure 1 in the tensor graphical models paper">
          <img src="{{ '/images/research/tensor-mode-change-points.png' | relative_url }}" width="1350" height="666" loading="lazy"
            alt="Three networks along different modes of a tensor change at separate time points, creating four joint regimes">
        </a>
        <figcaption>Figure 1 from the paper’s introduction. Each of the three tensor modes changes at a different time.</figcaption>
      </figure>
      <div class="research-home__case-text">
        <h4>China’s import networks</h4>
        <p>In the trade application, each year is a country-by-product matrix. The method tracks changes separately in the networks linking source countries and product categories.</p>
        <p class="research-home__links">
          <a href="https://arxiv.org/html/2612.21680v1#S7">Read the trade data analysis</a>
        </p>
      </div>
      <figure class="research-home__figure">
        <img src="{{ '/images/research/china-import-regimes.png' | relative_url }}" width="1080" height="618" loading="lazy"
          alt="Country network change points in 2010 and 2016, and product network change points in 2007, 2010, and 2017">
        <figcaption>Both networks changed in 2010. The next shifts were a year apart: 2016 for countries and 2017 for products.</figcaption>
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
      <figure class="research-home__figure">
        <img src="{{ '/images/research/genome-copy-number.png' | relative_url }}" width="1080" height="618" loading="lazy"
          alt="A bladder tumour copy-number profile across ordered genomic loci with dashed lines at the 19 change points supported by both contrasts">
        <figcaption>One observed profile, with change points estimated from all 43 profiles.</figcaption>
      </figure>
    </article>
  </section>

  <section class="research-home__section research-home__students" id="for-students" aria-labelledby="for-students-title">
    <h2 id="for-students-title">For Students <span lang="zh-Hans">给感兴趣的同学</span></h2>
    <p lang="zh-Hans">如果你对 AI 决策、在线监测或真实数据中的结构变化感兴趣，可以从下面两篇论文入手。欢迎邮件介绍一下你的背景，以及你想了解或研究的问题。</p>
    <div class="research-home__links">
      <a href="https://arxiv.org/abs/2610.04756">Read about AI stopping decisions</a>
      <a href="https://arxiv.org/html/2607.11256v1#S5">Read a real-data example</a>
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
