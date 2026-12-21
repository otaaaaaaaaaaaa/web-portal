# WEB PORTAL

スマートフォン・タブレット・PC向けのWebサイトポータルです。

## 現在の機能
- 初期登録サイト：白新サイクル
- サイトの追加
- 端末内のお気に入り保存
- iframeでのサイト表示
- 埋め込み不可サイト向けの外部ブラウザ起動
- PWA manifest / service worker

## 公開
GitHub Pagesで公開できます。Repository Settings → Pages → Deploy from a branch → main / root を選択してください。

## 次の実装段階
現在のサイト登録・お気に入りはブラウザのlocalStorage保存です。管理者が追加した共通サイトを全員に共有し、ユーザーごとのお気に入りをアカウント間で保持するには、認証付きデータベース（例：Supabase）との接続が必要です。