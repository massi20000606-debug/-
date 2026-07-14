<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{title}} | 中小企業の税務・労務ナビ</title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <header class="site-header">
    <div class="header-inner">
      <a class="brand" href="/">中小企業の<span>税務・労務ナビ</span></a>
      <nav class="main-nav">
        <a href="/category/zeimu/">税務</a>
        <a href="/category/roumu/">労務・社会保険</a>
        <a href="/category/josei/">助成金・補助金</a>
      </nav>
    </div>
  </header>
  <main>
{{content}}
  </main>
  <footer class="site-footer">
    <div class="footer-inner">
      <p class="disclaimer">
        当サイトの情報は一般的な情報提供を目的としたものであり、個別の税務・労務相談については税理士・社会保険労務士等の専門家にご確認ください。制度内容は変更される場合があります。
      </p>
      <p>&copy; {{year}} 中小企業の税務・労務ナビ</p>
    </div>
  </footer>
  <script src="https://identity.netlify.com/v1/netlify-identity-widget.js"></script>
  <script>
    if (window.netlifyIdentity) {
      window.netlifyIdentity.on("init", (user) => {
        if (!user) {
          window.netlifyIdentity.on("login", () => {
            document.location.href = "/admin/";
          });
        }
      });
    }
  </script>
</body>
</html>
