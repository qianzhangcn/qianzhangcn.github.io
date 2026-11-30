---
layout: page
page_id: research_news
title: 最新消息
permalink: /research-news/
nav: false

news_items:
  - date: "2026-11-20"
    type: paper
    title: "Hierarchical sub-array beam training for flexible intelligent metasurface-enabled hybrid near-far-field multiuser communications"
    venue: "IEEE Journal on Selected Areas in Communications"
    intro: "在混合近远场多用户通信中，近场用户需要波束聚焦，远场用户则主要依赖波束指向。本工作面向柔性智能超表面辅助的通信系统，提出分层子阵列波束训练方法，结合阵列几何相位补偿、滑动采样与近远场自适应切换，完成不同传播区域内的波束搜索。"
    ieee: "https://ieeexplore.ieee.org/document/11816103"
    arxiv: "https://arxiv.org/abs/2611.28539"

  - date: "2026-11-16"
    type: project
    title: "面向校园配送的主动视觉与强化学习小车系统"
    venue: "大学生创新创业训练计划项目"
    intro: "本项目面向校园配送场景，研究小车如何主动观察周围环境，并依据视觉信息选择行驶动作。项目将主动视觉与强化学习相结合，探索从环境感知到自主行驶决策的实现方法。"
    members: "王鹿涵、张烨楠、李森波、谭皓明"

  - date: "2026-11-10"
    type: paper
    title: "Joint beamforming and antenna position optimization for fluid antenna-aided ISAC systems"
    venue: "China Communications"
    intro: "流体天线的位置变化会改变无线信道的空间响应，进而影响波束设计。本工作面向流体天线辅助的通感一体化系统，研究波束成形与天线位置的联合优化，探索如何利用天线位置这一空间自由度协调通信与感知需求。"

  - date: "2026-10-03"
    type: paper
    title: "Enhanced information security via wave-field selectivity and structured wavefront manipulation"
    venue: "IEEE Transactions on Wireless Communications"
    intro: "本工作从无线电波的空间分布出发，研究波场选择性与结构化波前调控在安全传输中的作用，关注如何通过波前设计改变不同空间位置的信号接收条件，从而增强无线信息传输的安全性。"

  - date: "2026-09-28"
    type: paper
    title: "RIS-assisted multiuser NOMA networks with imperfect CSI under transceiver hardware impairments"
    venue: "IEEE Internet of Things Journal"
    intro: "在实际无线网络中，信道状态信息存在估计误差，收发机也会受到硬件损伤的影响。本工作面向可重构智能表面辅助的多用户非正交多址接入网络，研究这两类非理想因素共同作用下的多用户通信问题。"
---

<style>
  .research-news {
    --news-accent: var(--global-theme-color, #ad168b);
    --news-text: var(--global-text-color, #242128);
    --news-muted: var(--global-text-color-light, #69636c);
    --news-line: var(--global-divider-color, #e5dfe5);
    --news-bg: var(--global-bg-color, #fff);

    margin: 1.8rem 0 3.5rem;
    color: var(--news-text);
  }

  .research-news *,
  .research-news *::before,
  .research-news *::after {
    box-sizing: border-box;
  }

  /* 年份分隔线 */
  .news-year {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin: 2rem 0 1.1rem;
    color: var(--news-text);
    font: 600 1.65rem/1.2 Georgia, "Times New Roman", serif;
  }

  .news-year::before {
    content: "";
    width: 4px;
    height: 1.35rem;
    border-radius: 3px;
    background: var(--news-accent);
  }

  .news-year::after {
    content: "";
    flex: 1;
    height: 1px;
    background: var(--news-line);
  }

  /* 每一条消息都是一个完整的可点击区域 */
  .news-card {
    display: grid;
    grid-template-columns: 5.75rem minmax(0, 1fr) 1.8rem;
    align-items: center;
    gap: 1rem;
    width: 100%;
    margin: 0 0 0.8rem;
    padding: 1.1rem 1.25rem;

    border: 1px solid var(--news-line);
    border-radius: 12px;
    background: var(--news-bg);
    color: var(--news-text);

    font: inherit;
    text-align: left;
    cursor: pointer;
    transition: transform 180ms ease, border-color 180ms ease,
                box-shadow 180ms ease;
  }

  .news-date {
    color: var(--news-muted);
    font-size: 0.94rem;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
  }

  .news-headline {
    min-width: 0;
    font-size: 1rem;
    line-height: 1.75;
    overflow-wrap: break-word;
  }

  .news-venue {
    font-weight: 600;
  }

  .news-plus {
    display: grid;
    place-items: center;
    width: 1.75rem;
    height: 1.75rem;
    border: 1px solid var(--news-line);
    border-radius: 50%;
    color: var(--news-accent);
    font: 400 1.2rem/1 Arial, sans-serif;
    transition: transform 180ms ease, border-color 180ms ease;
  }

  @media (hover: hover) {
    .news-card:hover {
      transform: translateY(-3px);
      border-color: var(--news-accent);
      box-shadow: 0 7px 20px rgba(65, 28, 59, 0.11);
    }

    .news-card:hover .news-plus {
      transform: scale(1.12);
      border-color: var(--news-accent);
    }
  }

  .news-card:active {
    transform: scale(0.99);
  }

  .research-news :focus-visible {
    outline: 2px solid var(--news-accent);
    outline-offset: 3px;
  }

  /* 详情弹窗 */
  .news-dialog {
    position: fixed;
    inset: 0;
    width: min(41rem, calc(100% - 2rem));
    height: fit-content;
    max-height: 85vh;
    max-height: 85dvh;
    margin: auto;
    padding: 0;
    overflow-y: auto;
    overscroll-behavior: contain;

    border: 1px solid var(--news-line);
    border-radius: 16px;
    background: var(--news-bg);
    color: var(--news-text);
    box-shadow: 0 22px 75px rgba(0, 0, 0, 0.24);
  }

  .news-dialog::backdrop {
    background: rgba(20, 16, 24, 0.5);
  }

  .news-dialog[open] {
    animation: news-open 220ms ease-out;
  }

  @keyframes news-open {
    from { opacity: 0; transform: translateY(14px) scale(0.98); }
    to   { opacity: 1; transform: translateY(0) scale(1); }
  }

  .news-panel {
    padding: clamp(1.25rem, 4vw, 2rem);
  }

  .news-dialog-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin-bottom: 1rem;
  }

  .news-dialog-top time {
    color: var(--news-muted);
    font-size: 0.94rem;
  }

  .news-dialog-top form {
    margin: 0;
  }

  .news-close {
    padding: 0.3rem 0.85rem;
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

  .news-detail-title {
    margin: 0 0 0.9rem;
    color: var(--news-text);
    font-size: clamp(1.3rem, 3vw, 1.65rem);
    font-weight: 600;
    line-height: 1.45;
    overflow-wrap: break-word;
  }

  .news-detail-venue {
    margin: 0 0 1rem;
    padding: 0 0 1rem;
    border-bottom: 1px solid var(--news-line);
    color: var(--news-accent);
    font-weight: 600;
    line-height: 1.6;
  }

  .news-intro,
  .news-members {
    margin: 0.8rem 0 0;
    color: var(--news-text);
    line-height: 1.9;
  }

  .news-links {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-top: 1.15rem;
  }

  .news-links a {
    color: var(--news-accent);
    text-decoration: underline;
    text-underline-offset: 0.2em;
  }

  /* 手机上把日期移到标题上方，避免挤压长论文题目 */
  @media (max-width: 600px) {
    .news-card {
      grid-template-columns: minmax(0, 1fr) 1.75rem;
      gap: 0.35rem 0.65rem;
      padding: 0.9rem 1rem;
    }

    .news-date     { grid-column: 1; grid-row: 1; }
    .news-headline { grid-column: 1; grid-row: 2; }
    .news-plus     { grid-column: 2; grid-row: 1 / span 2; }
  }

  @media (prefers-reduced-motion: reduce) {
    .news-card,
    .news-plus,
    .news-dialog[open] {
      animation: none;
      transition: none;
    }

    .news-card:hover,
    .news-card:active,
    .news-card:hover .news-plus {
      transform: none;
    }
  }
</style>

<div class="research-news" id="research-news">
  {% assign sorted_news = page.news_items | sort: "date" | reverse %}
  {% assign previous_year = "" %}

  {% for item in sorted_news %}
    {% assign year = item.date | date: "%Y" %}
    {% assign dialog_id = "news-detail-" | append: forloop.index %}

    {% if year != previous_year %}
      <h2 class="news-year">{{ year }}</h2>
      {% assign previous_year = year %}
    {% endif %}

    <button class="news-card"
            type="button"
            aria-haspopup="dialog"
            aria-controls="{{ dialog_id }}">
      <time class="news-date" datetime="{{ item.date }}">
        {{ item.date | date: "%-m月%-d日" }}
      </time>

      <span class="news-headline">
        {% if item.type == "project" %}
          《{{ item.title | escape }}》获批“<span class="news-venue">{{ item.venue | escape }}</span>”
        {% else %}
          论文《<span lang="en">{{ item.title | escape }}</span>》获
          <span class="news-venue" lang="en">{{ item.venue | escape }}</span> 录用
        {% endif %}
      </span>

      <span class="news-plus" aria-hidden="true">+</span>
    </button>

    <dialog class="news-dialog"
            id="{{ dialog_id }}"
            aria-labelledby="{{ dialog_id }}-title">
      <div class="news-panel">
        <div class="news-dialog-top">
          <time datetime="{{ item.date }}">
            {{ item.date | date: "%Y年%-m月%-d日" }}
            ·
            {% if item.type == "project" %}项目获批{% else %}论文录用{% endif %}
          </time>

          <form method="dialog">
            <button class="news-close" type="submit" autofocus>关闭</button>
          </form>
        </div>

        <h3 class="news-detail-title" id="{{ dialog_id }}-title"
            {% if item.type == "paper" %}lang="en"{% endif %}>
          {{ item.title | escape }}
        </h3>

        <p class="news-detail-venue">
          {% if item.type == "project" %}
            获批项目 · {{ item.venue | escape }}
          {% else %}
            录用期刊 · <span lang="en">{{ item.venue | escape }}</span>
          {% endif %}
        </p>

        <p class="news-intro">{{ item.intro | escape }}</p>

        {% if item.members %}
          <p class="news-members">
            <strong>项目成员</strong>　{{ item.members | escape }}。恭喜各位同学！🎉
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
</div>

<script>
  (() => {
    const newsPage = document.getElementById("research-news");

    newsPage.querySelectorAll(".news-card").forEach((card) => {
      const dialog = document.getElementById(card.getAttribute("aria-controls"));

      card.addEventListener("click", () => {
        if (!dialog.open) dialog.showModal();
      });

      // 点击弹窗外的遮罩关闭，点击正文可正常阅读或选中文字。
      dialog.addEventListener("click", (event) => {
        if (event.target === dialog) dialog.close();
      });

      // 使用关闭按钮、遮罩或 Esc 退出后，回到刚才选中的消息。
      dialog.addEventListener("close", () => {
        card.focus({ preventScroll: true });
      });
    });
  })();
</script>
