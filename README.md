# Arbor for Windows

Arbor is a coding agent for Windows. You write what you want, and an AI model reads your project's files, edits them and runs the commands. Each session has its own model.

**This is the place to report problems and suggest features for the Windows app. Its source code is not public, so you won't find it here.**

<p dir="rtl">هنا تبلّغ عن مشكلات Arbor لنظام Windows وتقترح المزايا، ويمكنك الكتابة بالعربية. الكود المصدري لنسخة Windows غير منشور.</p>

[Report a problem](https://github.com/Alihkhawaher/arbor-app/issues/new?template=problem.yml) ·
[Suggest a feature](https://github.com/Alihkhawaher/arbor-app/issues/new?template=feature.yml) ·
[See what others wrote](https://github.com/Alihkhawaher/arbor-app/issues?q=is%3Aissue)

**Do you use Arbor inside VS Code, in the browser or in the terminal?** That version has [its own repository](https://github.com/Alihkhawaher/Arbor), with its source code. Please report its problems [there](https://github.com/Alihkhawaher/Arbor/issues).

## Download

[Arbor on technlov.com](https://technlov.com/applications/arbor?lang=en) has the installer. The version for VS Code is in it too.

It is an early version, and you may find faults. Use it on a copy of your files, or on a project tracked in Git.

The file is signed with Technlov's own certificate, which Windows doesn't recognise, so Windows may warn you about an unknown publisher. The page shows the file's SHA-256, so you can check that you have our file.

## What it does

- **Several sessions at the same time**, each with its own model
- **Asks first:** *Auto* asks before it changes something, *Bypass* asks far less, and *Secure* keeps to the project folder
- **Plan:** the model reads and proposes, and changes nothing until you agree
- **A browser beside the chat:** you see the page the model works on, and can click and type in it too
- **GitHub in the same window:** changed files, commits, pull requests and their checks
- **Arabic, English and code** in one line, each in its direction. Arbor's own menus are in English.

[What changed in each version](https://technlov.com/applications/arbor/whats-new?lang=en)

## What it needs

- Windows 10 or 11, 64-bit
- A model: a model server of your own, or a key from a provider, which charges you for use at its own rates. Models aren't included.

## Report or suggest

1. Look through the [issues](https://github.com/Alihkhawaher/arbor-app/issues?q=is%3Aissue) first. If yours is there, add what is different for you.
2. If not, [report a problem](https://github.com/Alihkhawaher/arbor-app/issues/new?template=problem.yml) or
   [suggest a feature](https://github.com/Alihkhawaher/arbor-app/issues/new?template=feature.yml). You need a GitHub account. English and Arabic are both fine.

Everybody can read an issue. Please don't post chats, keys, passwords or private files.

No GitHub account, or something that isn't for everybody? [Write to Technlov](https://technlov.com/contact).

## Your data

Your sessions are kept in a folder on your PC. What you write goes to the model you choose. Web search is on from the start and sends the words of the
search, or the address of the page to read, to Exa and Firecrawl. You can turn it off.

## Security

Please report a security problem in private: [how to do that](SECURITY.md).

## License

Free to use, including at work, under [PolyForm Shield 1.0.0](LICENSE.txt), but not to offer a product that competes with Arbor.
Some parts are under Apache 2.0. The full text is in [LICENSE.txt](LICENSE.txt), and the work of others is named in [NOTICE](NOTICE) and [THIRD-PARTY.txt](THIRD-PARTY.txt).

---

Made by [Technlov](https://technlov.com). Our model server has a place of its own: [Omni Server](https://github.com/Alihkhawaher/omni-server).
