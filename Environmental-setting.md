# Environmental setting
 - [初めての話し合い(google doc)](https://docs.google.com/document/d/14kPSKfqqil1X6hgMBDiH5gjRkxAuvaPMM8yaD7HWFjE/edit#heading=h.beqz0ajlw8o4)
 - [React×Firebaseでちゃんと開発するときの環境構築手順と解説](https://zenn.dev/tentel/articles/488dd8765fb059)
 - ↑を参考にした（といいつつほぼパクった)。但しnpm→bun
 - Bunの事前[インストール](https://bun.sh/docs/installation)が必要
   - Windowsの場合は再起動しないとパスが通らない

```cmd
bun create vite@latest one-page-maker -- --template react-ts
cd one-page-maker
bun install
bun run dev
NG:bunx storybook init --builder @storybook/builder-vite
npx storybook init --builder @storybook/builder-vite
bun run storybook
bun install -D eslint
bun run lint
```