# tak.ozz.in

https://tak.ozz.in/ で公開するプロフィールサイトです(GitHub Pages)。

## theme.css のビルド

`theme.css` は `theme.scss` から生成しています。色や余白を変えるときは `theme.scss` を編集し、以下を実行してください。
(Bootstrap 5.3 は Sass 2 系ではビルドできないため、1 系を使います)

```sh
npm install --no-save bootstrap@5.3.9 sass@1.109.0
npx sass --quiet-deps --silence-deprecation=import --no-source-map --load-path=node_modules theme.scss theme.css
```
