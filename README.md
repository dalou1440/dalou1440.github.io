# 搭楼（1440 Amsterdam 住户专属）

1440 Amsterdam 住户专属：二手闲置、拼车、拼单、快递、转租/短租。

- **网址**：https://dalou1440.github.io/
- **发到群里的链接要带邀请码**：`https://dalou1440.github.io/?k=你的邀请码`
  住户点这个链接直接进入，不用注册、不用输任何东西；没带邀请码的链接会让人手动输入一次。

## 目录

- 根目录（`index.html`、`assets/`、`static/`）：打包好的网页，GitHub Pages 直接发布这里
- 源代码（uni-app + Supabase）和数据库结构 `schema.sql` 单独保存，不在这个仓库里

## 更新网站

用源代码打包后，把新的 `index.html` 和 `assets/` 上传到仓库根目录覆盖即可。

## 管理

- 换邀请码：Supabase → Table Editor → `settings` 表 → `invite_code`（已经加入的人不受影响）
- 删帖 / 移除某人：Supabase → Table Editor 里删对应的行
