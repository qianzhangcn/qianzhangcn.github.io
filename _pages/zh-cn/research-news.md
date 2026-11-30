<style>
  :root {
    --research-news-font:
      "Times New Roman", Times, "Liberation Serif",
      "Songti SC", "SimSun", "STSong", "Noto Serif CJK SC", serif;
  }

  /* 页面大标题由 Jekyll 布局生成，位置在新闻列表外。 */
  body:has(#research-news) .post-header .post-title {
    font-family: var(--research-news-font);
    font-weight: 400;
    letter-spacing: normal;
  }

  .research-news {
    --news-text: var(--global-text-color, #262327);
    --news-bg: var(--global-bg-color, #fff);
    --news-line: var(--global-divider-color, #e5e1e5);
    --news-accent: var(--global-theme-color, #a52387);
    --news-muted: var(--news-text);
    --news-hover: var(--news-bg);

    margin: 1.6rem 0 3.5rem;
    color: var(--news-text);
    font: 400 1rem/1.65 var(--research-news-font);
    text-align: left;
  }

  @supports (color: color-mix(in srgb, black, white)) {
    .research-news {
      --news-muted: color-mix(in srgb, var(--news-text) 76%, var(--news-bg));
      --news-hover: color-mix(in srgb, var(--news-accent) 3%, var(--news-bg));
    }
  }

  .research-news *,
  .research-news *::before,
  .research-news *::after {
    box-sizing: border-box;
  }

  /* 月份：用字号、留白和短色线区分层级。 */
  .research-news .news-month {
    display: flex;
    align-items: center;
    gap: 0.8rem;
    margin: 2rem 0 0.35rem;
    color: var(--news-text);
    font: 400 1.3rem/1.4 var(--research-news-font);
    letter-spacing: normal;
  }

  .research-news .news-month:first-child {
    margin-top: 0;
  }

  .news-month::before {
    content: "";
    width: 3px;
    height: 0.95em;
    border-radius: 3px;
    background: var(--news-accent);
  }

  .news-month::after {
    content: "";
    flex: 1;
    height: 1px;
    background: var(--news-line);
  }

  /* 三列共用固定边界：日期、成果、展开按钮。 */
  .research-news .news-row {
    appearance: none;
    display: grid;
    grid-template-columns: 4.5rem minmax(0, 1fr) 1.65rem;
    column-gap: 1rem;
    align-items: start;
    width: 100%;
    margin: 0;
    padding: 1.05rem 0.75rem;
    border: 0;
    border-bottom: 1px solid var(--news-line);
    border-radius: 0;
    background: var(--news-bg);
    color: var(--news-text);
    font: inherit;
    text-align: left;
    cursor: pointer;
    transition: background-color 160ms ease, transform 160ms ease,
                box-shadow 160ms ease;
  }

  .research-news .news-date {
    padding-top: 0.12rem;
    color: var(--news-muted);
    font: 400 1rem/1.5 var(--research-news-font);
    font-variant-numeric: lining-nums tabular-nums;
    white-space: nowrap;
  }

  .news-copy {
    display: grid;
    min-width: 0;
    gap: 0.23rem;
  }

  /* 第一行：英文论文题目或中文项目名称，统一常规字重。 */
  .research-news .news-title {
    display: block;
    margin: 0;
    color: var(--news-text);
    font: 400 1.12rem/1.45 var(--research-news-font);
    letter-spacing: normal;
    text-align: left;
    overflow-wrap: break-word;
  }

  /* 第二行：结果说明。普通文字和加粗文字共用同一字号。 */
  .research-news .news-outcome {
    display: block;
    margin: 0;
    color: var(--news-text);
    font: 400 1rem/1.55 var(--research-news-font);
    text-align: left;
    overflow-wrap: break-word;
  }

  /* 只强调期刊名、项目类别、高被引次数和称号。 */
  .research-news strong.news-key {
    color: inherit;
    font-family: inherit;
    font-size: inherit;
    font-style: normal;
    font-weight: 700;
  }

  .news-count {
    white-space: nowrap;
  }

  .news-plus {
    align-self: center;
    justify-self: end;
    display: grid;
    place-items: center;
    width: 1.55rem;
    height: 1.55rem;
    border: 1px solid var(--news-line);
    border-radius: 50%;
    color: var(--news-accent);
    font: 400 1.05rem/1 var(--research-news-font);
  }

  @media (hover: hover) {
    .research-news .news-row:hover {
      position: relative;
      z-index: 1;
      transform: translateY(-2px);
      background: var(--news-hover);
      border-radius: 6px;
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

  /* 详情弹窗与列表采用相同的字体和强调规则。 */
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
    font: 400 1.04rem/1.75 var(--research-news-font);
    text-align: left;
    box-shadow: 0 18px 60px rgba(0, 0, 0, 0.22);
  }

  .news-dialog::backdrop {
    background: rgba(20, 17, 23, 0.45);
  }

  .news-dialog[open] {
    animation: news-dialog-in 200ms ease-out;
  }

  @keyframes news-dialog-in {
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
    font-size: 0.98rem;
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
    color: var(--news-accent);
    border-color: var(--news-accent);
  }

  .research-news .news-panel-title {
    margin: 0 0 0.55rem;
    color: var(--news-text);
    font: 400 clamp(1.3rem, 3vw, 1.55rem)/1.4 var(--research-news-font);
    letter-spacing: normal;
    text-align: left;
    overflow-wrap: break-word;
  }

  .research-news .news-panel-result {
    margin: 0 0 1rem;
    padding-bottom: 0.9rem;
    border-bottom: 1px solid var(--news-line);
    color: var(--news-text);
    font: 400 1.04rem/1.6 var(--research-news-font);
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

  /* 手机端将日期放到标题上方，给英文长标题留出空间。 */
  @media (max-width: 600px) {
    .research-news .news-row {
      grid-template-columns: minmax(0, 1fr) 1.5rem;
      column-gap: 0.65rem;
      row-gap: 0.22rem;
      padding: 0.85rem 0.25rem;
    }

    .research-news .news-date {
      grid-column: 1;
      grid-row: 1;
      padding-top: 0;
      font-size: 0.92rem;
    }

    .news-copy {
      grid-column: 1;
      grid-row: 2;
    }

    .news-plus {
      grid-column: 2;
      grid-row: 1 / span 2;
      width: 1.4rem;
      height: 1.4rem;
    }

    .research-news .news-title {
      font-size: 1.07rem;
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

      {% comment %}
        列表和弹窗共用同一段结果文字，保证两处的加粗完全一致。
      {% endcomment %}
      {% capture outcome %}
        {% case item.type %}
          {% when "project" %}
            获批“<strong class="news-key">{{ item.venue | escape }}</strong>”
          {% when "esi" %}
            <strong class="news-key news-count">第 {{ item.times }} 次</strong>入选“<strong class="news-key">{{ item.venue | escape }}</strong>”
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
              发表期刊：<strong class="news-key" lang="en">{{ item.journal | escape }}</strong>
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
