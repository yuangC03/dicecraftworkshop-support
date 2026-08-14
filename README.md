# 骰境工坊公开支持站

这是《骰境工坊 / Dicecraft Workshop》的纯静态双语隐私与技术支持站。它不依赖React Native、Expo、Node服务器或数据库，不包含JavaScript、Cookie、统计、追踪器、第三方字体、CDN或外部图片。

## 页面

- `/index.html`：首页
- `/privacy/index.html`：隐私政策
- `/support/index.html`：技术支持
- `/404.html`：未找到页面
- `/styles.css`：全部本地样式

## Windows新手部署到GitHub Pages

1. 如果尚无GitHub账号，先自行决定是否注册；本项目不会代为注册或登录。
2. 在GitHub创建一个名为`dicecraftworkshop-support`的公开仓库。
3. 将本`support-site`目录内的文件和子目录上传到仓库根目录。仓库根目录应直接看到`index.html`，不要再套一层`support-site`文件夹。
4. 打开仓库的 **Settings → Pages**。
5. 在Build and deployment中选择从分支部署，分支选择`main`，目录选择`/(root)`并保存。
6. 等待GitHub Pages显示部署完成。
7. 打开以下页面实际测试：
   - `https://yuangc03.github.io/dicecraftworkshop-support/privacy/`
   - `https://yuangc03.github.io/dicecraftworkshop-support/support/`
8. 把最终公开URL填入App Store Connect的Privacy Policy URL与Support URL，并同步更新项目发布文档。

当前项目中的候选占位地址不是已上线网址：

- 首页：`https://yuangc03.github.io/dicecraftworkshop-support/`
- 隐私政策：`https://yuangc03.github.io/dicecraftworkshop-support/privacy/`
- 技术支持：`https://yuangc03.github.io/dicecraftworkshop-support/support/`

请勿在确认页面已公开可访问前向App Store提交这些地址。
