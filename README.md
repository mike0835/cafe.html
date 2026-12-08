<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="./style.css">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>カフェ「よりみち」</title>
    <script>
      const updateNewsRoute = () => {
        const hasContentId = new URLSearchParams(window.location.search).has("contentId");
        document.documentElement.classList.toggle("show-cms-detail", hasContentId);
        document.documentElement.classList.toggle("show-sample-detail", window.location.hash.startsWith("#sample-"));
      };
      window.addEventListener("hashchange", updateNewsRoute);
      updateNewsRoute();

      window.addEventListener("DOMContentLoaded", () => {
        document.querySelectorAll("[data-news-carousel]").forEach((carousel) => {
          const list = carousel.querySelector(".news-list");
          const previousButton = carousel.querySelector("[data-news-prev]");
          const nextButton = carousel.querySelector("[data-news-next]");
          const status = carousel.querySelector("[data-news-status]");
          const controls = carousel.querySelector(".news-carousel-controls");
          let activeIndex = 0;

          const showNews = () => {
            const items = Array.from(list.querySelectorAll(":scope > .news-item"));
            if (items.length === 0) {
              controls.hidden = true;
              status.textContent = "";
              return;
            }

            activeIndex = (activeIndex + items.length) % items.length;
            controls.hidden = items.length < 2;
            items.forEach((item, index) => {
              const isActive = index === activeIndex;
              item.hidden = !isActive;
              item.classList.toggle("is-active", isActive);
            });
            previousButton.disabled = items.length < 2;
            nextButton.disabled = items.length < 2;
            status.textContent = `${activeIndex + 1} / ${items.length}`;
          };

          previousButton.addEventListener("click", () => {
            activeIndex -= 1;
            showNews();
          });

          nextButton.addEventListener("click", () => {
            activeIndex += 1;
            showNews();
          });

          const observer = new MutationObserver(showNews);
          observer.observe(list, { childList: true, subtree: true });
          showNews();
        });
      });
    </script>
    <script src="https://static.spearly.com/js/cms.js" defer>
    </script>
    <script>window.addEventListener('DOMContentLoaded',()=>{const t=document.querySelectorAll(':not(:defined)');for(const e of t) {e.style.visibility="hidden";}; window.spearly.config.AUTH_KEY="S4WejGOvm3S6Q5JjWgnUzT84UyTjHCWNHmMMyEVBlYA"},{once:true})</script>
  </head>
  <body>
    <main class="container home-page">
      <header class="cafe-header">
        <h1>カフェ「よりみち」</h1>
      </header>

      <div class="hero-image">
        <img src="https://cdn.pakutaso.com/shared/img/thumb/ogasuta458A8401_TP_V.jpg" alt="カフェの写真1">
      </div>

      <section class="info-section">
        <h2>営業時間</h2>
        <p>10:00〜18:00</p>
      </section>

      <section class="info-section">
        <h2>定休日</h2>
        <p>毎週火曜日定休日</p>
      </section>

      <section class="info-section">
        <h2>価格</h2>
        <p>価格帯は1,000〜2,000円です</p>
      </section>

      <section class="info-section">
        <h2>メニュー</h2>
        <ul class="menu-list">
          <li>ブレンドコーヒー</li>
          <li>カフェラテ</li>
          <li>カプチーノ</li>
          <li>紅茶</li>
          <li>ソフトドリンク各種</li>
          <li>トースト</li>
          <li>本日のパスタ</li>
          <li>本日のプレート</li>
          <li>ドリア</li>
          <li>デザート各種</li>
          <li>季節のおすすめドリンク</li>
        </ul>
      </section>

      <section class="info-section" id="news">
        <h2>お知らせ</h2>
        <div class="news-carousel" data-news-carousel>
          <news-list class="news-list" data-perpage="10" data-item-page-path="./">
            <article class="news-item">
              <h3><a href="{%= news_#url %}">{%= news_title %}</a></h3>
            </article>
          </news-list>
          <div class="news-carousel-controls">
            <button type="button" data-news-prev aria-label="前のお知らせ">前へ</button>
            <span data-news-status aria-live="polite"></span>
            <button type="button" data-news-next aria-label="次のお知らせ">次へ</button>
          </div>
        </div>
        <div class="news-carousel" data-news-carousel>
          <div class="news-list" aria-label="お知らせサンプル">
            <article class="news-item">
              <h3><a href="#sample-seasonal-drink">季節のおすすめドリンク</a></h3>
            </article>
            <article class="news-item">
              <h3><a href="#sample-today-pasta">本日のパスタをどうぞ</a></h3>
            </article>
            <article class="news-item">
              <h3><a href="#sample-take-a-break">カフェでほっとひと休み</a></h3>
            </article>
            <article class="news-item">
              <h3><a href="#sample-regular-holiday">火曜日は定休日です</a></h3>
            </article>
          </div>
          <div class="news-carousel-controls">
            <button type="button" data-news-prev aria-label="前のお知らせ">前へ</button>
            <span data-news-status aria-live="polite"></span>
            <button type="button" data-news-next aria-label="次のお知らせ">次へ</button>
          </div>
        </div>
      </section>

      <section class="info-section">
        <h2>ギャラリー</h2>
        <div class="photo-gallery">
          <img src="https://cdn.pakutaso.com/shared/img/thumb/ogasuta458A7801_TP_V.jpg">
          <img src="https://cdn.pakutaso.com/shared/img/thumb/ogasuta458A7852_TP_V.jpg">
          <img src="https://cdn.pakutaso.com/shared/img/thumb/ogasuta458A8143_TP_V.jpg">
        </div>
      </section>

      <section class="info-section">
        <h2>住所・アクセス</h2>
        <p>鹿児島県鹿児島市荒田1丁目16-7 イイテラス1001（10階）</p>
      </section>
      <section class="info-section">
        <h2>電話番号</h2>
        <p>080-0987-6543</p>
      </section>
    </main>

    <main class="container cms-detail-page">
      <header class="cafe-header">
        <h1>カフェ「よりみち」</h1>
      </header>
      <section class="info-section">
        <news-item class="news-detail">
          <h1>{%= news_title %}</h1>
          <p>{%= news_description %}</p>
        </news-item>
        <a class="news-back" href="./#news">お知らせ一覧に戻る</a>
      </section>
    </main>

    <main class="container sample-detail-page">
      <header class="cafe-header">
        <h1>カフェ「よりみち」</h1>
      </header>
      <section class="info-section sample-detail" id="sample-seasonal-drink">
        <h2>季節のおすすめドリンク</h2>
        <p>寒い日にぴったりの、香り豊かなカフェラテをご用意しました。お気に入りの本と一緒に、ゆったりとした時間をお過ごしください。</p>
      </section>
      <section class="info-section sample-detail" id="sample-today-pasta">
        <h2>本日のパスタをどうぞ</h2>
        <p>お昼には、本日のパスタをご用意しています。食後のコーヒーやデザートとあわせて、ランチタイムをお楽しみください。</p>
      </section>
      <section class="info-section sample-detail" id="sample-take-a-break">
        <h2>カフェでほっとひと休み</h2>
        <p>お買い物やお散歩の合間に、温かいコーヒーはいかがですか？落ち着いた店内で、皆さまのお越しをお待ちしています。</p>
      </section>
      <section class="info-section sample-detail" id="sample-regular-holiday">
        <h2>火曜日は定休日です</h2>
        <p>毎週火曜日は定休日です。ご来店の際は、営業時間とあわせてご確認ください。水曜日からまたお待ちしています。</p>
      </section>
      <a class="news-back" href="./#news">お知らせ一覧に戻る</a>
    </main>
  </body>
</html>
