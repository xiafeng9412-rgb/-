# 个人作品集网站

这是一个静态个人作品集网站，包含全屏封面、顶部导航、作品卡片、AI 作品区、图片展示区、关于区和页脚。图片与文字都可以继续替换成你的真实内容。

## 本地查看

直接在浏览器打开 `index.html` 即可预览；如果希望用本地服务查看，可以在项目目录运行：

```bash
python3 -m http.server 4173
```

然后访问：

```text
http://127.0.0.1:4173
```

## 上传到 GitHub

网站基本搭好后，就可以把代码传到 GitHub。这样代码会存到云端，相当于把网站文件放进一个可以版本管理的“网盘”：

1. 在 GitHub 新建一个仓库。
2. 把本项目关联到远程仓库：

   ```bash
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   ```

3. 推送当前分支：

   ```bash
   git push -u origin HEAD
   ```

4. 后续每次修改后，继续执行：

   ```bash
   git add .
   git commit -m "描述这次修改"
   git push
   ```

## 使用 GitHub Pages 发布

如果想让别人通过网址访问这个作品集，可以开启 GitHub Pages：

1. 进入 GitHub 仓库页面。
2. 打开 **Settings** → **Pages**。
3. 在 **Build and deployment** 中选择当前分支，例如 `main` 或 `work`。
4. 保存后等待 GitHub 生成访问地址。

发布后，`index.html` 会作为网站首页打开。

## 后续怎么改

你可以继续用自然语言告诉 AI 工具想改什么，例如：

- “把首页标题改成我的名字。”
- “把作品卡片增加到 6 个。”
- “把 AI 作品区换成我本地文件夹里的图片。”
- “加一个联系表单。”
- “让卡片动效更明显一点。”

AI 工具会根据你的描述继续修改 HTML、CSS 或 JavaScript。
