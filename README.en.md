# Speaking Lab · A bilingual park outing lesson

![Speaking Lab](showcase/cover.svg)

[简体中文](README.md) · [Architecture & roadmap · 中文](DEVELOPMENT.md) · [Checks](https://github.com/wenjun-uni/speaking-lab/actions/workflows/checks.yml) · **[Try it online](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/speaking-lab/)** · [Releases](https://github.com/wenjun-uni/speaking-lab/releases)

Run an offline English speaking lesson with separate teacher and learner pages. The sample prompts, follow-up questions and word cards all use a park outing theme.

![Speaking Lab · Sample session](showcase/preview.png)

## Start the lesson

Download and extract the repository. Open either file directly in a modern browser. No server, account, microphone or extension is required.

| Page | Activity |
| --- | --- |
| [Classroom display](index.html) | Choose A or B, reveal hints and examples, then run the vocabulary quiz. |
| [Individual practice](learner.html) | Review a model answer, start the timer and flip word cards. |

Ask learners to explain a preference and suggest an activity with “How about …?” For a longer answer, allow one minute to prepare and two minutes to speak. Switching questions resets the timer.

## Customize

Edit `const D` in each page separately. Preserve the fields for warm-ups, speaking questions and vocabulary. Keep at least three distinct cards for the quiz. Use your own lesson material. Practice runs entirely on the device without recording, grading or transmitting answers.

## Related projects

[Bilingual Caption Player](https://github.com/wenjun-uni/bilingual-caption-player) · [Offline Note Reader](https://github.com/wenjun-uni/offline-note-reader) · [All projects](https://github.com/wenjun-uni/wenjun-uni)

## License

[MIT](LICENSE) applies to the original code contributed here. Upstream code, third-party data, assets and trademarks retain their own terms.
