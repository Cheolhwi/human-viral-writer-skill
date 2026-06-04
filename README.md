# Human Viral Writer Skill

中文自媒体写作 skill：先完成文案策划与平台化成稿，再执行去 AI 味处理，让输出更像真人作者写出的中文内容。

## What It Does

- 适配微信公众号、小红书、抖音三类内容。
- 使用 11 个内容洞见维度构思文章、标题和互动钩子。
- 输出备选标题与配图 prompt。
- 成稿后执行 deslop：清理模板句、书面腔、抽象心理、过度排比和空泛升华。

## Install

```bash
npx skills add https://github.com/Cheolhwi/human-viral-writer-skill -y
```

Or clone the repository and copy it into your Codex skills directory:

```bash
git clone git@github.com:Cheolhwi/human-viral-writer-skill.git
mkdir -p ~/.codex/skills
ditto human-viral-writer-skill ~/.codex/skills/human-viral-writer
```

Restart Codex after installation.

## Usage

```text
Use $human-viral-writer 帮我写一篇公众号文章，主题是普通人如何走出长期焦虑。
```

## License

MIT. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
