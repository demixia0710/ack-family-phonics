# 猫头鹰妈妈：-ack 家族拼读练习

这是一个面向 3-6 岁儿童的 HTML5 自然拼读互动网页，主题为 `-ack` 单词家族。

## 页面内容

- 标题：猫头鹰妈妈：-ack 家族拼读练习
- 视频播放器：读取同目录下的 `ack-family.mp4`
- 单词按钮：`back`、`pack`、`rack`
- 互动卡片：点击单词后弹出单词和音标卡片
- 适配：支持手机端浏览器访问

## 文件说明

- `index.html`：网页主文件
- `ack-family.mp4`：教学视频文件，需要放在和 `index.html` 同一个目录下

## 本地预览

直接用浏览器打开 `index.html` 即可预览。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个仓库，例如 `ack-family-phonics`
2. 上传 `index.html`、`README.md` 和 `ack-family.mp4`
3. 进入仓库的 `Settings` -> `Pages`
4. 在 `Build and deployment` 里选择：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. 保存后，GitHub 会生成一个可分享的网址

如果视频文件比较大，GitHub 普通仓库不适合长期存放大视频，可以把视频上传到其他稳定空间，再修改 `index.html` 里的视频地址。
