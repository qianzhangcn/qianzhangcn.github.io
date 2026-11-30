---
layout: page
page_id: research_news
title: 最新消息（News）🎉
permalink: /research-news/
nav: false

# paper = 论文录用，project = 项目获批，esi = ESI 高被引论文
news_items:
  - date: "2026-11-20"
    type: paper
    title: "Hierarchical sub-array beam training for flexible intelligent metasurface-enabled hybrid near-far-field multiuser communications"
    venue: "IEEE Journal on Selected Areas in Communications"
    intro: "在混合近远场多用户通信中，近场用户需要波束聚焦，远场用户则主要依赖波束指向。本工作面向柔性智能超表面辅助的通信系统，提出分层子阵列波束训练方法，结合阵列几何相位补偿、滑动采样与近远场自适应切换，为处于不同传播区域的用户搜索合适的波束。"
    ieee: "https://ieeexplore.ieee.org/document/11816103"
    arxiv: "https://arxiv.org/abs/2611.28539"

  - date: "2026-11-16"
    type: project
    title: "面向校园配送的主动视觉与强化学习小车系统"
    venue: "大学生创新创业训练计划项目"
    intro: "本项目面向校园配送场景，研究配送小车如何主动观察周围环境，并根据视觉信息选择行驶动作。项目将主动视觉与强化学习相结合，探索从环境感知到自主行驶决策的实现方法。"
    members: "王鹿涵、张烨楠、李森波、谭皓明"

  - date: "2026-11-16"
    type: esi
    title: "Multi-Resolution Codebook Design and Multiuser Interference Management for Discrete XL-RIS-Aided Near-Field MIMO Systems"
    venue: "ESI 全球前 1% 高被引论文"
    times: 3
    journal: "IEEE Transactions on Wireless Communications"
    intro: "本工作研究离散超大规模可重构智能表面辅助的近场多用户 MIMO 通信。论文围绕两个相关问题展开：如何利用多分辨率码本在近场空间中搜索合适的波束，以及如何在多个用户同时通信时管理用户间干扰。"
    ieee: "https://ieeexplore.ieee.org/abstract/document/11139112"
    arxiv: "https://arxiv.org/abs/2508.18582"

  - date: "2026-11-15"
    type: esi
    title: "An Efficient Sum-Rate Maximization Algorithm for Fluid Antenna-Assisted ISAC System"
    venue: "ESI 全球前 1% 高被引论文"
    times: 4
    journal: "IEEE Communications Letters"
    intro: "本工作研究流体天线辅助通感一体化系统中的通信和速率最大化问题。论文利用流体天线位置可调的特点，设计高效的优化算法，在兼顾感知需求的同时提升通信和速率。"
    ieee: "https://ieeexplore.ieee.org/abstract/document/10772590"
    arxiv: "https://arxiv.org/pdf/2405.06516"

  - date: "2026-11-10"
    type: paper
    title: "Joint beamforming and antenna position optimization for fluid antenna-aided ISAC systems"
    venue: "China Communications"
    intro: "流体天线的位置变化会改变无线信道的空间响应，进而影响波束成形的效果。本工作研究流体天线辅助通感一体化系统中的波束成形与天线位置联合优化，探索如何利用天线位置这一空间自由度协调通信与感知需求。"

  - date: "2026-10-03"
    type: paper
    title: "Enhanced information security via wave-field selectivity and structured wavefront manipulation"
    venue: "IEEE Transactions on Wireless Communications"
    intro: "本工作从无线电波的空间分布出发，研究波场选择性与结构化波前调控在安全传输中的作用。论文关注如何通过波前设计改变不同空间位置的信号接收条件，进而增强无线信息传输的安全性。"
    ieee: "https://ieeexplore.ieee.org/abstract/document/11723250"
    arxiv: "https://arxiv.org/abs/2512.19702"

  - date: "2026-09-28"
    type: paper
    title: "RIS-assisted multiuser NOMA networks with imperfect CSI under transceiver hardware impairments"
    venue: "IEEE Internet of Things Journal"
    intro: "在实际无线网络中，信道状态信息的估计误差与收发机硬件损伤可能同时存在。本工作面向可重构智能表面辅助的多用户非正交多址接入网络，研究上述两类非理想因素共同作用下的多用户通信问题。"
    ieee: "https://ieeexplore.ieee.org/document/11720371"
    arxiv: "https://arxiv.org/abs/2609.34129"
---

<style>
  .research-news {
    --news-accent: var(--global-theme-color, #a32187);
    --news-bg: var(--global-bg-color, #ffffff);
    --news-text: var(--global-text-color, #29262d);
    --news-secondary: var(--global-text-color, #49444c);
    --news-line: var(--global-divider-color, #e5e1e7);
    --news-hover: var(--news-bg);
    --news-font: -apple-system, BlinkMacSystemFont, "Segoe UI",
                 "PingFang SC", "Microsoft YaHei", sans-serif;

    margin: 1.6rem 0 3.5rem;
    color: var(--news-text);
    font-family: var(--news-font);
    font-weight: 400;
    text-align: left;
  }

  @supports (color: color-mix(in srgb, black, white)) {
    .research-news {
      --news-secondary: color-mix(in srgb, var(--news-text) 75%, var(--news-bg));
      --news-hover: color-mix(in srgb, var(--news-accent) 3%, var(--news-bg));
    }
  }

  .research-news *,
  .research-news *::before,
  .research-news *::after {
    box-sizing: border-box;
  }

  /* 月份标题 */
  .research-news .news-month {
    display: flex;
    align-items: center;
    gap: 0.85rem;
    margin: 2.1rem 0 0.4rem;
    color: var(--news-text);
    font: 500 1.18rem/1.5 var(--news-font);
  }

  .research-news .news-month:first-child {
    margin-top: 0;
  }

  .news-month::before {
    content: "";
    width: 3px;
    height: 1em;
    border-radius: 3px;
    background: var(--news-accent);
  }

  .news-month::after {
    content: "";
    flex: 1;
    height: 1px;
    background: var(--news-line);
  }

  /* 每条消息的三列：日期 / 标题与结果 / 展开按钮 */
  .research-news .news-row {
    appearance: none;
    display: grid;
    grid-template-columns: 4.6rem minmax(0, 1fr) 1.75rem;
    align-items: start;
    column-gap: 1.1rem;
    width: 100%;
    margin: 0;
    padding: 1.05rem 0.8rem;
    border: 0;
    border-bottom: 1px solid var(--news-line);
    border-radius: 0;
    background: var(--news-bg);
    color: var(--news-text);
    font: 400 1rem/1.5 var(--news-font);
    text-align: left;
    cursor: pointer;
    transition: background-color 160ms ease, transform 160ms ease,
                box-shadow 160ms ease;
  }

  .news-date {
    padding-top: 0.12rem;
    color: var(--news-secondary);
    font-size: 0.94rem;
    font-weight: 500;
    line-height: 1.55;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
  }

  .news-copy {
    display: grid;
    min-width: 0;
    gap: 0.28rem;
  }

  .news-title,
  .news-outcome {
    display: block;
    margin: 0;
    text-align: left;
    overflow-wrap: break-word;
  }

  .news-title {
    color: var(--news-text);
    font-size: 1.04rem;
    font-weight: 500;
    line-height: 1.52;
  }

  .news-outcome {
    color: var(--news-secondary);
    font-size: 0.95rem;
    font-weight: 400;
    line-height: 1.55;
  }

  .news-plus {
    align-self: center;
    justify-self: end;
    display: grid;
    place-items: center;
    width: 1.6rem;
    height: 1.6rem;
    border: 1px solid var(--news-line);
    border-radius: 50%;
    color: var(--news-accent);
    font: 400 1rem/1 var(--news-font);
  }

  @media (hover: hover) {
    .research-news .news-row:hover {
      position: relative;
      z-index: 1;
      transform: translateY(-2px);
      border-radius: 7px;
      background: var(--news-hover);
      box-shadow: 0 4px 12px rgba(45, 28, 42, 0.07);
    }

    .news-row:hover .news-plus {
      border-color: var(--news-accent);
    }
  }

  .research-news .news-row:active {
    transform: scale(0.995);
    background: var(--news-hover);
  }

  .research-news :focus-visible {
    outline: 2px solid var(--news-accent);
    outline-offset: 2px;
  }

  /* 消息详情 */
  .research-news .news-dialog {
    position: fixed;
    inset: 0;
    width: min(40rem, calc(100% - 2rem));
    max-height: 85vh;
    max-height: 85dvh;
    margin: auto;
    padding: 0;
    overflow-y: auto;
    overscroll-behavior: contain;
    border: 1px solid var(--news-line);
    border-radius: 14px;
    background: var(--news-bg);
    color: var(--news-text);
    font: 400 1rem/1.7 var(--news-font);
    text-align: left;
    box-shadow: 0 18px 64px rgba(0, 0, 0, 0.22);
  }

  .news-dialog::backdrop {
    background: rgba(20, 17, 23, 0.45);
  }

  .news-dialog[open] {
    animation: research-news-open 200ms ease-out;
  }

  @keyframes research-news-open {
    from { opacity: 0; transform: translateY(12px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .news-panel {
    padding: clamp(1.2rem, 4vw, 2rem);
  }

  .news-panel-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin-bottom: 1rem;
    color: var(--news-secondary);
    font-size: 0.92rem;
  }

  .news-panel-top form {
    margin: 0;
  }

  .news-close {
    padding: 0.25rem 0.75rem;
    border: 1px solid var(--news-line);
    border-radius: 6px;
    background: transparent;
    color: var(--news-text);
    font: inherit;
    cursor: pointer;
  }

  .news-close:hover {
    border-color: var(--news-accent);
    color: var(--news-accent);
  }

  .research-news .news-panel-title {
    margin: 0 0 0.5rem;
    color: var(--news-text);
    font: 500 clamp(1.2rem, 3vw, 1.45rem)/1.5 var(--news-font);
    text-align: left;
    overflow-wrap: break-word;
  }

  .research-news .news-panel-result {
    margin: 0 0 1rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--news-line);
    color: var(--news-secondary);
    font-weight: 400;
    text-align: left;
  }

  .research-news .news-panel-text {
    margin: 0.75rem 0 0;
    color: var(--news-text);
    font-weight: 400;
    line-height: 1.85;
    text-align: left;
  }

  .news-links {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-top: 1rem;
  }

  .news-links a {
    color: var(--news-accent);
    text-decoration: underline;
    text-underline-offset: 0.2em;
  }

  /* 小屏幕把日期放在标题上方，给长英文题目留足宽度 */
  @media (max-width: 600px) {
    .research-news .news-row {
      grid-template-columns: minmax(0, 1fr) 1.5rem;
      column-gap: 0.75rem;
      row-gap: 0.3rem;
      padding: 0.9rem 0.25rem;
    }

    .news-date {
      grid-column: 1;
      grid-row: 1;
      padding: 0;
      font-size: 0.88rem;
    }

    .news-copy {
      grid-column: 1;
      grid-row: 2;
    }

    .news-plus {
      grid-column: 2;
      grid-row: 1 / span 2;
      width: 1.45rem;
      height: 1.45rem;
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

<div class="research-news" id="research-news">
  {% assign news_dates = page.news_items | map: "date" | uniq | sort | reverse %}
  {% assign previous_month = "" %}
  {% assign item_number = 0 %}

  {% for news_date in news_dates %}
    {% assign month_key = news_date | date: "%Y-%m" %}

    {% if month_key != previous_month %}
      <h2 class="news-month">{{ news_date | date: "%Y 年 %-m 月" }}</h2>
      {% assign previous_month = month_key %}
    {% endif %}

    {% assign day_items = page.news_items | where: "date", news_date %}

    {% for item in day_items %}
      {% assign item_number = item_number | plus: 1 %}
      {% assign dialog_id = "research-news-detail-" | append: item_number %}

      {% capture outcome %}
        {% case item.type %}
          {% when "project" %}
            获批“{{ item.venue | escape }}”
          {% when "esi" %}
            第 {{ item.times }} 次入选“{{ item.venue | escape }}”
          {% else %}
            获 <span lang="en">{{ item.venue | escape }}</span> 录用
        {% endcase %}
      {% endcapture %}

      <button class="news-row"
              type="button"
              aria-haspopup="dialog"
              aria-controls="{{ dialog_id }}">

        <time class="news-date"
              datetime="{{ item.date }}"
              aria-label="{{ item.date | date: '%Y年%-m月%-d日' }}">
          {{ item.date | date: "%m.%d" }}
        </time>

        <span class="news-copy">
          <span class="news-title"
                {% unless item.type == "project" %}lang="en"{% endunless %}>
            {{ item.title | escape }}
          </span>
          <span class="news-outcome">{{ outcome | strip }}</span>
        </span>

        <span class="news-plus" aria-hidden="true">+</span>
      </button>

      <dialog class="news-dialog"
              id="{{ dialog_id }}"
              aria-labelledby="{{ dialog_id }}-title">

        <div class="news-panel">
          <div class="news-panel-top">
            <time datetime="{{ item.date }}">
              {{ item.date | date: "%Y年%-m月%-d日" }}
            </time>

            <form method="dialog">
              <button class="news-close" type="submit" autofocus>关闭</button>
            </form>
          </div>

          <h3 class="news-panel-title"
              id="{{ dialog_id }}-title"
              {% unless item.type == "project" %}lang="en"{% endunless %}>
            {{ item.title | escape }}
          </h3>

          <p class="news-panel-result">{{ outcome | strip }}</p>

          {% if item.journal %}
            <p class="news-panel-text">
              发表期刊：<span lang="en">{{ item.journal | escape }}</span>
            </p>
          {% endif %}

          <p class="news-panel-text">{{ item.intro | escape }}</p>

          {% if item.members %}
            <p class="news-panel-text">
              项目成员：{{ item.members | escape }}。恭喜四位同学！🎉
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
                   target="_blank" rel="noopener noreferrer">arXiv 预印本</a>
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
