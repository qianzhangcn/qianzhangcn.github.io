---
layout: page
title: "Research Group"
permalink: /research-group/
description:
nav: true
nav_order: 3
---

<style>

/* =========================================================
   页面基础：不影响个人主页、出版物或网站导航栏
   ========================================================= */

.ics-page {
  --ics-accent: var(--global-theme-color, #b509ac);
  --ics-text: var(--global-text-color, #222222);
  --ics-muted: var(--global-text-color-light, #6b7280);
  --ics-border: var(--global-divider-color, #e5e7eb);
  --ics-surface: var(--global-card-bg-color, var(--global-bg-color, #ffffff));

  --ics-shadow: 0 3px 12px rgba(0, 0, 0, 0.025);

  --ics-hover-shadow:
    0 14px 32px rgba(0, 0, 0, 0.12),
    0 0 0 1px var(--ics-accent);

  width: 100%;
  max-width: 1120px;
  margin: 0 auto;
  padding-bottom: 40px;

  color: var(--ics-text);
  line-height: 1.8;
  overflow-wrap: break-word;
  isolation: isolate;
}

/* 英文使用 Times New Roman；中文使用后备中文字体 */

.ics-page,
.ics-page * {
  box-sizing: border-box;
  font-family: "Times New Roman", "Songti SC", "SimSun", serif !important;
}

.ics-page .en,
.ics-page .en * {
  font-family: "Times New Roman", Times, serif !important;
}

.ics-page a {
  color: var(--ics-accent);
  text-decoration: none;
}

.ics-page a:hover {
  text-decoration: underline;
  text-underline-offset: 3px;
}

.ics-page a:focus-visible {
  outline: 2px solid var(--ics-accent);
  outline-offset: 4px;
}


/* =========================================================
   所有内容卡片共用的样式
   合作学者、学生、研究方向等均使用 ics-hover-card
   ========================================================= */

.ics-page .ics-hover-card {
  position: relative;
  z-index: 0;

  min-width: 0;

  border: 1px solid var(--ics-border);
  background: var(--ics-surface);
  box-shadow: var(--ics-shadow);

  transform: none;

  transition:
    transform 0.22s ease,
    border-color 0.22s ease,
    box-shadow 0.22s ease;
}


/* =========================================================
   首屏：左文右图
   ========================================================= */

.ics-page .ics-hero {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(220px, 300px);
  align-items: center;
  gap: 36px;

  margin: 8px 0 40px;
  padding: 32px;

  border-radius: 18px;
}

.ics-page .ics-hero-text {
  min-width: 0;
}

.ics-page .ics-hero-badge {
  display: inline-block;

  margin-bottom: 12px;
  padding: 3px 13px;

  border: 1px solid var(--ics-accent);
  border-radius: 999px;

  color: var(--ics-accent);
  font-size: 0.96rem;
  font-weight: 700;
  letter-spacing: 0.04em;
}

.ics-page .ics-hero-title {
  margin: 0 0 8px;

  font-size: clamp(1.7rem, 2.8vw, 2.15rem);
  font-weight: 700;
  line-height: 1.4;
}

.ics-page .ics-hero-subtitle {
  margin: 0 0 16px;

  color: var(--ics-muted);
  font-size: 1.02rem;
  line-height: 1.6;
}

.ics-page .ics-hero-lead {
  margin: 0 0 18px;

  font-size: 1rem;
  line-height: 1.9;
  text-align: left;
}

.ics-page .ics-hero-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.ics-page .ics-hero-tag {
  display: inline-block;

  padding: 4px 11px;

  border: 1px solid var(--ics-border);
  border-radius: 7px;

  font-size: 0.88rem;
  line-height: 1.6;
}

.ics-page .ics-hero-logo-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
  justify-self: end;

  width: 100%;
  max-width: 300px;
  padding: 10px;

  border-radius: 14px;
  background: #ffffff;
}

.ics-page .ics-logo {
  display: block;

  width: 100%;
  max-width: 280px;
  height: auto;

  margin: 0 auto;

  object-fit: contain;
}


/* =========================================================
   首屏按钮：默认不填充，只有悬停时紫底白字
   ========================================================= */

.ics-page .ics-hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;

  margin-top: 22px;
}

.ics-page .ics-hero-actions .ics-hero-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;

  min-height: 42px;
  padding: 7px 20px;

  border: 1px solid var(--ics-accent);
  border-radius: 8px;

  background: transparent;
  color: var(--ics-accent);

  font-size: 0.94rem;
  font-weight: 700;

  text-decoration: none;
  box-shadow: none;
  cursor: pointer;

  transition:
    background-color 0.2s ease,
    color 0.2s ease,
    box-shadow 0.2s ease;
}


/* =========================================================
   通用章节
   ========================================================= */

.ics-page .ics-section {
  margin: 42px 0 0;

  /* 点击页面内导航后，避免标题被顶部导航栏遮挡 */
  scroll-margin-top: 100px;
}

.ics-page .ics-section-title {
  position: relative;

  margin: 0 0 22px;
  padding: 0 0 12px 17px;

  border-bottom: 2px solid var(--ics-border);

  font-size: 1.55rem;
  font-weight: 700;
  line-height: 1.45;
}

.ics-page .ics-section-title::before {
  content: "";
  position: absolute;

  top: 0.16em;
  left: 0;

  width: 5px;
  height: 1.05em;

  border-radius: 4px;
  background: var(--ics-accent);
}

.ics-page .ics-text {
  margin: 0 0 14px;

  font-size: 1.01rem;
  line-height: 1.9;
  text-align: justify;
}

.ics-page .ics-intro-box {
  padding: 26px 30px;
  border-radius: 15px;
}

.ics-page .ics-intro-box .ics-text:last-child,
.ics-page .ics-section > .ics-text:last-child {
  margin-bottom: 0;
}


/* =========================================================
   ICS 核心价值
   ========================================================= */

.ics-page .ics-values {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;

  margin-top: 24px;
}

.ics-page .ics-value-card {
  padding: 26px 22px;

  border-radius: 15px;
  text-align: center;
}

.ics-page .ics-value-letter {
  margin-bottom: 10px;

  color: var(--ics-accent);
  font-size: 2.55rem;
  font-weight: 700;
  line-height: 1;
}

.ics-page .ics-value-title {
  margin-bottom: 5px;

  font-size: 1.25rem;
  font-weight: 700;
}

.ics-page .ics-value-cn {
  margin-bottom: 8px;

  font-size: 1.02rem;
  font-weight: 700;
}

.ics-page .ics-value-desc {
  color: var(--ics-muted);

  font-size: 0.94rem;
  line-height: 1.8;
}


/* =========================================================
   宗旨与目标
   ========================================================= */

.ics-page .ics-mission {
  margin-bottom: 22px;
  padding: 23px 27px;

  border-left: 4px solid var(--ics-accent);
  border-radius: 0 13px 13px 0;
}

.ics-page .ics-mission-main {
  margin: 0;

  font-size: 1.1rem;
  font-weight: 700;
  line-height: 1.9;
}


/* =========================================================
   研究方向
   ========================================================= */

.ics-page .ics-research-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.ics-page .ics-research-item {
  padding: 20px 22px;
  border-radius: 12px;
}

.ics-page .ics-research-cn {
  margin-bottom: 5px;

  font-size: 1.02rem;
  font-weight: 700;
}

.ics-page .ics-research-en {
  color: var(--ics-muted);

  font-size: 0.95rem;
  line-height: 1.65;
}


/* =========================================================
   合作学者：整张卡片参与悬停，不仅是姓名链接
   ========================================================= */

.ics-page .ics-visitor {
  display: grid;
  grid-template-columns: 160px minmax(0, 1fr);
  align-items: center;
  gap: 28px;

  margin-bottom: 24px;
  padding: 24px;

  border-radius: 15px;
}

.ics-page .ics-visitor:last-child {
  margin-bottom: 0;
}

.ics-page .ics-visitor-photo {
  display: block;

  width: 160px;
  max-width: 100%;
  height: 195px;

  margin: 0 auto;
  border-radius: 10px;

  object-fit: contain;
  object-position: center;
}

.ics-page .ics-visitor-name {
  margin-bottom: 5px;

  font-size: 1.22rem;
  font-weight: 700;
  line-height: 1.7;
}

.ics-page .ics-visitor-role {
  margin-bottom: 10px;

  color: var(--ics-accent);
  font-size: 0.95rem;
  font-weight: 700;
}

.ics-page .ics-visitor-desc {
  margin: 0;

  font-size: 0.97rem;
  line-height: 1.85;
  text-align: justify;
}


/* =========================================================
   学生卡片：保留留白、完整照片和统一图片区域高度
   ========================================================= */

/* =========================================================
   学生卡片：统一五列布局、照片底部对齐、卡片高度紧凑
   ========================================================= */

.ics-page .ics-members {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  align-items: stretch;
  gap: 22px;
}

/* 三个学生区域均采用相同的五列布局 */

.ics-page .ics-members-five {
  grid-template-columns: repeat(5, minmax(0, 1fr));
}

/* 卡片外框 */

.ics-page .ics-member-card {
  display: flex;
  flex-direction: column;
  min-width: 0;
  height: 100%;
  padding: 2px 12px 10px;
  overflow: hidden;
  border-radius: 15px;
  text-align: center;
}

/* 统一照片显示区域高度，并将照片底部对齐 */

.ics-page .ics-member-photo {
  display: block;
  flex: 0 0 230px;
  width: 100%;
  height: 230px;
  max-height: 230px;
  margin: 0 auto;
  padding: 0;

  /* 保持照片原始比例，完整显示，不裁剪 */
  object-fit: contain;
  object-position: center bottom;

  background: transparent;
}

/* 个人信息区域：统一照片与姓名之间的间距 */

.ics-page .ics-member-info {
  flex: 1 0 auto;
  padding: 10px 0 2px;
}

.ics-page .ics-member-name {
  margin: 0 0 5px;

  font-size: 1.18rem;
  font-weight: 700;
}

.ics-page .ics-member-role {
  display: inline-block;
  max-width: 100%;

  margin: 4px 0 9px;
  padding: 3px 12px;

  border: 1px solid var(--ics-accent);
  border-radius: 20px;

  color: var(--ics-accent);
  font-size: 0.87rem;
  font-weight: 700;
}

.ics-page .ics-member-status {
  margin: 3px 0;

  color: var(--ics-muted);
  font-size: 0.93rem;
  line-height: 1.75;
}


/* =========================================================
   页尾
   ========================================================= */

.ics-page .ics-ending {
  margin: 54px 0 0;
  padding: 28px 15px 8px;

  border-top: 1px solid var(--ics-border);
  text-align: center;
}

.ics-page .ics-ending-cn {
  font-size: 1.15rem;
  font-weight: 700;
}

.ics-page .ics-ending-en {
  margin-top: 5px;
  color: var(--ics-muted);
}


/* =========================================================
   统一悬停效果
   鼠标位于卡片内任意位置，整张卡片都会突出
   ========================================================= */

@media (any-hover: hover) {

  .ics-page .ics-hover-card:hover {
    z-index: 2;

    /* 整张卡片轻微上浮，不改变其他卡片的布局 */
    transform: translateY(-5px);

    /* 紫色描边 + 明显阴影 */
    border-color: var(--ics-accent);
    box-shadow: var(--ics-hover-shadow);
  }

  /* 两个按钮都只在鼠标悬停时填充紫色 */

  .ics-page .ics-hero-actions .ics-hero-button:hover {
    background: var(--ics-accent);
    color: #ffffff;

    border-color: var(--ics-accent);
    box-shadow: 0 5px 14px rgba(0, 0, 0, 0.12);

    text-decoration: none;
  }

}


/* =========================================================
   平板端
   ========================================================= */

@media screen and (max-width: 900px) {

  .ics-page .ics-hero {
    grid-template-columns: minmax(0, 1fr) 230px;
    gap: 24px;
    padding: 26px;
  }

  .ics-page .ics-hero-title {
    font-size: 1.8rem;
  }

  .ics-page .ics-members {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .ics-page .ics-members-five {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .ics-page .ics-research-grid {
    grid-template-columns: minmax(0, 1fr);
  }

}


/* =========================================================
   窄屏：首屏改为上下布局
   ========================================================= */

@media screen and (max-width: 760px) {

  .ics-page .ics-hero {
    grid-template-columns: minmax(0, 1fr);
    gap: 24px;
  }

  .ics-page .ics-hero-text {
    text-align: center;
  }

  .ics-page .ics-hero-lead {
    text-align: left;
  }

  .ics-page .ics-hero-tags,
  .ics-page .ics-hero-actions {
    justify-content: center;
  }

  .ics-page .ics-hero-logo-wrap {
    max-width: 240px;
    justify-self: center;
  }

  .ics-page .ics-values {
    grid-template-columns: minmax(0, 1fr);
  }

}


/* =========================================================
   手机端
   ========================================================= */

@media screen and (max-width: 620px) {

  .ics-page .ics-hero {
    padding: 22px 18px;
    margin-bottom: 32px;
    border-radius: 14px;
  }

  .ics-page .ics-hero-title {
    font-size: 1.65rem;
  }

  .ics-page .ics-hero-subtitle {
    font-size: 0.95rem;
  }

  .ics-page .ics-hero-lead {
    font-size: 0.97rem;
  }

  .ics-page .ics-hero-logo-wrap {
    max-width: 210px;
  }

  .ics-page .ics-section {
    margin-top: 34px;
  }

  .ics-page .ics-section-title {
    font-size: 1.35rem;
    margin-bottom: 18px;
  }

  .ics-page .ics-intro-box,
  .ics-page .ics-value-card,
  .ics-page .ics-research-item,
  .ics-page .ics-mission {
    padding: 20px 18px;
  }

  .ics-page .ics-text,
  .ics-page .ics-visitor-desc {
    text-align: left;
  }

  .ics-page .ics-visitor {
    grid-template-columns: minmax(0, 1fr);
    gap: 18px;

    padding: 22px 18px;
    text-align: center;
  }

  .ics-page .ics-members {
    grid-template-columns: minmax(0, 1fr);
    width: 100%;
    max-width: 380px;
    margin: 0 auto;
  }

  .ics-page .ics-members-five {
    grid-template-columns: minmax(0, 1fr);
  }

  .ics-page .ics-member-card {
    padding: 2px 16px 10px;
  }

  .ics-page .ics-member-photo {
    flex-basis: 230px;
    height: 230px;
    max-height: 230px;
    object-position: center bottom;
  }

  .ics-page .ics-ending {
    margin-top: 40px;
  }

}


/* =========================================================
   减少动态效果时保留描边和阴影，仅取消位移动画
   ========================================================= */

@media (prefers-reduced-motion: reduce) {

  .ics-page .ics-hover-card,
  .ics-page .ics-hero-actions .ics-hero-button {
    transition: none;
  }

  .ics-page .ics-hover-card:hover {
    transform: none;
  }

}

</style>


<div class="ics-page" lang="en">


<!-- =========================================================
     首屏
     ========================================================= -->

<section
  class="ics-hero ics-hover-card"
  aria-labelledby="ics-hero-title">

  <div class="ics-hero-text">

    <div class="ics-hero-badge en">
      ICS Lab
    </div>

    <h2 class="ics-hero-title" id="ics-hero-title">
      Intelligent Cooperative Systems Lab
    </h2>

    <p class="ics-hero-subtitle en">
      Intelligent Cooperative Systems Laboratory
    </p>

    <p class="ics-hero-lead">
      With intelligent cooperation at the heart of our research,
      we study how to integrate communication, sensing, and control
      in future intelligent wireless networks and unmanned systems.
    </p>

    <div class="ics-hero-tags" aria-label="Research topics">

      <span class="ics-hero-tag">
        Integrated Communication, Sensing, and Control
      </span>

      <span class="ics-hero-tag">
        Intelligent Metasurfaces
      </span>

      <span class="ics-hero-tag">
        UAV Communications
      </span>

      <span class="ics-hero-tag">
        AI-Enabled Communications
      </span>

    </div>

    <nav class="ics-hero-actions" aria-label="Research group page navigation">

      <a class="ics-hero-button" href="#ics-research">
        Research Areas
      </a>

      <a class="ics-hero-button" href="#ics-members">
        Group Members
      </a>

    </nav>

  </div>


  <div class="ics-hero-logo-wrap">

    <img
      src="{{ '/assets/img/ICS_Lab_LOGO.png' | relative_url }}"
      class="ics-logo"
      alt="ICS Lab – Intelligent Cooperative Systems Laboratory logo"
      decoding="async">

  </div>

</section>


<!-- =========================================================
     课题组简介
     ========================================================= -->

<section
  class="ics-section"
  id="ics-about"
  aria-labelledby="ics-about-title">

  <h2 class="ics-section-title" id="ics-about-title">
    About the Research Group
  </h2>

  <div class="ics-intro-box ics-hover-card">

    <p class="ics-text">
      <span class="en">ICS Lab</span> (the
      <span class="en">Intelligent Cooperative Systems Laboratory</span>)
      focuses on integrating communication, sensing, and control in future
      intelligent wireless systems. We study how these systems can
      intelligently acquire information, maintain reliable connections,
      and coordinate autonomously in complex, dynamic environments.
      Our research spans fundamental theory, algorithm development,
      and system applications.
    </p>

    <p class="ics-text">
      Intelligent cooperation is central to our work. Communication enables
      efficient and reliable information exchange. Sensing helps us understand
      the wireless environment and determine the states of targets and systems.
      Intelligent control enables networks and unmanned systems to make
      autonomous decisions and coordinate their actions. Together, we explore
      how future intelligent wireless networks and unmanned systems can
      benefit from
      <span class="en">Integrated Communication, Sensing and Control Systems</span>.
    </p>

  </div>

</section>


<!-- =========================================================
     ICS 的内涵
     ========================================================= -->

<section
  class="ics-section"
  id="ics-values"
  aria-labelledby="ics-values-title">

  <h2 class="ics-section-title" id="ics-values-title">
    What Is <span class="en">ICS?</span>
  </h2>

  <p class="ics-text">
    <span class="en">ICS</span>
    stands for Intelligent Cooperative Systems and reflects our research
    on integrating communication, sensing, and control.
    It also represents our shared commitment to
    <span class="en">Innovation, Collaboration, and Synergy</span>.
  </p>


  <div class="ics-values">

    <div class="ics-value-card ics-hover-card">

      <div class="ics-value-letter en">I</div>

      <div class="ics-value-title en">
        Innovation
      </div>

      <div class="ics-value-cn">
        Original Thinking
      </div>

      <div class="ics-value-desc">
        We pursue original research on emerging topics and fundamental
        scientific questions. We encourage members to ask new questions,
        explore new theories, and develop new methods.
      </div>

    </div>


    <div class="ics-value-card ics-hover-card">

      <div class="ics-value-letter en">C</div>

      <div class="ics-value-title en">
        Collaboration
      </div>

      <div class="ics-value-cn">
        Working Together
      </div>

      <div class="ics-value-desc">
        We value teamwork, open communication, and mutual support.
        We advance our research through in-depth discussions and
        by combining our complementary strengths.
      </div>

    </div>


    <div class="ics-value-card ics-hover-card">

      <div class="ics-value-letter en">S</div>

      <div class="ics-value-title en">
        Synergy
      </div>

      <div class="ics-value-cn">
        Coordinated Effort
      </div>

      <div class="ics-value-desc">
        We bring together members with different areas of expertise
        and connect ideas across research fields. By exploring problems
        together, we develop our skills and continue to grow.
      </div>

    </div>

  </div>

</section>


<!-- =========================================================
     课题组宗旨与目标
     ========================================================= -->

<section
  class="ics-section"
  id="ics-mission"
  aria-labelledby="ics-mission-title">

  <h2 class="ics-section-title" id="ics-mission-title">
    Our Mission and Goals
  </h2>

  <div class="ics-mission ics-hover-card">

    <p class="ics-mission-main">
      With intelligent cooperation as our guiding principle,
      we explore future intelligent systems that integrate
      communication for connectivity, sensing for understanding,
      and intelligent control for coordinated action.
    </p>

  </div>

  <p class="ics-text">
    We pursue both problem-driven research and emerging research directions,
    connecting fundamental theory and algorithm design with practical applications.
    We aim to address key challenges in future wireless networks, low-altitude
    intelligent networks, unmanned systems, and intelligent cooperative systems
    through a research program that spans theoretical modeling, algorithm design,
    and system validation.
  </p>

  <p class="ics-text">
    We help our members develop the ability to think independently,
    innovate in research, work as a team, and keep learning.
    We encourage them to explore new ideas in an open, rigorous,
    and supportive research environment and gradually build the skills
    and research interests they can pursue over the long term.
  </p>

</section>


<!-- =========================================================
     主要研究方向
     ========================================================= -->

<section
  class="ics-section"
  id="ics-research"
  aria-labelledby="ics-research-title">

  <h2 class="ics-section-title" id="ics-research-title">
    Main Research Areas
  </h2>

  <div class="ics-research-grid">


    <div class="ics-research-item ics-hover-card">

      <div class="ics-research-cn">
        Joint Communication and Sensing
      </div>

      <div class="ics-research-en en">
        Integrated Sensing and Communication (ISAC)
      </div>

    </div>


    <div class="ics-research-item ics-hover-card">

      <div class="ics-research-cn">
        Joint Communication, Sensing, and Control
      </div>

      <div class="ics-research-en en">
        Integrated Communication, Sensing and Control
      </div>

    </div>


    <div class="ics-research-item ics-hover-card">

      <div class="ics-research-cn">
        Drone Communications and Intelligent Low-Altitude Networks
      </div>

      <div class="ics-research-en en">
        UAV Communications and Low-Altitude Intelligent Networks
      </div>

    </div>


    <div class="ics-research-item ics-hover-card">

      <div class="ics-research-cn">
        Intelligent Coordination of Multiple Unmanned Systems
      </div>

      <div class="ics-research-en en">
        Intelligent Cooperation for Multi-UAV Systems
      </div>

    </div>


    <div class="ics-research-item ics-hover-card">

      <div class="ics-research-cn">
        Intelligent Metasurfaces and Reconfigurable Wireless Environments
      </div>

      <div class="ics-research-en en">
        RIS / SIM and Reconfigurable Wireless Environments
      </div>

    </div>


    <div class="ics-research-item ics-hover-card">

      <div class="ics-research-cn">
        AI-Enabled Wireless Communications
      </div>

      <div class="ics-research-en en">
        Artificial Intelligence for Wireless Communications
      </div>

    </div>


  </div>

</section>


<!-- =========================================================
     合作学者
     ========================================================= -->

<section
  class="ics-section"
  id="ics-members"
  aria-labelledby="ics-members-title">

  <h2 class="ics-section-title" id="ics-members-title">
    Research Collaborators
  </h2>

  <!-- ==================== 合作学者 1 ==================== -->

  <div class="ics-visitor ics-hover-card">

    <img
      src="{{ '/assets/img/group/Hui_Wang.jpg' | relative_url }}"
      class="ics-visitor-photo"
      alt="Hui Wang"
      loading="lazy"
      decoding="async">

    <div>

      <div class="ics-visitor-name">
        Hui Wang
      </div>

      <div class="ics-visitor-role">
        Research Collaborator · Zhejiang University
      </div>

      <p class="ics-visitor-desc">
        Hui Wang is a postdoctoral researcher at Liangzhu Laboratory,
        Zhejiang University, and received a Ph.D. from Shandong University
        in 2025. Research interests include brain–computer interfaces,
        language decoding, large-scale models for electroencephalography
        (EEG), and graph neural networks. Hui Wang has published several
        papers in journals including Expert Systems with Applications
        and IEEE Transactions on Affective Computing.
      </p>

    </div>

  </div>

  <!-- ==================== 合作学者 2 ==================== -->

  <div class="ics-visitor ics-hover-card">

    <img
      src="{{ '/assets/img/group/Jinyuan_Liu.jpg' | relative_url }}"
      class="ics-visitor-photo"
      alt="Jinyuan Liu"
      loading="lazy"
      decoding="async">

    <div>

      <div class="ics-visitor-name">
        Jinyuan Liu
      </div>

      <div class="ics-visitor-role">
        Research Collaborator · Nanyang Technological University, Singapore
      </div>

      <p class="ics-visitor-desc">
        Jinyuan Liu earned a bachelor’s degree from the University of
        Electronic Science and Technology of China, a master’s degree
        from Imperial College London, and a Ph.D. from Nanyang Technological
        University. Research interests include fluid antennas,
        rate-splitting multiple access (RSMA), and system performance analysis.
      </p>

    </div>

  </div>

  <!-- ==================== 合作学者 3 ==================== -->

  <div class="ics-visitor ics-hover-card">

    <img
      src="{{ '/assets/img/group/Yufei_Chen.jpg' | relative_url }}"
      class="ics-visitor-photo"
      alt="Yufei Chen"
      loading="lazy"
      decoding="async">

    <div>

      <div class="ics-visitor-name">
        Yufei Chen
      </div>

      <div class="ics-visitor-role">
        Research Collaborator · Xidian University
      </div>

      <p class="ics-visitor-desc">
        Yufei Chen received a Ph.D. from Xidian University and undertook
        government-sponsored joint doctoral training at Nanyang Technological
        University. Yufei Chen’s research in wireless communications and
        signal processing includes message passing algorithms, multiuser
        detection and coding, and extremely large-scale MIMO.
      </p>

    </div>

  </div>

  <!-- ==================== 合作学者 4 ==================== -->

  <div class="ics-visitor ics-hover-card">

    <img
      src="{{ '/assets/img/group/Yunxiao_Li.png' | relative_url }}"
      class="ics-visitor-photo"
      alt="Yunxiao Li"
      loading="lazy"
      decoding="async">

    <div>

      <div class="ics-visitor-name">
        Yunxiao Li
      </div>

      <div class="ics-visitor-role">
        Research Collaborator · Shandong University
      </div>

      <p class="ics-visitor-desc">
        Yunxiao Li is a Ph.D. student at Shandong University.
        Research interests include integrated sensing and communication,
        fluid antennas, UAV trajectory optimization, and physical layer security.
      </p>

    </div>

  </div>


  <!-- ==================== 合作学者 5 ==================== -->

  <div class="ics-visitor ics-hover-card">

    <img
      src="{{ '/assets/img/group/chengxuejun.jpg' | relative_url }}"
      class="ics-visitor-photo"
      alt="Xuejun Cheng"
      loading="lazy"
      decoding="async">

    <div>

      <div class="ics-visitor-name">
        Xuejun Cheng (<a href="https://scholar.google.com/citations?user=anxnepIAAAAJ&amp;hl=zh-CN">Google Scholar Profile</a>)
      </div>

      <div class="ics-visitor-role">
        Research Collaborator · Shandong University
      </div>

      <p class="ics-visitor-desc">
        Xuejun Cheng is a Ph.D. student at Shandong University and
        a government-sponsored visiting doctoral student at the National
        University of Singapore. Research interests include beamforming
        for intelligent metasurfaces, integrated sensing and communication,
        and multiple access techniques.
      </p>

    </div>

  </div>


  <!-- ==================== 合作学者 6 ==================== -->

  <div class="ics-visitor ics-hover-card">

    <img
      src="{{ '/assets/img/group/wangmaoyuan.png' | relative_url }}"
      class="ics-visitor-photo"
      alt="Maoyuan Wang"
      loading="lazy"
      decoding="async">

    <div>

      <div class="ics-visitor-name">
        Maoyuan Wang
      </div>

      <div class="ics-visitor-role">
        Research Collaborator · Shandong University
      </div>

      <p class="ics-visitor-desc">
        Maoyuan Wang is a master’s student at Shandong University,
        received the National Scholarship for Master’s Students,
        and was recommended to apply for the President’s Scholarship.
        Research interests include flexible intelligent metasurfaces,
        integrated sensing and communication, and deep reinforcement learning.
      </p>

    </div>

  </div>

  <!-- ==================== 合作学者 7 ==================== -->

  <div class="ics-visitor ics-hover-card">

    <img
      src="{{ '/assets/img/group/Peilin_Ren.jpg' | relative_url }}"
      class="ics-visitor-photo"
      alt="Peilin Ren"
      loading="lazy"
      decoding="async">

    <div>

      <div class="ics-visitor-name">
        Peilin Ren
      </div>

      <div class="ics-visitor-role">
        Research Collaborator · Shandong Normal University
      </div>

      <p class="ics-visitor-desc">
        Peilin Ren earned a master’s degree from Shandong Normal University
        in 2024 and plans to pursue a Ph.D. Research interests include
        covert communications, intelligent metasurfaces, near-field
        communications, and integrated sensing and communication.
      </p>

    </div>

  </div>

  <!--
    新增合作学者时复制完整卡片。
    请保留 class 中的 ics-hover-card，以保持统一悬停效果。
  -->

</section>


<!-- =========================================================
     硕士研究生
     ========================================================= -->

<section
  class="ics-section"
  id="ics-masters"
  aria-labelledby="ics-masters-title">

  <h2 class="ics-section-title" id="ics-masters-title">
    Master’s Students
  </h2>

  <div class="ics-members ics-members-five">


    <!-- ==================== 硕士生 1 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Zhiting_Chen.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Zhiting Chen"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Zhiting Chen
        </div>

        <div class="ics-member-role">
          Master’s Student
        </div>

        <div class="ics-member-status">
          2027 Cohort · Professional Master’s Program
        </div>

        <div class="ics-member-status">
          Digital Twins and UAV-ISAC
        </div>

      </div>

    </div>

    <!-- 新增硕士生时，在本 .ics-members 内复制完整卡片。 -->

  </div>

</section>


<!-- =========================================================
     协助指导硕士研究生
     ========================================================= -->

<section
  class="ics-section"
  id="ics-masters"
  aria-labelledby="ics-masters-title">

  <h2 class="ics-section-title" id="ics-masters-title">
    Co-Supervised Graduate Students
  </h2>

  <div class="ics-members ics-members-five">

    <!-- ==================== 协助指导硕士生 1 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Yingying_Du.png' | relative_url }}"
        class="ics-member-photo"
        alt="Yingying Du"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Yingying Du
        </div>

        <div class="ics-member-role">
          Master’s Student
        </div>

        <div class="ics-member-status">
          2025 Cohort · Northeastern University
        </div>

        <div class="ics-member-status">
          Integrated Sensing and Communication
        </div>

      </div>

    </div>

    <!-- ==================== 协助指导硕士生 2 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Ruifeng_Xue.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Ruifeng Xue"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Ruifeng Xue
        </div>

        <div class="ics-member-role">
          Master’s Student
        </div>

        <div class="ics-member-status">
          2026 Cohort · Northeastern University
        </div>

        <div class="ics-member-status">
          Wireless Communications and Large Models at the Edge
        </div>

      </div>

    </div>

    <!-- ==================== 协助指导硕士生 3 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Shiyao_Guo.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Shiyao Guo"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Shiyao Guo
        </div>

        <div class="ics-member-role">
          Master’s Student
        </div>

        <div class="ics-member-status">
          2025 Cohort · Shandong University
        </div>

        <div class="ics-member-status">
          Intelligent Metasurfaces and ISAC
        </div>

      </div>

    </div>

    <!-- ==================== 协助指导硕士生 4 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Junyi_Li.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Junyi Li"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Junyi Li
        </div>

        <div class="ics-member-role">
          Master’s Student
        </div>

        <div class="ics-member-status">
          2026 Cohort · Shandong University
        </div>

        <div class="ics-member-status">
          Sparse Bayesian Learning and AFDM
        </div>

      </div>

    </div>


    <!-- 新增硕士生时，在本 .ics-members 内复制完整卡片。 -->

  </div>

</section>


<!-- =========================================================
     本科生
     ========================================================= -->

<section
  class="ics-section"
  id="ics-undergraduates"
  aria-labelledby="ics-undergraduates-title">

  <h2 class="ics-section-title" id="ics-undergraduates-title">
    Undergraduate Students
  </h2>

  <div class="ics-members ics-members-five">


    <!-- ==================== 本科生 1 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Luhan_Wang.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Luhan Wang"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Luhan Wang
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2025 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Northeastern University · Communication Engineering
        </div>

      </div>

    </div>


    <!-- ==================== 本科生 2 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Yilin_Wang.png' | relative_url }}"
        class="ics-member-photo"
        alt="Yilin Wang"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Yilin Wang
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2026 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Northeastern University · Communication Engineering
        </div>

      </div>

    </div>

    <!-- ==================== 本科生 3 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Liwen_Liang.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Liwen Liang"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Liwen Liang
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2025 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Northeastern University · Communication Engineering
        </div>

      </div>

    </div>

    <!-- ==================== 本科生 4 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Yenan_Zhang.png' | relative_url }}"
        class="ics-member-photo"
        alt="Yenan Zhang"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Yenan Zhang
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2026 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Northeastern University · Communication Engineering
        </div>

      </div>

    </div>

    <!-- ==================== 本科生 5 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Linrui_Wei.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Linrui Wei"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Linrui Wei
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2025 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Northeastern University · Electronic Information Engineering
        </div>

      </div>

    </div>

    <!-- ==================== 本科生 6 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Haoyu_Zhao.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Haoyu Zhao"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Haoyu Zhao
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2026 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Northeastern University · Mathematics
        </div>

      </div>

    </div>

    <!-- ==================== 本科生 7 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Zitong_Cheng.png' | relative_url }}"
        class="ics-member-photo"
        alt="Zitong Cheng"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Zitong Cheng
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2024 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Northeastern University · Electronic Information Engineering
        </div>

      </div>

    </div>

    <!-- ==================== 本科生 8 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Lujia_Li.png' | relative_url }}"
        class="ics-member-photo"
        alt="Lujia Li"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Lujia Li
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2025 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Northeastern University · Communication Engineering
        </div>

      </div>

    </div>

    <!-- ==================== 本科生 9 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Xinyi_Zhou.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Xinyi Zhou"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Xinyi Zhou
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2025 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Shandong University · Communication Engineering
        </div>

      </div>

    </div>

    <!-- ==================== 本科生 10 ==================== -->

    <div class="ics-member-card ics-hover-card">

      <img
        src="{{ '/assets/img/group/Yiming_Xu.jpg' | relative_url }}"
        class="ics-member-photo"
        alt="Yiming Xu"
        loading="lazy"
        decoding="async">

      <div class="ics-member-info">

        <div class="ics-member-name">
          Yiming Xu
        </div>

        <div class="ics-member-role">
          Undergraduate
        </div>

        <div class="ics-member-status">
          2024 Cohort · Enrolled
        </div>

        <div class="ics-member-status">
          Qingdao University · Control Engineering
        </div>

      </div>

    </div>

    <!-- 新增本科生时，在本 .ics-members 内复制完整卡片。 -->

  </div>

</section>


<!-- =========================================================
     页尾
     ========================================================= -->

<div class="ics-ending">

  <div class="ics-ending-cn">
    Innovation · Collaboration · Growing Together
  </div>

  <div class="ics-ending-en en">
    Innovation · Collaboration · Synergy
  </div>

</div>


</div>
