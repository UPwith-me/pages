---
permalink: /
layout: academic
redirect_from:
  - /about/
  - /about.html
---

<section class="profile" id="about" aria-labelledby="profile-name">
  <div class="profile-identity">
    <h1 id="profile-name">{{ site.author.name }}</h1>
    <p class="affiliation">Undergraduate at <a href="https://www.ruc.edu.cn/">Renmin University of China</a></p>
  </div>
  <img class="profile-photo" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}"
       alt="Portrait of {{ site.author.name }}" width="576" height="768" fetchpriority="high">
  <div class="profile-intro">
    <p class="research-summary">I study how foundation models learn to use computation and memory for reasoning.</p>
    <p>I work with <a href="https://ai.ruc.edu.cn/GSAI_HOME/FACULTYn/RuihuaSong/698c41551ecb4629a3df64b648881b8d.htm">Prof. Ruihua Song</a> at <a href="https://ruc-aimind.github.io/">AIMIND Lab</a> and collaborate with <a href="https://unimore.unifind.cineca.it/resource/person/245898?language=en_US">Prof. Enver Sangineto</a> at the University of Modena and Reggio Emilia.</p>
    <ul class="link-row profile-links" aria-label="Contact and profiles">
      <li><a href="mailto:{{ site.author.email }}">Email</a></li>
      <li><a href="{{ site.author.googlescholar | escape }}">Google Scholar</a></li>
      <li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>
    </ul>
  </div>
</section>

<section class="home-section" id="research" aria-labelledby="research-heading">
  <h2 id="research-heading">Research Interests</h2>
  <div class="research-description">
    <p>Solving a problem produces intermediate states that may remain useful after the answer is complete. My work asks how models can retain and reuse this information, and how training can help them learn when further computation is worth the cost.</p>
    <p>I am also interested in how models assess their progress during generation and use that feedback to guide subsequent decisions. I study these questions through model design and controlled experiments, with attention to both reasoning quality and computational efficiency.</p>
  </div>
</section>

<section class="home-section" id="publications" aria-labelledby="publications-heading">
  <h2 id="publications-heading">Selected Papers</h2>
  <article class="publication">
    <div class="publication-text">
      <p class="paper-meta">STAIR <span aria-hidden="true">&middot;</span> First author <span aria-hidden="true">&middot;</span> arXiv preprint, 2026</p>
      <h3><a href="https://arxiv.org/abs/2609.39394">Can Computation from Earlier Problems Help LLMs Solve New Ones?</a></h3>
      <p class="paper-authors"><strong>Jipei He</strong>, Wenhui Tan, Xiaoyi Yu, Enver Sangineto, Fiorenzo Parascandolo, Rita Cucchiara, Ruihua Song</p>
      <p>STAIR learns to read attention states retained from earlier problems. The backbone and stored states remain frozen, with <strong>12,288 trainable parameters</strong> used to redirect attention to relevant history.</p>
      <p>On AIME 2025 with Qwen3.5-4B, it improves mean later-turn accuracy (Avg@4) by <strong>11.67 percentage points</strong> over the unmodified model with conversation history.</p>
      <ul class="link-row paper-links" aria-label="STAIR paper links">
        <li><a href="https://arxiv.org/abs/2609.39394">arXiv</a></li>
        <li><a href="https://arxiv.org/pdf/2609.39394">PDF</a></li>
        <li><a href="https://arxiv.org/html/2609.39394">HTML</a></li>
      </ul>
    </div>
    <figure class="paper-figure">
      <a href="https://arxiv.org/html/2609.39394v2#S1.F1" aria-label="View the STAIR figure in the paper">
        <img src="{{ '/images/publications/stair-v2-figure1.svg' | relative_url }}"
             alt="STAIR task switching, historical attention readout, and accuracy comparisons"
             width="548" height="378" loading="lazy">
      </a>
      <figcaption>STAIR method and results &middot; <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
    </figure>
  </article>
  <article class="publication">
    <div class="publication-text">
      <p class="paper-meta">JudiAct <span aria-hidden="true">&middot;</span> First author <span aria-hidden="true">&middot;</span> arXiv preprint, 2026</p>
      <h3><a href="https://arxiv.org/abs/2611.28849">Guarding with Judgment: Learning to Intervene for Multimodal Safety</a></h3>
      <p class="paper-authors"><strong>Jipei He</strong>, Cheng Cheng, Liuguo Wang, Zihan Wen, Changlin Yu, Wentao Song, Suyun Zhao</p>
      <p>JudiAct uses source evidence and policy conditions to decide whether to allow, warn, review, or refuse a multimodal request. The work introduces the JudiBench benchmark and a corpus of 20,126 training audits.</p>
      <ul class="link-row paper-links" aria-label="JudiAct paper links">
        <li><a href="https://arxiv.org/abs/2611.28849">arXiv</a></li>
        <li><a href="https://arxiv.org/pdf/2611.28849">PDF</a></li>
        <li><a href="https://arxiv.org/html/2611.28849">HTML</a></li>
      </ul>
    </div>
    <figure class="paper-figure">
      <a href="{{ '/images/publications/judiact-v1-method.png' | relative_url }}" aria-label="View the full-size JudiAct method figure">
        <img src="{{ '/images/publications/judiact-v1-method.png' | relative_url }}"
             alt="JudiAct review generation, shared auditing, and two-stage training"
             width="826" height="384" loading="lazy">
      </a>
      <figcaption><a href="https://arxiv.org/html/2611.28849v1#S4.F4">JudiAct method and training</a> &middot; <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
    </figure>
  </article>
</section>

<section class="home-section" id="experience" aria-labelledby="experience-heading">
  <h2 id="experience-heading">Research Experience</h2>
  <dl class="experience-list">
    <div class="experience-entry">
      <dt><time datetime="2026-05">May 2026</time></dt>
      <dd>
        <p>Started collaborating with <a href="https://unimore.unifind.cineca.it/resource/person/245898?language=en_US">Prof. Enver Sangineto</a>.</p>
        <p class="experience-affiliation">University of Modena and Reggio Emilia</p>
      </dd>
    </div>
    <div class="experience-entry">
      <dt><time datetime="2026-04">Apr 2026</time></dt>
      <dd>
        <p>Joined <a href="https://ruc-aimind.github.io/">AIMIND Lab</a> as a research assistant, working with <a href="https://ai.ruc.edu.cn/GSAI_HOME/FACULTYn/RuihuaSong/698c41551ecb4629a3df64b648881b8d.htm">Prof. Ruihua Song</a>.</p>
        <p class="experience-affiliation">Gaoling School of Artificial Intelligence, Renmin University of China</p>
      </dd>
    </div>
    <div class="experience-entry">
      <dt><time datetime="2026-04">Apr 2026</time></dt>
      <dd>
        <p>Began working with <a href="https://jarviswang94.github.io/">Prof. Wenxuan Wang</a>, who guided my first steps in research.</p>
        <p class="experience-affiliation">Department of Computer Science, Renmin University of China</p>
      </dd>
    </div>
    <div class="experience-entry">
      <dt><time datetime="2026-03">Mar 2026</time></dt>
      <dd>
        <p>Started collaborating with <a href="https://info.ruc.edu.cn/jsky/szdw/ajxjgcx/jsjkxyjsx1/js2/ee3b7633ab884b2596fc713137af091d.htm">Prof. Suyun Zhao</a>.</p>
        <p class="experience-affiliation">School of Information, Renmin University of China</p>
      </dd>
    </div>
  </dl>
</section>
