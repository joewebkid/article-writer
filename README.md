**English** | [Русский](README.ru.md)

# Article Writer

Research, draft and edit English and Russian articles in Codex. The skill checks sources, preserves the author's voice and includes a built-in Humanizer review. One installation covers both languages.

## Shared installer

[Choose one installation method](https://github.com/joewebkid/codex-skills). Git, Codex CLI, Node.js 22.16+.

```sh
npx github:joewebkid/codex-skills install article-writer --en
```

Write and review English and Russian articles. Humanizer is included.

## Project-specific voices

Copy the [template](references/author-style-template.md) into your project as `author-style.md`. The skill also checks `articles/author-style.md` and `Статьи/author-style.md`. Include the author, genre and two short approved samples. For multiple writers, link to separate author files from the profile or specify one in the request.

> Use $article-writer to lightly edit this column in the project voice. Keep the turn and the last line. Draft only.

Keep private samples out of public repositories. See [two illustrative voices and acceptance checks](references/voice-examples.md).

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
