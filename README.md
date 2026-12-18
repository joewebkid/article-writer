**English** | [Русский](README.ru.md)

# Article Writer

Research, draft and edit English and Russian articles in Codex. The skill checks sources, preserves the author's voice and includes a built-in Humanizer review. One installation covers both languages.

## Installation

With Git and Node.js installed, choose one scope. For the current project, run this from its root.

```sh
npx skills add joewebkid/article-writer -a codex
```

For all projects under your account, use the global option.

```sh
npx skills add joewebkid/article-writer -a codex -g
```

Start a new Codex session and invoke `$article-writer`. If you already have a manual installation, check for duplicates first. Search analytics and publishing require separate access.

## Try it

> `$article-writer` Write a technical post in English from these test results. Include the build and the limits of the test. Keep it as a draft.

> `$article-writer` Edit the attached Russian article in Russian. Preserve my voice, quotations and code. Flag claims that need evidence.

## How editing works

The skill checks the draft against the [26 Humanizer patterns](references/humanizer.md) and applies [Russian language rules](references/russian-editing.md) for Russian prose. It checks numbers, sources and qualifications again after editing. Ask for a review only to get findings without rewriting the article.

[Skill instructions](SKILL.md) · [Humanizer license](LICENSE-Humanizer)
