# Speaking Lab · 英语口语互动课堂

![Speaking Lab](showcase/cover.svg)

[English](README.en.md) · [架构、开发与路线图](DEVELOPMENT.md) · [自动测试](https://github.com/wenjun-uni/speaking-lab/actions/workflows/checks.yml) · **[在线演示](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/speaking-lab/)** · [发布版本](https://github.com/wenjun-uni/speaking-lab/releases)

一堂可离线运行的双语口语课。教师用投屏页组织活动，学生用自测页练习。公开示例围绕一次公园出行展开，题目、追问、范例和词卡均为替换后的原创演示内容。

![Speaking Lab · 示例画面](showcase/preview.png)

## 运行

下载源码后在现代浏览器中直接打开 HTML。两个页面各自独立，不需要登录、安装扩展、授权麦克风或启动服务器。

| 页面 | 使用场景 | 操作 |
| --- | --- | --- |
| [index.html](index.html) | 课堂投屏 | A 或 B 选择偏好，点开提示、中文或示范，最后进入词义测验 |
| [learner.html](learner.html) | 自主练习 | 按选择查看对应答案，使用计时器，翻转单词卡片 |

先根据偏好说出理由，再练习用 How about 提建议。长题可以先准备一分钟，再计时讲述两分钟。切换题目会重置计时器。页面不录音，也不自动批改或向外传送练习结果。

## 定制与验证

两个文件中的 `const D` 分别放置课堂和个人题库。保留现有字段，按相同结构编辑热身题、口语题和词卡。词义测验至少需要三张不同的词卡。教师页还包含短语练习和课堂总结。

在桌面和手机宽度下可验证选项切换、词卡和个人练习翻面。这里没有学生姓名、老师资料、原课堂记录或原教材内容。

## 相关项目

[Bilingual Caption Player](https://github.com/wenjun-uni/bilingual-caption-player) · [Offline Note Reader](https://github.com/wenjun-uni/offline-note-reader) · [作品目录](https://github.com/wenjun-uni/wenjun-uni)

## 许可范围

本项目的原创代码采用 [MIT 许可](LICENSE)。上游代码、第三方数据、素材和商标分别遵循原有条款。
