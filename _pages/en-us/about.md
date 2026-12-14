---
page_id: about
layout: about
title: "Home"
permalink: /
subtitle: >
  <br>

selected_papers: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

<style>
/* Base styles */
html,
body {
  overflow-x: hidden;
}

.profile-page {
  --profile-accent: var(--global-theme-color, #b509ac);
  --profile-surface: var(--global-card-bg-color, #ffffff);
  --profile-divider: var(--global-divider-color, #e6e6e6);
  --profile-muted: var(--global-text-color-light, #888888);
  --profile-hover-tint: rgba(181, 9, 172, 0.045);
  --profile-hover-shadow:
    0 14px 30px rgba(0, 0, 0, 0.085),
    0 5px 14px rgba(181, 9, 172, 0.12);

  max-width: 1120px;
  margin: 0 auto;
  line-height: 1.8;
}

/* Inherit the site’s dark theme. */
html[data-theme="dark"] .profile-page {
  --profile-hover-tint: rgba(181, 9, 172, 0.10);
  --profile-hover-shadow:
    0 14px 30px rgba(0, 0, 0, 0.30),
    0 5px 18px rgba(181, 9, 172, 0.20);
}

.profile-page,
.profile-page * {
  box-sizing: border-box;
}

/* Use Times New Roman for English text. */
.profile-page,
.profile-page .en,
.profile-page .en * {
  font-family: "Times New Roman", Times, serif !important;
}

/* Profile header */
.profile-top {
  display: grid;
  grid-template-columns: 190px 1fr 190px;
  gap: 34px;
  align-items: center;
  margin-top: 8px;
  margin-bottom: 26px;
  padding: 24px 0 18px;
}

.profile-photo-wrap,
.profile-logo-wrap {
  text-align: center;
}

.profile-photo {
  width: 190px;
  max-width: 100%;
  height: auto;
  display: block;
  margin: 0 auto;
  border-radius: 8px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
}

.profile-info {
  min-width: 0;
  font-size: 1rem;
  line-height: 2;
}

.profile-info-row {
  display: flex;
  align-items: baseline;
  gap: 8px;
  margin: 4px 0;
}

.profile-info-label {
  flex: 0 0 5.2em;
  font-weight: 600;
}

.profile-logo {
  width: 175px;
  max-width: 100%;
  height: auto;
  display: block;
  margin: 0 auto;
}

/* Name and welcome message */
.profile-name {
  margin: 4px 0;
  font-size: 2.05rem;
  font-weight: 700;
}

.profile-info-row > span:last-child {
  min-width: 0;
  overflow-wrap: anywhere;
}

.profile-welcome {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.65rem 1rem;
  margin: 0 0 26px;
  font-size: 1rem;
  color: var(--profile-muted);
}

/* Section headings and body text */
.profile-section {
  margin: 44px 0;
}

.profile-section-title {
  font-size: 1.62rem;
  font-weight: 700;
  margin-bottom: 22px;
  padding-bottom: 10px;
  border-bottom: 2px solid var(--profile-divider);
}

.profile-section-title::before {
  content: "";
  display: inline-block;
  width: 5px;
  height: 1.12em;
  margin-right: 11px;
  border-radius: 4px;
  background: var(--profile-accent);
  vertical-align: -0.12em;
}

.profile-text p {
  text-align: left;
  line-height: 1.85;
  margin-top: 0;
  margin-bottom: 1.25em;
}

/* Biography */
.profile-intro-card {
  background: var(--profile-surface);
  border: 1px solid var(--profile-divider);
  border-radius: 14px;
  padding: 28px 30px;
  box-shadow: 0 5px 18px rgba(0, 0, 0, 0.045);
}

/* Appointments and education */
.timeline {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.timeline-item {
  display: grid;
  grid-template-columns: 165px 1fr;
  gap: 24px;
  padding: 18px 20px;
  border: 1px solid var(--profile-divider);
  border-radius: 12px;
  background: var(--profile-surface);
}

.timeline-item > div {
  min-width: 0;
}

.timeline-date {
  font-family: "Times New Roman", Times, serif;
  font-weight: 700;
  color: var(--profile-accent);
}

.timeline-main {
  font-weight: 600;
  transition: color 0.22s ease;
}

.timeline-sub {
  margin-top: 3px;
  font-size: 0.94rem;
  color: var(--profile-muted);
}

/* Research interests */
.research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.research-tag {
  display: inline-block;
  padding: 7px 14px;
  border: 1px solid var(--profile-accent);
  border-radius: 999px;
  color: var(--profile-accent);
  font-size: 0.94rem;
  font-weight: 600;
  background: var(--profile-surface);
}

/* Professional service */
.service-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

.service-card {
  padding: 18px 20px;
  border: 1px solid var(--profile-divider);
  border-radius: 12px;
  background: var(--profile-surface);
}

/* Publications */
.pub-note {
  margin-bottom: 20px;
  padding: 14px 18px;
  border-left: 4px solid var(--profile-accent);
  border-radius: 0 10px 10px 0;
  background: var(--profile-surface);
}

.pub-item {
  margin-bottom: 20px;
  padding: 18px 20px;
  border: 1px solid var(--profile-divider);
  border-radius: 12px;
  background: var(--profile-surface);
}

.pub-index {
  font-family: "Times New Roman", Times, serif;
  font-weight: 700;
  color: var(--profile-accent);
}

/* Selected papers */
.pub-text {
  line-height: 1.75;
}

/* Highlight the author’s name and journal titles. */
.profile-page .pub-text.en strong {
  font-weight: 700 !important;
}

/* Use bold italics for journal titles. */
.profile-page .pub-text.en strong em {
  font-weight: 700 !important;
  font-style: italic !important;
}

/* Patents and applications */
.patent-list {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.patent-item {
  padding: 16px 18px;
  border: 1px solid var(--profile-divider);
  border-radius: 11px;
  background: var(--profile-surface);
}

/* Honors and awards */
.award-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px 18px;
}

.award-item {
  padding: 15px 17px;
  border: 1px solid var(--profile-divider);
  border-radius: 11px;
  background: var(--profile-surface);
}

/* Prospective students and collaboration */
.coop-box {
  padding: 24px 28px;
  border-left: 4px solid var(--profile-accent);
  border-radius: 0 12px 12px 0;
  background: var(--profile-surface);
}

/* Site statistics */
.visit-counter {
  text-align: center;
  margin-top: 48px;
  padding-top: 22px;
  border-top: 1px solid var(--profile-divider);
  font-size: 0.9rem;
  color: var(--profile-muted);
}

/* =========================================================
   Apply profile-hover-card to individual cards, not to their containers.
   ========================================================= */
.profile-page .profile-hover-card {
  position: relative;
  z-index: 0;
  transition:
    transform 0.22s ease,
    border-color 0.22s ease,
    box-shadow 0.22s ease;
}

.profile-page .research-tag {
  position: relative;
  z-index: 0;
  transition:
    transform 0.22s ease,
    color 0.22s ease,
    background-color 0.22s ease,
    border-color 0.22s ease,
    box-shadow 0.22s ease;
}

/* Extend the hover area below a raised card to prevent flicker. */
.profile-page .profile-hover-card::after,
.profile-page .research-tag::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: -6px;
  height: 6px;
  background: transparent;
  pointer-events: none;
}

/* Highlight a card when a link inside it receives keyboard focus. */
.profile-page .profile-hover-card:focus-within {
  z-index: 1;
  border-color: var(--profile-accent);
  background-image: linear-gradient(
    var(--profile-hover-tint),
    var(--profile-hover-tint)
  );
  box-shadow: var(--profile-hover-shadow);
}

.profile-page a:focus-visible {
  outline: 2px solid var(--profile-accent);
  outline-offset: 3px;
  border-radius: 3px;
}

/* Use hover effects only on devices that support hovering. */
@media (any-hover: hover) {
  .profile-page .profile-hover-card:hover {
    z-index: 1;
    transform: translateY(-4px);
    border-color: var(--profile-accent);
    background-image: linear-gradient(
      var(--profile-hover-tint),
      var(--profile-hover-tint)
    );
    box-shadow: var(--profile-hover-shadow);
  }

  .profile-page .timeline-item:hover .timeline-main {
    color: var(--profile-accent);
  }

  /* Highlight only the active tag. */
  .profile-page .research-tag:hover {
    z-index: 1;
    transform: translateY(-3px);
    color: #ffffff;
    border-color: var(--profile-accent);
    background-color: var(--profile-accent);
    box-shadow: 0 7px 18px rgba(181, 9, 172, 0.24);
  }

  .profile-page .research-tag:hover * {
    color: inherit;
  }

  .profile-page .profile-hover-card:hover::after,
  .profile-page .research-tag:hover::after {
    pointer-events: auto;
  }
}

/* Responsive layout */
@media screen and (max-width: 900px) {
  .profile-top {
    grid-template-columns: 170px 1fr;
  }

  .profile-logo-wrap {
    grid-column: 1 / -1;
  }

  .profile-logo {
    width: 155px;
  }

  .service-grid,
  .award-grid {
    grid-template-columns: 1fr;
  }
}

@media screen and (max-width: 650px) {
  .container,
  .container.mt-5 {
    width: 100% !important;
    max-width: 100% !important;
    box-sizing: border-box;
    padding-left: 18px !important;
    padding-right: 18px !important;
  }

  .profile-top {
    grid-template-columns: 1fr;
    gap: 18px;
    text-align: center;
  }

  .profile-photo {
    width: 190px;
  }

  .profile-logo {
    display: none;
  }

  .profile-info {
    text-align: left;
  }

  .profile-info-row {
    display: block;
  }

  .profile-info-label {
    display: inline;
    min-width: 0;
  }

  .timeline-item {
    grid-template-columns: 1fr;
    gap: 5px;
  }

  .profile-section {
    margin: 36px 0;
  }

  .profile-section-title {
    font-size: 1.4rem;
  }

  .profile-page .profile-info,
  .profile-page .profile-hover-card,
  .profile-page .research-tag {
    overflow-wrap: anywhere;
  }
}

/* Keep colors and shadows but suppress motion when requested. */
@media (prefers-reduced-motion: reduce) {
  .profile-page .profile-hover-card,
  .profile-page .research-tag,
  .profile-page .timeline-main {
    transition: none !important;
  }

  .profile-page .profile-hover-card:hover,
  .profile-page .research-tag:hover {
    transform: none !important;
  }
}
</style>

<div class="profile-page" lang="en">

<!-- Profile header -->

<div class="profile-top">

  <div class="profile-photo-wrap">
    <img
      src="{{ '/assets/img/Qian_Zhang_GitHub_2.png' | relative_url }}"
      class="profile-photo"
      alt="Qian Zhang">
  </div>

  <div class="profile-info">

    <div class="profile-info-row">
      <span class="profile-info-label">University:</span>
      <span>Northeastern University at Qinhuangdao</span>
    </div>

    <div class="profile-info-row">
      <span class="profile-info-label">School:</span>
      <span>School of Computer and Communication Engineering</span>
    </div>

    <div class="profile-info-row">
      <span class="profile-info-label">Position:</span>
      <span>Associate Professor</span>
    </div>

    <div class="profile-info-row">
      <span class="profile-info-label">Degree:</span>
      <span>Ph.D. in Engineering</span>
    </div>

    <div class="profile-info-row">
      <span class="profile-info-label">Alma mater:</span>
      <span>Shandong University</span>
    </div>

    <div class="profile-info-row">
      <span class="profile-info-label">Email:</span>
      <span class="en"><a href="mailto:zq869054246@163.com">zq869054246@163.com</a></span>
    </div>

  </div>

  <div class="profile-logo-wrap">
    <img
      src="{{ '/assets/img/Northeastern_University.png' | relative_url }}"
      class="profile-logo"
      alt="Northeastern University logo">
  </div>

</div>

<!-- Name and links -->

<h1 class="profile-name">Qian Zhang</h1>

<p class="profile-welcome">
  <span>Welcome to my homepage!</span>
  <a href="https://scholar.google.com/citations?user=hs8KAR4AAAAJ&amp;hl=en"
     style="display: inline-block;
            vertical-align: middle;
            padding: 0.3rem 0.8rem;
            border: 1px solid currentColor;
            border-radius: 6px;
            background: transparent;
            color: var(--global-theme-color, #b509ac);
            font-size: 1rem;
            font-weight: 500;
            line-height: 1.4;
            text-decoration: none;
            white-space: nowrap;
            transition: none !important;
            animation: none !important;
            transform: none !important;
            box-shadow: none !important;">
    Google Scholar
  </a>
  <a href="../research-news/"
     style="display: inline-block;
            vertical-align: middle;
            padding: 0.3rem 0.8rem;
            border: 1px solid currentColor;
            border-radius: 6px;
            background: transparent;
            color: var(--global-theme-color, #b509ac);
            font-size: 1rem;
            font-weight: 500;
            line-height: 1.4;
            text-decoration: none;
            white-space: nowrap;
            transition: none !important;
            animation: none !important;
            transform: none !important;
            box-shadow: none !important;">
    Latest News 🎉
  </a>
</p>

<!-- Biography -->

<section class="profile-section">

  <h2 class="profile-section-title">👨‍🏫 About Me</h2>

  <div class="profile-intro-card profile-text profile-hover-card">

    <p>
      I am <strong>Qian Zhang</strong>, an <strong>Associate Professor</strong> in the
      School of Computer and Communication Engineering at Northeastern University at Qinhuangdao,
      where I supervise <strong>master’s students</strong>. My research focuses on intelligent
      metasurfaces and the use of convex optimization and artificial intelligence in wireless
      communications and sensing. I am a member of the Laboratory for Intelligent Networking
      and Advanced Computing Technologies and the Hebei Key Laboratory of Marine Perception
      Network and Data Processing.
    </p>

    <p>
      I entered the doctoral program at Shandong University directly after my undergraduate
      studies and earned my <strong>Ph.D. in Engineering</strong> in June 2026. My advisor
      was Prof. Ju Liu, and my co-advisor was Prof. Zheng Dong. From November 2024 to
      November 2025, I was a visiting Ph.D. student in the School of Electrical and Electronic
      Engineering at Nanyang Technological University, Singapore. With funding from the
      <strong>China Scholarship Council</strong>, I worked with Prof. Yong Liang Guan
      and Prof. Chau Yuen (IEEE Fellow).
    </p>

    <p>
      I have published more than 30 papers, including <strong>21 as first author,
      co-first author, or corresponding author</strong>. My work has appeared in the
      <em>IEEE Journal on Selected Areas in Communications</em>,
      <em>IEEE Transactions on Wireless Communications</em>,
      <em>IEEE Transactions on Communications</em>, and the proceedings of IEEE ICC
      and IEEE ICASSP. Two of my first-author papers are
      <strong>🏆 ESI Highly Cited Papers</strong>. One of my first-author papers ranked
      among the <strong>two most popular articles of the year</strong> in
      <em>IEEE Communications Letters</em>. Five of my papers have appeared in the
      <strong>monthly top 50</strong> in <em>IEEE Transactions on Vehicular Technology</em>,
      <em>IEEE Wireless Communications Letters</em>, <em>IEEE Communications Letters</em>,
      or <em>IEEE Network</em>. I am also a named inventor on three granted patents.
    </p>

    <p>
      I am a member of IEEE and the China Institute of Communications. I serve on the
      Technical Committee on Traffic Video of the China Society of Image and Graphics
      (CSIG) and the inaugural Young Editorial Board of <em>China Communications</em>.
      I served as Technical Program Committee (TPC) Chair for IEEE PIMRC 2026 and have
      served on the TPCs of IEEE ICC, GLOBECOM, and WCNC on multiple occasions.
      I regularly review submissions for more than ten international journals.
    </p>

    <p>
      As a core team member, I have contributed to projects funded by the National Key
      R&amp;D Program of China, the General Program of the National Natural Science
      Foundation of China, and the Major Science and Technology Demonstration Projects
      of the Shandong Provincial Key R&amp;D Program.
    </p>

    <p>
      I received awards for both my doctoral dissertation and my undergraduate thesis,
      as well as Outstanding Graduate honors from Shandong Province and Shandong University.
      I received the <strong>National Scholarship twice as a doctoral student</strong>
      and <strong>once as an undergraduate</strong>. In 2026, Shandong University honored me
      with the <strong>Academic Star Award</strong> and the <strong>Outstanding Graduate
      Research Achievement Award</strong>. I was the sole recipient of each award in my school.
      I also received a first-class academic scholarship in all four years of my
      undergraduate studies and won more than ten national and provincial awards in
      innovation, entrepreneurship, and academic competitions.
    </p>

  </div>

</section>

<!-- Appointments and education -->

<section class="profile-section">

  <h2 class="profile-section-title">🎓 Academic Appointments and Education</h2>

  <div class="timeline">

    <div class="timeline-item profile-hover-card">
      <div class="timeline-date">Jul 2026 – Present</div>
      <div>
        <div class="timeline-main">Northeastern University at Qinhuangdao · School of Computer and Communication Engineering</div>
        <div class="timeline-sub">Associate Professor</div>
      </div>
    </div>

    <div class="timeline-item profile-hover-card">
      <div class="timeline-date">Nov 2024 – Nov 2025</div>
      <div>
        <div class="timeline-main">Nanyang Technological University, Singapore · School of Electrical and Electronic Engineering</div>
        <div class="timeline-sub">
          Visiting Ph.D. Student · Advisors: Prof. Yong Liang Guan
          (Vice President) and Prof. Chau Yuen (IEEE Fellow)
        </div>
      </div>
    </div>

    <div class="timeline-item profile-hover-card">
      <div class="timeline-date">Sep 2021 – Jun 2026</div>
      <div>
        <div class="timeline-main">Shandong University · School of Information Science and Engineering</div>
        <div class="timeline-sub">Ph.D. in Engineering · Advisor: Prof. Ju Liu (Level II Professor) · Co-advisor: Prof. Zheng Dong</div>
      </div>
    </div>

  </div>

</section>

<!-- Research interests -->

<section class="profile-section">

  <h2 class="profile-section-title">🔬 Research Interests</h2>

  <div class="research-tags">

    <span class="research-tag">
      Extremely Large-Scale MIMO (XL-MIMO)
    </span>

    <span class="research-tag">
      Intelligent Metasurfaces (IMS)
    </span>

    <span class="research-tag">
      Integrated Sensing and Communication (ISAC)
    </span>

    <span class="research-tag">
      Near-Field Wireless Communications
    </span>

    <span class="research-tag">
      Beam Training
    </span>

    <span class="research-tag en">
      Deep Unfolding
    </span>

    <span class="research-tag en">
      Deep Reinforcement Learning
    </span>

  </div>

</section>

<!-- Professional service -->

<section class="profile-section">

  <h2 class="profile-section-title">🌐 Professional Service</h2>

  <div class="service-grid">

    <div class="service-card profile-hover-card">
      Member, Inaugural Young Editorial Board of <em>China Communications</em>
    </div>

    <div class="service-card profile-hover-card">
      Member, CSIG Technical Committee on Traffic Video
    </div>

    <div class="service-card profile-hover-card">
      Technical Program Committee Chair, IEEE PIMRC 2026
    </div>

    <div class="service-card profile-hover-card">
      Technical Program Committee Member, IEEE ICC, GLOBECOM, and WCNC
    </div>

    <div class="service-card profile-hover-card" style="grid-column: 1 / -1;">
      <span class="en">
        Journal reviewer for IEEE JSAC, TWC, TCOM, WCM, TIFS, TCCN, TVT,
        T-ITS, IoT-J, WCL, and CL, among others.
      </span>
    </div>

  </div>

</section>

<!-- Selected publications and patents -->

<section class="profile-section">

  <h2 class="profile-section-title">📖 Selected Publications and Patents</h2>

  <div class="pub-note profile-hover-card">
    For the full list of papers, see my
    <a
      href="{{ '/Publications/' | relative_url }}"
      style="
        color: var(--global-theme-color, #b509ac);
        font-weight: 700;
        text-decoration: underline;
        text-underline-offset: 4px;
      ">
      Publications
    </a>
    page.
  </div>

  <h3 style="margin-top: 28px;">Journal Articles</h3>

  <div class="pub-item profile-hover-card">
    <div class="pub-text en">
      <span class="pub-index">[1]</span>
      <strong>Qian Zhang</strong>, Yufei Zhao, Jiancheng An, Zheng Dong, Yong Liang Guan, Ju Liu, and Chau Yuen,
      “Hierarchical Sub-Array Beam Training for Flexible Intelligent Metasurface-Enabled Hybrid Near-Far-Field Multiuser Communications,”
      <strong><em>IEEE Journal on Selected Areas in Communications</em></strong>,
      2026.
    </div>
    <div style="margin-top: 6px;">
      <strong>SCI, JCR Q1, IF = 16.8</strong>
    </div>
  </div>

  <div class="pub-item profile-hover-card">
    <div class="pub-text en">
      <span class="pub-index">[2]</span>
      <strong>Qian Zhang</strong>, Zheng Dong, Yufei Zhao, Yao Ge,
      Yong Liang Guan, Ju Liu, and Chau Yuen,
      “Multi-resolution codebook design and multiuser interference management
      for discrete XL-RIS-aided near-field MIMO systems,”
      <strong><em>IEEE Transactions on Wireless Communications</em></strong>,
      vol. 25, pp. 2826–2842, 2026.
    </div>
    <div style="margin-top: 6px;">
      <strong>SCI, JCR Q1, IF = 10.7, 🏆 ESI Highly Cited Paper</strong>
    </div>
  </div>

  <div class="pub-item profile-hover-card">
    <div class="pub-text en">
      <span class="pub-index">[3]</span>
      <strong>Qian Zhang</strong>, Ju Liu, Haoge Tang, Zheng Dong,
      and Yonghui Li,
      “Practical RIS-aided multiuser communications with imperfect CSI:
      Practical model, amplitude feedback, and beamforming optimization,”
      <strong><em>IEEE Transactions on Wireless Communications</em></strong>,
      vol. 23, no. 10, pp. 15245–15260, Oct. 2024.
    </div>
    <div style="margin-top: 6px;">
      <strong>SCI, JCR Q1, IF = 10.7</strong>
    </div>
  </div>

  <div class="pub-item profile-hover-card">
    <div class="pub-text en">
      <span class="pub-index">[4]</span>
      <strong>Qian Zhang</strong>, Ju Liu, Yao Ge, Yufei Zhao,
      Wali Ullah Khan, Zheng Dong, Yong Liang Guan, Chau Yuen,
      “Two-stage coded-sliding beam training and QoS-constrained sum-rate maximization
      for SIM-assisted wireless communications,”
      <strong><em>IEEE Transactions on Wireless Communications</em></strong>,
      vol. 25, pp. 12162–12179, 2026.
    </div>
    <div style="margin-top: 6px;">
      <strong>SCI, JCR Q1, IF = 10.7</strong>
    </div>
  </div>

  <div class="pub-item profile-hover-card">
    <div class="pub-text en">
      <span class="pub-index">[5]</span>
      <strong>Qian Zhang</strong>, Ju Liu, Zhichao Gao, Ziyu Li,
      Zhiying Peng, Zheng Dong, and Hongji Xu,
      “Robust beamforming design for RIS-aided NOMA secure networks
      with transceiver hardware impairments,”
      <strong><em>IEEE Transactions on Communications</em></strong>,
      vol. 71, no. 6, pp. 3637–3649, June 2023.
    </div>
    <div style="margin-top: 6px;">
      <strong>SCI, JCR Q1, IF = 8.3</strong>
    </div>
  </div>

  <div class="pub-item profile-hover-card">
    <div class="pub-text en">
      <span class="pub-index">[6]</span>
      <strong>Qian Zhang</strong>, Mingjie Shao, Tong Zhang, Gaojie Chen,
      Ju Liu and Pak Chung Ching,
      “An efficient sum-rate maximization algorithm for fluid antenna-assisted ISAC system,”
      <strong><em>IEEE Communications Letters</em></strong>,
      vol. 29, no. 1, pp. 200–204, Jan. 2025.
    </div>
    <div style="margin-top: 6px;">
      <strong>
        SCI, JCR Q2, IF = 4.5, 🏆 ESI Highly Cited Paper,
        One of the Year’s Two Most Popular Articles
      </strong>
    </div>
  </div>

  <h3 style="margin-top: 34px;">Patents and Patent Applications</h3>

  <div class="patent-list">

    <div class="patent-item profile-hover-card">
      <strong>[1]</strong>
      Fuhui Sun, Qian Zhang, Xiaoyan Wang, Mingjie Shao, and Ju Liu,
      “Method and apparatus for sum-rate optimization in RIS-assisted MIMO systems.”
      Granted Chinese invention patent, <span class="en">CN117176214B</span>.
    </div>

    <div class="patent-item profile-hover-card">
      <strong>[2]</strong>
      Ju Liu, Xuejun Cheng, Qian Zhang, Guanghui Luo, and Yuhui Jiao,
      “Beamforming method for RSMA systems assisted by practical intelligent metasurfaces.”
      Published Chinese invention patent application, <span class="en">CN120110450A</span>.
    </div>

    <div class="patent-item profile-hover-card">
      <strong>[3]</strong>
      Ju Liu, Xuejun Cheng, Guanghui Luo, Qian Zhang, and Zheng Dong,
      “Beamforming method for NOMA systems assisted by beyond-diagonal intelligent metasurfaces.”
      Published Chinese invention patent application, <span class="en">CN119051703A</span>.
    </div>

    <div class="patent-item profile-hover-card">
      <strong>[4]</strong>
      Ju Liu, Zhiying Peng, Xiangcheng Wang, Qian Zhang, Zhichao Gao, and Ziyu Li,
      “Joint task offloading and resource allocation in multi-server MEC-D2D systems.”
      Granted Chinese invention patent, <span class="en">CN116456497B</span>.
    </div>

  </div>

</section>

<!-- Honors and awards -->

<section class="profile-section">

  <h2 class="profile-section-title">🏆 Honors and Awards</h2>

  <div class="award-grid">

    <div class="award-item profile-hover-card">
      <strong>Recommended for Graduate Admission Without an Entrance Examination (2020)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>National Scholarship for Undergraduates (2020, ranked first in the school)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>National Encouragement Scholarship (2018 and 2019)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>National Scholarship for Doctoral Students (2024 and 2025)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>Outstanding Graduate of Shandong Province (2021)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>Outstanding Graduate of Shandong University (2026)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>Academic Star Award, Shandong University (2026, sole recipient in the school)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>Outstanding Graduate Research Achievement Award, Shandong University (2026, sole recipient in the school)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>Award for Excellence in the Doctoral Midterm Assessment (ranked first)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>First-Class Undergraduate Academic Scholarship (only student in the major to receive it all four years)</strong>
    </div>

    <div class="award-item profile-hover-card">
      <strong>Scholarship for Outstanding Incoming Doctoral Students and First-Class Entrance Scholarship</strong>
    </div>

  </div>

</section>

<!-- Prospective students and collaboration -->

<section class="profile-section">

  <h2 class="profile-section-title">🤝 Prospective Students and Collaboration</h2>

  <div class="coop-box profile-text profile-hover-card">

    <p>
      I have longstanding research collaborations with colleagues at Nanyang Technological
      University in Singapore, Shandong University, the University of Electronic Science
      and Technology of China, Northwestern Polytechnical University, and Nanjing University
      of Science and Technology, among others.
    </p>

    <p>
      I welcome inquiries from <strong>undergraduates and prospective master’s students</strong>
      interested in wireless communications, intelligent metasurfaces, integrated sensing
      and communication, or AI for wireless network optimization.
    </p>

    <p>
      You can reach me at
      <a href="mailto:zhangqian@neuq.edu.cn">zhangqian@neuq.edu.cn</a> or
      <a href="mailto:zq869054246@163.com">zq869054246@163.com</a>.
    </p>

  </div>

</section>

<!-- Site statistics -->

<style>
  #site-visit-counter {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px 24px;
    font-size: 14px;
    line-height: 1.8;
  }

  #site-visit-counter .visit-counter-item {
    white-space: nowrap;
  }

  #site-visit-counter .visit-counter-number {
    font-weight: 400;
    font-variant-numeric: tabular-nums;
  }
</style>

<div id="site-visit-counter" class="visit-counter" aria-live="polite">

  <span id="visit-pv-item" class="visit-counter-item">
    👁️ <span id="visit-pv-label">Page views</span>:
    <span id="visit-pv-total" class="visit-counter-number">Loading…</span>
  </span>

  <span id="visit-uv-item" class="visit-counter-item">
    👤 <span id="visit-uv-label">Visitors</span>:
    <span id="visit-uv-total" class="visit-counter-number">Loading…</span>
  </span>

</div>

<!-- Keep the raw counter values separate from the displayed totals. -->
<div id="busuanzi-raw-values" hidden aria-hidden="true">
  <span id="busuanzi_value_site_pv"></span>
  <span id="busuanzi_value_site_uv"></span>
</div>

<script>
(function () {
  /*
   * Historical totals before the switch to the current counter.
   * Add these fixed values once to each new reading.
   */
  const OLD_PV = 1425;
  const OLD_UV = 420;

  /*
   * Both baselines are zero because the historical totals exclude
   * all readings from the current service.
   */
  const NEW_PV_BASELINE = 0;
  const NEW_UV_BASELINE = 0;

  /* Counter logic */

  const byId = function (id) {
    return document.getElementById(id);
  };

  const isCount = function (value) {
    return Number.isSafeInteger(value) && value >= 0;
  };

  let timedOut = false;
  let timeoutId;

  function renderMetric(key, oldCount, baseline) {
    const hasHistory = isCount(oldCount);
    const isPV = key === "pv";

    const output = byId("visit-" + key + "-total");
    const item = byId("visit-" + key + "-item");

    byId("visit-" + key + "-label").textContent = isPV
      ? "Page views"
      : (hasHistory ? "Visitors" : "Unique visitors");

    item.title = hasHistory
      ? (
          isPV
            ? "Includes historical page views and new views since the switch."
            : "Visitors counted by both services may appear twice in this total."
        )
      : "Only data from the current service is shown.";

    if (
      (oldCount !== null && !hasHistory) ||
      (hasHistory && !isCount(baseline))
    ) {
      output.textContent = "Configuration error";
      item.title =
        "Use a nonnegative integer or null for the historical count and a nonnegative integer for the baseline.";
      return true;
    }

    const text = byId("busuanzi_value_site_" + key)
      .textContent
      .trim()
      .replace(/,/g, "");

    if (!/^\d+$/.test(text)) {
      output.textContent = timedOut ? "Unavailable" : "Loading…";
      return false;
    }

    const rawCount = Number(text);

    if (
      !isCount(rawCount) ||
      (hasHistory && rawCount < baseline)
    ) {
      output.textContent = "Check count";
      item.title =
        "The reported count is invalid or below the baseline.";
      return true;
    }

    /*
     * Recalculate from the raw reading so repeated updates never double-count history.
     */
    const total = hasHistory
      ? oldCount + (rawCount - baseline)
      : rawCount;

    if (!isCount(total)) {
      output.textContent = "Check count";
      item.title = "The total is outside the valid range. Check the counter settings.";
      return true;
    }

    output.textContent = total.toLocaleString("en-US");
    return true;
  }

  function updateDisplay() {
    const pvReady = renderMetric(
      "pv",
      OLD_PV,
      NEW_PV_BASELINE
    );

    const uvReady = renderMetric(
      "uv",
      OLD_UV,
      NEW_UV_BASELINE
    );

    if (pvReady && uvReady) {
      window.clearTimeout(timeoutId);
    }
  }

  /*
   * Watch only the hidden counters to prevent feedback loops.
   * Keep listening after a timeout so late data can restore the totals.
   */
  const observer = new MutationObserver(updateDisplay);

  observer.observe(byId("busuanzi-raw-values"), {
    childList: true,
    subtree: true,
    characterData: true
  });

  timeoutId = window.setTimeout(function () {
    timedOut = true;
    updateDisplay();
  }, 15000);

  updateDisplay();
})();
</script>

<!-- Include the counter script only once per page. -->
<script
  async
  src="https://busuanzi.ibruce.info/busuanzi/2.3/busuanzi.pure.mini.js"
></script>

</div>
