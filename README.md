# Anti-AI Tone

去掉选题、大纲和口播里的人机感。

写的时候容易出现两种问题：句子工整得像在念稿，或者整篇在汇报「我今天干了什么」。这个 skill 用来把稿子写成能照着做的步骤，读起来像对面有人在说话。

## 安装

把下面这段发给 Codex：

```text
请从这个 GitHub 仓库安装插件，并启用 anti-ai-tone：
https://github.com/hanpangzi-z/anti-ai-tone
```

安装完成后，建议新开一个对话，让 skill 列表重新加载。也可以直接调用：

```text
$anti-ai-tone 把这篇口播改成人话。先对照仓库 examples 里的写法，不像人话就整句重写，不要只在旧句上换词。
```

## 它会管哪些事

- 先看手里有多少能讲清楚的内容，再决定片子长短，不要靠空话凑时长
- 先立观众能照着做的步骤，再拿自己的经历当例子，不要写成工作日记
- 标题避开公文和黑话，改成具体的人、事和冲突
- 正文按人说话的顺序写，少用排比、对称句和段尾反复总结
- 每一段都要交出可照抄的抓手，听完知道下一步怎么做

完整规则在 [`skills/anti-ai-tone/SKILL.md`](skills/anti-ai-tone/SKILL.md)。

## 改写示例

仓库里有一组开场和标题的前后对照，见 [`examples/opening-rewrite.md`](examples/opening-rewrite.md)。

## 和「挑信源」的关系

选题要不要做、信源够不够，用另一个独立项目：[source-filter](https://github.com/hanpangzi-z/source-filter)。这个仓库只负责把已经决定要写的内容写成个人话。

## 开源协议

[MIT License](LICENSE)
