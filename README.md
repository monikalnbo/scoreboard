# 记分板 scoreboard

一个静态页面记分板：加分、减分，每一次操作都留存记录，记录存在 GitHub 云端不丢。

在线使用：https://monikalnbo.github.io/scoreboard/

## 功能

- 当前分数大显示
- 快捷加减：+1 / +5 / −1 / −5
- 自定义数值（正数加分、负数减分）+ 备注
- 每条记录留存：时间、增减、备注、操作后分数
- 撤销上一条；清零需确认
- 导出 / 导入 JSON 备份

## 云端留存（重要）

分数和全部记录存在本仓库的 `data.json` 里。页面通过 GitHub API 读写它：
每次加减分，页面自动把新记录 commit 到仓库，换设备打开页面就能看到，不会丢。

要开启云端留存，需要在页面里填一次你自己的 GitHub Token：

1. 打开 GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
2. Repository access 选 **Only select repositories**，只勾 `monikalnbo/scoreboard`
3. Permissions 里把 **Contents** 设为 **Read and write**，其他都不用开
4. 生成后复制 Token，打开记分板页面，展开「云端留存设置」，粘贴保存

Token 只存在你这台设备的浏览器本地（localStorage），绝不进仓库代码。
没填 Token 时页面是本地模式：能看云端记录，加减分只存本机浏览器。

## 数据存哪

- 云端：本仓库 `data.json`（分数 + 全部记录，每次操作一个 commit，历史可追溯）
- 本地：浏览器 localStorage 做缓存和离线兜底
- 备份：页面底部可导出 JSON，导入可恢复

单文件 `index.html`，无依赖，GitHub Pages 部署。
