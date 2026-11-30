---
layout: page
page_id: research_news
lang: en-us
title: "Research News 🎉"
permalink: /research-news/
nav: false

# Types: paper = paper acceptance, project = project approval,
#        esi = ESI Highly Cited Paper recognition.
news_items:
  - date: "2026-11-20"
    type: paper
    title: "Hierarchical sub-array beam training for flexible intelligent metasurface-enabled hybrid near-far-field multiuser communications"
    venue: "IEEE Journal on Selected Areas in Communications"
    intro: "Near-field users need beams focused at specific locations, whereas far-field users need beams directed toward the appropriate angles. This paper develops a hierarchical sub-array beam training method for flexible intelligent metasurfaces serving both groups. The method combines geometry-aided phase compensation, sliding sampling, and adaptive switching between near- and far-field training to identify suitable beams for each user."
    ieee: "https://ieeexplore.ieee.org/document/11816103"
    arxiv: "https://arxiv.org/abs/2611.28539"

  - date: "2026-11-16"
    type: project
    title: "A Campus Delivery Robot Using Active Vision and Reinforcement Learning"
    venue: "Undergraduate Innovation and Entrepreneurship Training Program"
    intro: "How can a delivery robot decide where to look and how to move using what it sees? This student project explores that question in the context of campus deliveries. The team is combining active vision with reinforcement learning to connect visual observations with navigation decisions."
    members: "Luhan Wang, Yenan Zhang, Senbo Li, and Haoming Tan"

  - date: "2026-11-16"
    type: esi
    title: "Multi-Resolution Codebook Design and Multiuser Interference Management for Discrete XL-RIS-Aided Near-Field MIMO Systems"
    venue: "ESI Highly Cited Paper (top 1%)"
    occurrence: "third"
    journal: "IEEE Transactions on Wireless Communications"
    intro: "This paper studies near-field multiuser MIMO communication aided by an extremely large reconfigurable intelligent surface with discrete phase shifts. It addresses two related design questions: how a multi-resolution codebook can guide the search for near-field beams, and how to manage interference when several users are served simultaneously."

  - date: "2026-11-15"
    type: esi
    title: "An Efficient Sum-Rate Maximization Algorithm for Fluid Antenna-Assisted ISAC System"
    venue: "ESI Highly Cited Paper (top 1%)"
    occurrence: "fourth"
    journal: "IEEE Communications Letters"
    intro: "This paper investigates sum-rate maximization in a fluid antenna-assisted integrated sensing and communication system. The proposed algorithm exploits adjustable antenna positions to improve the communication sum rate while meeting sensing requirements."

  - date: "2026-11-10"
    type: paper
    title: "Joint beamforming and antenna position optimization for fluid antenna-aided ISAC systems"
    venue: "China Communications"
    intro: "Moving a fluid antenna changes the spatial response of the wireless channel and therefore affects beamforming. This paper studies the joint design of beamforming and antenna positions in an integrated sensing and communication system. It examines how antenna placement can help meet both communication and sensing requirements."

  - date: "2026-10-03"
    type: paper
    title: "Enhanced information security via wave-field selectivity and structured wavefront manipulation"
    venue: "IEEE Transactions on Wireless Communications"
    intro: "This paper investigates how the spatial distribution of a wireless field can enhance information security. It studies how wave-field selectivity and structured wavefront manipulation can shape reception at different locations to support secure transmission."

  - date: "2026-09-28"
    type: paper
    title: "RIS-assisted multiuser NOMA networks with imperfect CSI under transceiver hardware impairments"
    venue: "IEEE Internet of Things Journal"
    intro: "Channel estimation errors and transceiver hardware impairments can occur together in practical wireless networks. This paper studies their combined effects in a multiuser non-orthogonal multiple access network assisted by a reconfigurable intelligent surface."

  - date: "2026-09-23"
    type: esi
    title: "Multi-Resolution Codebook Design and Multiuser Interference Management for Discrete XL-RIS-Aided Near-Field MIMO Systems"
    venue: "ESI Highly Cited Paper (top 1%)"
    occurrence: "second"
    journal: "IEEE Transactions on Wireless Communications"
    intro: "This paper investigates near-field beam search and multiuser interference management in MIMO systems aided by an extremely large reconfigurable intelligent surface with discrete phase shifts."

  - date: "2026-09-23"
    type: esi
    title: "An Efficient Sum-Rate Maximization Algorithm for Fluid Antenna-Assisted ISAC System"
    venue: "ESI Highly Cited Paper (top 1%)"
    occurrence: "third"
    journal: "IEEE Communications Letters"
    intro: "This work studies how to exploit adjustable antenna positions to maximize the communication sum rate in a fluid antenna-assisted integrated sensing and communication system while accounting for sensing requirements."
---

<style>
  :root {
    --rn-font: "Microsoft YaHei", "微软雅黑", "Microsoft YaHei UI",
               "PingFang SC", "Noto Sans CJK SC", sans-serif;
    --rn-ink: #202124;
    --rn-secondary: #56585d;
  }

  html[data-theme="dark"] {
    --rn-ink: #eeeeef;
    --rn-secondary: #c0c0c5;
  }

  /* Typography on the English news page */
  body:has(#research-news),
  body:has(#research-news) .navbar-brand,
  body:has(#research-news) .navbar .nav-link,
  body:has(#research-news) footer {
    font-family: var(--rn-font);
  }

  body:has(#research-news) .post-header .post-title {
    margin-bottom: 0.5rem;
    color: var(--rn-ink);
    font: 600 24px/1.5 var(--rn-font);
    letter-spacing: normal;
  }

  .research-news {
    --rn-bg: var(--global-bg-color, #fff);
    --rn-line: var(--global-divider-color, #e7e7ea);
    --rn-accent: var(--global-theme-color, #aa258c);
    --rn-hover: var(--rn-bg);

    margin: 1.5rem 0 3rem;
    color: var(--rn-ink);
    font: 400 14px/1.65 var(--rn-font);
    text-align: left;
  }

  @supports (color: color-mix(in srgb, black, white)) {
    .research-news {
      --rn-hover: color-mix(in srgb, var(--rn-accent) 3%, var(--rn-bg));
    }
  }

  .research-news *,
  .research-news *::before,
  .research-news *::after {
    box-sizing: border-box;
  }

  /* Month headings */
  .research-news .news-month {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 28px 0 5px;
    color: var(--rn-ink);
    font: 600 16px/1.5 var(--rn-font);
  }

  .research-news .news-month:first-child {
    margin-top: 0;
  }

  .news-month::before {
    content: "";
    flex: 0 0 3px;
    height: 14px;
    border-radius: 2px;
    background: var(--rn-accent);
  }

  .news-month::after {
    content: "";
    flex: 1;
    height: 1px;
    background: var(--rn-line);
  }

  /* Each row contains the date, announcement, and expand button. */
  .research-news .news-row {
    appearance: none;
    display: grid;
    grid-template-columns: 46px minmax(0, 1fr) 24px;
    align-items: center;
    column-gap: 17px;
    width: 100%;
    margin: 0;
    padding: 16px 8px;
    border: 0;
    border-bottom: 1px solid var(--rn-line);
    border-radius: 0;
    background: var(--rn-bg);
    color: var(--rn-ink);
    font: inherit;
    text-align: left;
    cursor: pointer;
    transition: transform 160ms ease, background-color 160ms ease;
  }

  .news-date {
    display: grid;
    justify-items: center;
    align-content: center;
    gap: 3px;
    padding: 2px 10px 2px 0;
    border-right: 1px solid var(--rn-line);
    white-space: nowrap;
  }

  .news-day {
    color: var(--rn-accent);
    font: 400 19px/1.1 var(--rn-font);
    font-variant-numeric: tabular-nums;
  }

  .news-short-month {
    color: var(--rn-secondary);
    font: 400 12px/1.3 var(--rn-font);
  }

  .news-copy {
    display: grid;
    min-width: 0;
    gap: 5px;
  }

  .research-news .news-title {
    display: block;
    margin: 0;
    color: var(--rn-ink);
    font: 600 16px/1.55 var(--rn-font);
    letter-spacing: normal;
    text-align: left;
    overflow-wrap: break-word;
  }

  .research-news .news-result {
    display: block;
    margin: 0;
    color: var(--rn-secondary);
    font: 400 14px/1.6 var(--rn-font);
    text-align: left;
    overflow-wrap: break-word;
  }

  .research-news .news-key {
    display: inline;
    color: var(--rn-ink);
    font-family: inherit;
    font-size: inherit;
    font-weight: 600;
  }

  .news-count {
    white-space: nowrap;
  }

  .news-plus {
    justify-self: end;
    display: grid;
    place-items: center;
    width: 22px;
    height: 22px;
    border: 1px solid var(--rn-line);
    border-radius: 50%;
    color: var(--rn-accent);
    font: 400 14px/1 var(--rn-font);
  }

  @media (hover: hover) {
    .research-news .news-row:hover {
      transform: translateY(-2px);
      border-radius: 5px;
      background: var(--rn-hover);
    }

    .news-row:hover .news-plus {
      border-color: var(--rn-accent);
    }
  }

  .research-news .news-row:active {
    transform: scale(0.997);
  }

  .research-news :focus-visible {
    outline: 2px solid var(--rn-accent);
    outline-offset: 2px;
  }

  /* Announcement details */
  .research-news .news-dialog {
    position: fixed;
    inset: 0;
    width: min(600px, calc(100% - 32px));
    height: fit-content;
    max-height: 85vh;
    max-height: 85dvh;
    margin: auto;
    padding: 0;
    overflow-y: auto;
    overscroll-behavior: contain;
    border: 1px solid var(--rn-line);
    border-radius: 12px;
    background: var(--rn-bg);
    color: var(--rn-ink);
    font: 400 14px/1.85 var(--rn-font);
    text-align: left;
    box-shadow: 0 16px 50px rgba(0, 0, 0, 0.18);
  }

  .news-dialog::backdrop {
    background: rgba(20, 20, 24, 0.42);
  }

  .news-dialog[open] {
    animation: news-dialog-in 180ms ease-out;
  }

  @keyframes news-dialog-in {
    from { opacity: 0; transform: translateY(10px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .news-panel {
    padding: clamp(20px, 4vw, 30px);
  }

  .news-panel-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    margin-bottom: 15px;
    color: var(--rn-secondary);
    font: 400 13px/1.6 var(--rn-font);
  }

  .news-panel-top form {
    margin: 0;
  }

  .news-close {
    padding: 3px 11px;
    border: 1px solid var(--rn-line);
    border-radius: 5px;
    background: transparent;
    color: var(--rn-ink);
    font: inherit;
    cursor: pointer;
  }

  .news-close:hover {
    border-color: var(--rn-accent);
    color: var(--rn-accent);
  }

  .research-news .news-panel-title {
    margin: 0 0 9px;
    color: var(--rn-ink);
    font: 600 18px/1.55 var(--rn-font);
    letter-spacing: normal;
    text-align: left;
    overflow-wrap: break-word;
  }

  .research-news .news-panel .news-result {
    margin-bottom: 14px;
    padding-bottom: 13px;
    border-bottom: 1px solid var(--rn-line);
  }

  .research-news .news-panel-text {
    margin: 10px 0 0;
    color: var(--rn-ink);
    font: 400 14px/1.85 var(--rn-font);
    text-align: left;
  }

  .news-links {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
    margin-top: 15px;
  }

  .news-links a {
    color: var(--rn-accent);
    font-family: var(--rn-font);
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  @media (max-width: 600px) {
    body:has(#research-news) .post-header .post-title {
      font-size: 22px;
    }

    .research-news .news-row {
      grid-template-columns: 33px minmax(0, 1fr) 20px;
      column-gap: 10px;
      padding: 14px 2px;
    }

    .news-date {
      padding-right: 6px;
    }

    .news-day {
      font-size: 17px;
    }

    .research-news .news-title {
      font-size: 15px;
    }

    .news-plus {
      width: 19px;
      height: 19px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .research-news .news-row,
    .research-news .news-row:hover,
    .research-news .news-row:active,
    .news-dialog[open] {
      transition: none;
      animation: none;
      transform: none;
    }
  }
</style>

<div class="research-news" id="research-news" lang="en-US">
  {% assign date_groups = page.news_items
    | group_by_exp: "item", "item.date | date: '%Y-%m-%d'"
    | sort: "name"
    | reverse %}

  {% assign previous_month = "" %}
  {% assign item_number = 0 %}

  {% for date_group in date_groups %}
    {% assign news_date = date_group.name %}
    {% assign month_key = news_date | date: "%Y-%m" %}
    {% assign full_date = news_date | date: "%B %-d, %Y" %}

    {% if month_key != previous_month %}
      <h2 class="news-month">{{ news_date | date: "%B %Y" }}</h2>
      {% assign previous_month = month_key %}
    {% endif %}

    {% for item in date_group.items %}
      {% assign item_number = item_number | plus: 1 %}
      {% assign dialog_id = "research-news-detail-" | append: item_number %}

      {% capture outcome %}
        {% case item.type %}
          {% when "project" %}
            Approved under the <strong class="news-key">{{ item.venue | escape }}</strong>.
          {% when "esi" %}
            Named an <strong class="news-key">{{ item.venue | escape }}</strong>
            for the <strong class="news-key news-count">{{ item.occurrence | escape }} time</strong>.
          {% else %}
            Accepted by <strong class="news-key">{{ item.venue | escape }}</strong>.
        {% endcase %}
      {% endcapture %}

      <button class="news-row"
              type="button"
              aria-haspopup="dialog"
              aria-controls="{{ dialog_id }}">
        <time class="news-date"
              datetime="{{ news_date }}"
              aria-label="{{ full_date }}">
          <span class="news-day">{{ news_date | date: "%-d" }}</span>
          <span class="news-short-month">{{ news_date | date: "%b" }}</span>
        </time>

        <span class="news-copy">
          <strong class="news-title">{{ item.title | escape }}</strong>
          <span class="news-result">{{ outcome | strip }}</span>
        </span>

        <span class="news-plus" aria-hidden="true">+</span>
      </button>

      <dialog class="news-dialog"
              id="{{ dialog_id }}"
              aria-labelledby="{{ dialog_id }}-title">
        <div class="news-panel">
          <div class="news-panel-top">
            <time datetime="{{ news_date }}">{{ full_date }}</time>
            <form method="dialog">
              <button class="news-close" type="submit" autofocus>Close</button>
            </form>
          </div>

          <h3 class="news-panel-title" id="{{ dialog_id }}-title">
            {{ item.title | escape }}
          </h3>

          <p class="news-result">{{ outcome | strip }}</p>

          {% if item.journal %}
            <p class="news-panel-text">
              Published in <strong class="news-key">{{ item.journal | escape }}</strong>.
            </p>
          {% endif %}

          {% if item.intro %}
            <p class="news-panel-text">{{ item.intro | escape }}</p>
          {% endif %}

          {% if item.members %}
            <p class="news-panel-text">
              Congratulations to {{ item.members | escape }}!
            </p>
          {% endif %}

          {% if item.ieee or item.arxiv %}
            <div class="news-links">
              {% if item.ieee %}
                <a href="{{ item.ieee | escape }}"
                   target="_blank" rel="noopener noreferrer">IEEE Xplore</a>
              {% endif %}
              {% if item.arxiv %}
                <a href="{{ item.arxiv | escape }}"
                   target="_blank" rel="noopener noreferrer">arXiv preprint</a>
              {% endif %}
            </div>
          {% endif %}
        </div>
      </dialog>
    {% endfor %}
  {% endfor %}
</div>

<script>
  (() => {
    const newsPage = document.getElementById("research-news");

    newsPage.querySelectorAll(".news-row").forEach((row) => {
      const dialog = document.getElementById(row.getAttribute("aria-controls"));

      row.addEventListener("click", () => {
        if (!dialog.open) dialog.showModal();
      });

      dialog.addEventListener("click", (event) => {
        if (event.target === dialog) dialog.close();
      });

      dialog.addEventListener("close", () => {
        row.focus({ preventScroll: true });
      });
    });
  })();
</script>
