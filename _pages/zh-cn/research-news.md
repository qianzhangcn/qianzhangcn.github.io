---
layout: page
page_id: research_news
title: 最新消息（News）🎉
permalink: /research-news/
nav: false


# 新增消息时，复制下面相应类型的一条记录即可。
# paper = 论文录用，project = 项目获批，esi = ESI 高被引论文。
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
  /* 颜色跟随个人主页的浅色和深色主题 */
  .research-news {
    --news-accent: var(--global-theme-color, #a52386);
    --news-text: var(--global-text-color, #28232b);
    --news-muted: var(--global-text-color-light, #706773);
    --news-line: var(--global-divider-color, #e6e0e6);
    --news-bg: var(--global-bg-color, #fff);

    margin: 1.7rem 0 3.5rem;
    color: var(--news-text);
  }

  .research-news *,
  .research-news *::before,
  .research-news *::after {
    box-sizing: border-box;
  }

  /* 月份标题 */
  .news-month {
    display: flex;
    align-items: center;
    gap: 0.8rem;
    margin: 2.1rem 0 1rem;
    color: var(--news-text);
    font-size: 1.32rem;
    font-weight: 650;
    line-height: 1.4;
  }

  .news-month:first-child {
    margin-top: 0;
  }

  .news-month::before {
    content: "";
    width: 4px;
    height: 1.1em;
    border-radius: 3px;
    background: var(--news-accent);
  }

  .news-month::after {
    content: "";
    flex: 1;
    height: 1px;
    background: var(--news-line);
  }

  /* 成果卡片 */
  .news-card {
    display: grid;
    grid-template-columns: 4.2rem minmax(0, 1fr) 1.8rem;
    align-items: center;
    gap: 1.15rem;
    width: 100%;
    margin: 0 0 0.75rem;
    padding: 1.05rem 1.2rem 1.05rem 0;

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

  .news-day {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.2rem;
    border-right: 1px solid var(--news-line);
    color: var(--news-accent);
    font: 500 1.65rem/1 Georgia, "Times New Roman", serif;
    font-variant-numeric: tabular-nums;
  }

  .news-day small {
    color: var(--news-muted);
    font: 400 0.78rem/1.3 system-ui, sans-serif;
  }

  .news-headline {
    min-width: 0;
    font-size: 1rem;
    line-height: 1.8;
    overflow-wrap: break-word;
  }

  .news-headline strong {
    color: var(--news-text);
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

  /* 鼠标悬浮、点击和键盘焦点效果 */
  @media (hover: hover) {
    .news-card:hover {
      transform: translateY(-3px);
      border-color: var(--news-accent);
      box-shadow: 0 7px 20px rgba(65, 28, 59, 0.12);
    }

    .news-card:hover .news-plus {
      transform: scale(1.12);
      border-color: var(--news-accent);
    }
  }

  .news-card:active {
    transform: translateY(-1px) scale(0.992);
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
    background: rgba(22, 17, 25, 0.48);
  }

  .news-dialog[open] {
    animation: news-dialog-in 220ms ease-out;
  }

  @keyframes news-dialog-in {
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

  .news-meta {
    color: var(--news-muted);
    font-size: 0.92rem;
    line-height: 1.6;
  }

  .news-dialog-top form {
    flex: 0 0 auto;
    margin: 0;
  }

  .news-close {
    padding: 0.3rem 0.8rem;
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
    margin: 0 0 0.8rem;
    color: var(--news-text);
    font-size: clamp(1.3rem, 3vw, 1.65rem);
    font-weight: 600;
    line-height: 1.45;
    overflow-wrap: break-word;
  }

  .news-result {
    margin: 0 0 1rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--news-line);
    color: var(--news-accent);
    font-weight: 600;
    line-height: 1.65;
  }

  .news-detail-text {
    margin: 0.75rem 0 0;
    color: var(--news-text);
    line-height: 1.9;
  }

  .news-links {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-top: 1.1rem;
  }

  .news-links a {
    color: var(--news-accent);
    text-decoration: underline;
    text-underline-offset: 0.2em;
  }

  /* 手机端给长论文标题留出更多宽度 */
  @media (max-width: 600px) {
    .news-card {
      grid-template-columns: 2.9rem minmax(0, 1fr) 1.4rem;
      gap: 0.65rem;
      padding: 0.85rem 0.65rem 0.85rem 0;
    }

    .news-day { font-size: 1.3rem; }
    .news-headline { line-height: 1.65; }
    .news-plus { width: 1.4rem; height: 1.4rem; font-size: 1rem; }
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

      <button class="news-card"
              type="button"
              aria-haspopup="dialog"
              aria-controls="{{ dialog_id }}">

        <time class="news-day"
              datetime="{{ item.date }}"
              aria-label="{{ item.date | date: '%Y年%-m月%-d日' }}">
          {{ item.date | date: "%-d" }}
          <small>日</small>
        </time>

        <span class="news-headline">
          {% case item.type %}
            {% when "project" %}
              《{{ item.title | escape }}》获批“<strong>{{ item.venue | escape }}</strong>”
            {% when "esi" %}
              论文《<span lang="en">{{ item.title | escape }}</span>》第
              <strong>{{ item.times }}</strong> 次入选“<strong>{{ item.venue | escape }}</strong>”
            {% else %}
              论文《<span lang="en">{{ item.title | escape }}</span>》获
              <strong lang="en">{{ item.venue | escape }}</strong> 录用
          {% endcase %}
        </span>

        <span class="news-plus" aria-hidden="true">+</span>
      </button>

      <dialog class="news-dialog"
              id="{{ dialog_id }}"
              aria-labelledby="{{ dialog_id }}-title">
        <div class="news-panel">

          <div class="news-dialog-top">
            <div class="news-meta">
              <time datetime="{{ item.date }}">
                {{ item.date | date: "%Y年%-m月%-d日" }}
              </time>
              ·
              {% case item.type %}
                {% when "project" %}项目获批
                {% when "esi" %}ESI 高被引论文
                {% else %}论文录用
              {% endcase %}
            </div>

            <form method="dialog">
              <button class="news-close" type="submit" autofocus>关闭</button>
            </form>
          </div>

          <h3 class="news-detail-title"
              id="{{ dialog_id }}-title"
              {% unless item.type == "project" %}lang="en"{% endunless %}>
            {{ item.title | escape }}
          </h3>

          <p class="news-result">
            {% case item.type %}
              {% when "project" %}
                获批“{{ item.venue | escape }}”
              {% when "esi" %}
                第 {{ item.times }} 次入选“{{ item.venue | escape }}”
              {% else %}
                获 <span lang="en">{{ item.venue | escape }}</span> 录用
            {% endcase %}
          </p>

          {% if item.journal %}
            <p class="news-detail-text">
              <strong>发表期刊</strong>　<span lang="en">{{ item.journal | escape }}</span>
            </p>
          {% endif %}

          <p class="news-detail-text">{{ item.intro | escape }}</p>

          {% if item.members %}
            <p class="news-detail-text">
              <strong>项目成员</strong>　{{ item.members | escape }}。
              恭喜四位同学！🎉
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

    newsPage.querySelectorAll(".news-card").forEach((card) => {
      const dialog = document.getElementById(card.getAttribute("aria-controls"));

      card.addEventListener("click", () => {
        if (!dialog.open) dialog.showModal();
      });

      // 点击遮罩关闭弹窗，点击正文可以正常阅读、选字或打开论文链接。
      dialog.addEventListener("click", (event) => {
        if (event.target === dialog) dialog.close();
      });

      // 点击“关闭”、点击遮罩或按 Esc 后，焦点回到原消息。
      dialog.addEventListener("close", () => {
        card.focus({ preventScroll: true });
      });
    });
  })();
</script>
