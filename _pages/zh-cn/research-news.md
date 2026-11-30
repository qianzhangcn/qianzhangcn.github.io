---
layout: page
page_id: research_news
title: "最新消息（News）🎉"
permalink: /research-news/
nav: false

# paper：论文录用；project：项目获批；esi：ESI 高被引论文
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

  - date: "2026-11-15"
    type: esi
    title: "An Efficient Sum-Rate Maximization Algorithm for Fluid Antenna-Assisted ISAC System"
    venue: "ESI 全球前 1% 高被引论文"
    times: 4
    journal: "IEEE Communications Letters"
    intro: "本工作研究流体天线辅助通感一体化系统中的通信和速率最大化问题。论文利用流体天线位置可调的特点，设计高效的优化算法，在兼顾感知需求的同时提升通信和速率。"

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

  - date: "2026-09-28"
    type: paper
    title: "RIS-assisted multiuser NOMA networks with imperfect CSI under transceiver hardware impairments"
    venue: "IEEE Internet of Things Journal"
    intro: "在实际无线网络中，信道状态信息的估计误差与收发机硬件损伤可能同时存在。本工作面向可重构智能表面辅助的多用户非正交多址接入网络，研究上述两类非理想因素共同作用下的多用户通信问题。"
---

<style>
  /* 英文和数字用 Times New Roman；中文用微软雅黑或苹方。 */
  :root {
    --research-news-font:
      "Times New Roman", Times, "Liberation Serif",
      "Microsoft YaHei", "PingFang SC", "Noto Sans CJK SC", sans-serif;
    --research-news-ink: #000;
  }

  html[data-theme="dark"] {
    --research-news-ink: #f5f5f5;
  }

  /* Jekyll 布局生成的页面主标题 */
  body:has(#research-news) .post-header .post-title {
    color: var(--research-news-ink);
    font-family: var(--research-news-font);
    font-weight: 700;
    letter-spacing: normal;
  }

  .research-news {
    --news-text: var(--global-text-color, #262626);
    --news-bg: var(--global-bg-color, #fff);
    --news-line: var(--global-divider-color, #e5e5e5);
    --news-accent: var(--global-theme-color, #b02096);
    --news-muted: var(--news-text);
    --news-hover: var(--news-bg);

    margin: 1.6rem 0 3.5rem;
    color: var(--news-text);
    font: 400 1rem/1.65 var(--research-news-font);
    text-align: left;
  }

  @supports (color: color-mix(in srgb, black, white)) {
    .research-news {
      --news-muted: color-mix(in srgb, var(--news-text) 72%, var(--news-bg));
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
    gap: 0.8rem;
    margin: 2rem 0 0.5rem;
    color: var(--research-news-ink);
    font: 700 1.25rem/1.45 var(--research-news-font);
  }

  .research-news .news-month:first-child {
    margin-top: 0;
  }

  .news-month::before {
    content: "";
    flex: 0 0 3px;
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

  /* 每条消息：日期 | 成果名称和结果 | 展开按钮 */
  .research-news .news-row {
    appearance: none;
    display: grid;
    grid-template-columns: 3.5rem minmax(0, 1fr) 1.65rem;
    align-items: center;
    column-gap: 1rem;
    width: 100%;
    margin: 0;
    padding: 1rem 0.75rem;
    border: 0;
    border-bottom: 1px solid var(--news-line);
    border-radius: 0;
    background: var(--news-bg);
    color: var(--news-text);
    font: inherit;
    text-align: left;
    cursor: pointer;
    transition: transform 170ms ease, background-color 170ms ease,
                box-shadow 170ms ease;
  }

  /* 左侧日期：紫色数字在上，“日”在下。 */
  .news-date {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.2rem;
    width: 100%;
    padding: 0.12rem 0.65rem 0.12rem 0;
    border-right: 1px solid var(--news-line);
    text-align: center;
    white-space: nowrap;
  }

  .news-day-number {
    color: var(--news-accent);
    font: 400 1.55rem/1 "Times New Roman", Times, serif;
    font-variant-numeric: lining-nums tabular-nums;
  }

  .news-day-unit {
    color: var(--news-muted);
    font: 400 0.77rem/1.2 var(--research-news-font);
  }

  .news-copy {
    display: grid;
    min-width: 0;
    gap: 0.28rem;
  }

  /* 所有论文题目、项目题目统一黑色加粗。 */
  .research-news .news-title {
    display: block;
    margin: 0;
    color: var(--research-news-ink);
    font: 700 1.1rem/1.48 var(--research-news-font);
    letter-spacing: normal;
    overflow-wrap: break-word;
  }

  .research-news .news-outcome {
    display: block;
    margin: 0;
    color: var(--news-text);
    font: 400 1rem/1.6 var(--research-news-font);
    overflow-wrap: break-word;
  }

  /* 录用期刊单独加粗；项目获批和 ESI 入选结果整句加粗。 */
  .research-news .news-key {
    color: var(--research-news-ink);
    font-family: var(--research-news-font);
    font-weight: 700;
    font-style: normal;
  }

  .news-count {
    white-space: nowrap;
  }

  .news-plus {
    justify-self: end;
    display: grid;
    place-items: center;
    width: 1.55rem;
    height: 1.55rem;
    border: 1px solid var(--news-line);
    border-radius: 50%;
    color: var(--news-accent);
    font: 400 1.05rem/1 "Times New Roman", Times, serif;
    transition: border-color 170ms ease, transform 170ms ease;
  }

  @media (hover: hover) {
    .research-news .news-row:hover {
      position: relative;
      z-index: 1;
      transform: translateY(-2px);
      border-radius: 6px;
      background: var(--news-hover);
      box-shadow: 0 4px 12px rgba(45, 28, 42, 0.08);
    }

    .news-row:hover .news-plus {
      border-color: var(--news-accent);
      transform: scale(1.08);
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

  /* 详情弹窗 */
  .research-news .news-dialog {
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
    border-radius: 12px;
    background: var(--news-bg);
    color: var(--news-text);
    font: 400 1rem/1.8 var(--research-news-font);
    text-align: left;
    box-shadow: 0 18px 60px rgba(0, 0, 0, 0.22);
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
    padding: clamp(1.25rem, 4vw, 2rem);
  }

  .news-panel-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin-bottom: 0.9rem;
    color: var(--news-muted);
    font-size: 0.96rem;
  }

  .news-panel-top form {
    margin: 0;
  }

  .news-close {
    padding: 0.2rem 0.75rem;
    border: 1px solid var(--news-line);
    border-radius: 5px;
    background: transparent;
    color: var(--news-text);
    font: inherit;
    cursor: pointer;
  }

  .news-close:hover {
    border-color: var(--news-accent);
    color: var(--news-accent);
  }

  /* 弹窗中的题目也加粗。 */
  .research-news .news-panel-title {
    margin: 0 0 0.55rem;
    color: var(--research-news-ink);
    font: 700 clamp(1.25rem, 3vw, 1.5rem)/1.45 var(--research-news-font);
    letter-spacing: normal;
    text-align: left;
    overflow-wrap: break-word;
  }

  .research-news .news-panel-result {
    margin: 0 0 1rem;
    padding-bottom: 0.9rem;
    border-bottom: 1px solid var(--news-line);
    color: var(--news-text);
    font: 400 1rem/1.65 var(--research-news-font);
    text-align: left;
  }

  .research-news .news-panel-text {
    margin: 0.75rem 0 0;
    color: var(--news-text);
    font: inherit;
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

  /* 手机端保留左侧日期栏。 */
  @media (max-width: 600px) {
    .research-news .news-row {
      grid-template-columns: 2.65rem minmax(0, 1fr) 1.4rem;
      column-gap: 0.65rem;
      padding: 0.85rem 0.25rem;
    }

    .news-date {
      padding-right: 0.4rem;
    }

    .news-day-number {
      font-size: 1.35rem;
    }

    .research-news .news-title {
      font-size: 1.06rem;
    }

    .news-plus {
      width: 1.4rem;
      height: 1.4rem;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .research-news .news-row,
    .research-news .news-row:hover,
    .research-news .news-row:active,
    .news-row .news-plus,
    .news-row:hover .news-plus,
    .news-dialog[open] {
      transition: none;
      animation: none;
      transform: none;
    }
  }
</style>

<div class="research-news" id="research-news" lang="zh-CN">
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
      {% assign full_date = item.date | date: "%Y年%-m月%-d日" %}

      {% comment %}
        列表和弹窗共用同一段结果文字，确保加粗方式一致。
      {% endcomment %}
      {% capture outcome %}
        {% case item.type %}
          {% when "project" %}
            <strong class="news-key">获批“{{ item.venue | escape }}”</strong>
          {% when "esi" %}
            <strong class="news-key"><span class="news-count">第 {{ item.times }} 次</span>入选“{{ item.venue | escape }}”</strong>
          {% else %}
            获 <strong class="news-key" lang="en">{{ item.venue | escape }}</strong> 录用
        {% endcase %}
      {% endcapture %}

      <button class="news-row"
              type="button"
              aria-haspopup="dialog"
              aria-controls="{{ dialog_id }}">

        <time class="news-date"
              datetime="{{ item.date }}"
              aria-label="{{ full_date }}">
          <span class="news-day-number">{{ item.date | date: "%-d" }}</span>
          <span class="news-day-unit">日</span>
        </time>

        <span class="news-copy">
          <strong class="news-title"
                  {% unless item.type == "project" %}lang="en"{% endunless %}>
            {{ item.title | escape }}
          </strong>
          <span class="news-outcome">{{ outcome | strip }}</span>
        </span>

        <span class="news-plus" aria-hidden="true">+</span>
      </button>

      <dialog class="news-dialog"
              id="{{ dialog_id }}"
              aria-labelledby="{{ dialog_id }}-title">
        <div class="news-panel">

          <div class="news-panel-top">
            <time datetime="{{ item.date }}">{{ full_date }}</time>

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
              发表期刊：<strong class="news-key" lang="en">{{ item.journal | escape }}</strong>
            </p>
          {% endif %}

          <p class="news-panel-text">{{ item.intro | escape }}</p>

          {% if item.members %}
            <p class="news-panel-text">
              项目成员：{{ item.members | escape }}。恭喜各位同学！🎉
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

      // 点击遮罩关闭弹窗；点击正文时可以选字、阅读或打开论文链接。
      dialog.addEventListener("click", (event) => {
        if (event.target === dialog) dialog.close();
      });

      // 点击“关闭”、点击遮罩或按 Esc 后，焦点回到原消息。
      dialog.addEventListener("close", () => {
        row.focus({ preventScroll: true });
      });
    });
  })();
</script>
