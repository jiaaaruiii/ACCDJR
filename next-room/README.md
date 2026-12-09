# Next Room

一个关于“梦一般、打破空间规则的房间”的毕业设计概念地图，可交互网页。

每个白色圆点代表一个房间。鼠标悬停在圆点上会出现一个玻璃物体；按顺序点击圆点，一颗金属小球会在沙地上滚动过去，留下沟痕。小球到达后，玻璃物体会化成粉末落入沙中。回到第一个圆点即可闭合一个循环（loop），之后梦境会重新排列，开始下一轮。

## 文件说明

- `index.html`：整个项目（HTML、CSS、JavaScript 都在这一个文件里）
- `.nojekyll`：让 GitHub Pages 按原样提供文件，不做额外处理

## 部署到 GitHub Pages

1. 在 GitHub 上新建一个公开（public）仓库。
2. 把 `index.html` 和 `.nojekyll` 上传到仓库的根目录。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment → Source** 中选择 **Deploy from a branch**。
5. 分支选 `main`，文件夹选 `/ (root)`，点击 **Save**。
6. 等一两分钟，网站地址为 `https://你的用户名.github.io/仓库名/`。

## 注意事项

- 页面会在线加载 three.js（r128，来自 cdnjs）和 Google 字体，所以需要联网。
- 展示时建议使用 Chrome 或 Edge，按 F11（Mac 上按 Ctrl+Cmd+F）进入全屏。
