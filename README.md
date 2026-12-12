# 数字孪生 3D 作品集

线上地址

https://likuigu.github.io/-

## 修改项目文字

打开 `projects.json`，点击 GitHub 页面右上角的铅笔按钮。

可以修改：

- title 项目标题
- description 项目说明
- tools 使用工具
- metrics 项目成果
- type 项目分类

保存并提交后，GitHub Pages 会自动部署。

## 添加新项目

复制 `projects.json` 中的一条记录，修改 slug，并上传对应素材。

例如：

```json
{
  "slug": "model-03",
  "type": "model",
  "title": "新的设备建模项目",
  "description": "项目说明",
  "tools": "Blender · Substance",
  "cover": "assets/model-03-cover.jpg",
  "process": "assets/model-03-process-01.jpg",
  "video": "assets/model-03-demo.mp4",
  "metrics": ["项目成果", "性能表现", "个人贡献"]
}
```

## 上传素材

进入 `assets` 文件夹，选择 Add file 和 Upload files。

简历文件名固定为：

`assets/resume.pdf`

素材准备好后，上传文件并提交即可。