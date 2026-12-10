# 搭楼（1440 Amsterdam 住户专属）

1440 Amsterdam 住户专属：二手闲置、拼车、拼单、快递、转租/短租。

- **网址**：https://fengabing0207-oss.github.io/linli1440/
- **发到群里的链接要带邀请码**：`https://fengabing0207-oss.github.io/linli1440/?k=你的邀请码`
  住户点这个链接直接进入，不用注册、不用输任何东西；没带邀请码的链接会让人手动输入一次。

## 目录

- 根目录（`index.html`、`assets/`、`static/`）：打包好的网页，GitHub Pages 直接发布这里
- `app/`：源代码（uni-app + Supabase），说明见 `app/README.md`
- `app/supabase/schema.sql`：数据库结构，在 Supabase 的 SQL Editor 里运行

## 更新网站

```bash
cd app
npm install        # 第一次
sh deploy.sh       # 打包并复制到根目录
cd .. && git add -A && git commit -m "更新" && git push
```

## 管理

- 换邀请码：Supabase → Table Editor → `settings` 表 → `invite_code`（已经加入的人不受影响）
- 删帖 / 移除某人：Supabase → Table Editor 里删对应的行
