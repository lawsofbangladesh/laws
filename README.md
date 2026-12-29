# Laws of Bangladesh (বাংলাদেশের আইন)

<a href="https://laws.sayed.app"><img src="images/cover.png" alt="Laws of Bangladesh, বাংলাদেশের আইন"></a>

**Laws of Bangladesh is a free, searchable, unofficial copy of the acts, ordinances and President's orders of Bangladesh, from 1799 to today.** It covers more than 1,680 laws in 58 volumes, in Bangla or English as published on the official Bangladesh Legal Database (bdlaws.minlaw.gov.bd) of the [Legislative and Parliamentary Affairs Division](https://legislativediv.gov.bd/).

**Read the laws: [laws.sayed.app](https://laws.sayed.app)**

বাংলাদেশের আইন, অধ্যাদেশ ও রাষ্ট্রপতির আদেশ সহজে পড়া ও খোঁজার একটি উন্মুক্ত, বেসরকারি ওয়েবসাইট। ১৭৯৯ সাল থেকে বর্তমান পর্যন্ত ১,৬৮০টির বেশি আইন এখানে আছে।

## Find a law

| Browse | Link |
|---|---|
| By volume | [laws.sayed.app/laws](https://laws.sayed.app/laws) |
| By year | [laws.sayed.app/years](https://laws.sayed.app/years) |
| Full chronological list | [laws.sayed.app/list](https://laws.sayed.app/list) |

Often needed:

- [The Penal Code, 1860](https://laws.sayed.app/laws/act-11)
- [The Code of Criminal Procedure, 1898](https://laws.sayed.app/laws/act-75)
- [The Code of Civil Procedure, 1908](https://laws.sayed.app/laws/act-86)
- [The Evidence Act, 1872](https://laws.sayed.app/laws/act-24)
- [The Contract Act, 1872](https://laws.sayed.app/laws/act-26)
- [কোম্পানী আইন, ১৯৯৪ (Companies Act, 1994)](https://laws.sayed.app/laws/act-788)
- [বাংলাদেশ শ্রম আইন, ২০০৬ (Labour Act, 2006)](https://laws.sayed.app/laws/act-952)
- [তথ্য অধিকার আইন, ২০০৯ (Right to Information Act, 2009)](https://laws.sayed.app/laws/act-1011)

## Get the offline app

The free app downloads all the laws once, then works without internet.

| Device | Download |
|---|---|
| <img src="images/apps/windows.svg" width="18" alt=""> Windows 10 and 11 | <a href="https://apps.microsoft.com/detail/9PN0C9GTFFCK"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="150" alt="Get it from Microsoft"></a><br>or the [installer (`.exe`)](https://github.com/lawsofbangladesh/apps/releases/latest) |
| <img src="images/apps/android.svg" width="18" alt=""> Android 7 and later | [APK](https://github.com/lawsofbangladesh/apps/releases/latest) |
| <img src="images/apps/linux.svg" width="18" alt=""> Linux | [`.deb`, `.rpm` or `.AppImage`](https://github.com/lawsofbangladesh/apps/releases/latest) |
| <img src="images/apps/apple.svg" width="18" alt=""> macOS | [`.dmg` for Apple Silicon or Intel](https://github.com/lawsofbangladesh/apps/releases/latest) |
| <img src="images/apps/google-play.svg" width="18" alt=""> Google Play | Coming soon |
| <img src="images/apps/f-droid.svg" width="18" alt=""> F-Droid | Coming soon |

## Questions

### Is this an official government website?

No. This is an independent project and is not affiliated with the Government of Bangladesh. Every law links to its original page on the official database (bdlaws.minlaw.gov.bd). Check the official text before relying on it. Nothing here is legal advice.

### Where does the text come from, and how often is it updated?

The text is taken from the Bangladesh Legal Database of the Ministry of Law. An automated job checks it every week and proposes the changes for review before they appear on the site.

### Can I use the text in my own project or with an AI tool?

Each law is a plain MDX file in [`laws/`](laws/), named by its number in the official database: `laws/act-11.mdx` is the Penal Code. On the website, add `.md` to a page address to get Markdown, for example [act-11.md](https://laws.sayed.app/laws/act-11.md). An index for AI tools is at [llms.txt](https://laws.sayed.app/llms.txt).

### Can I read the laws offline?

Yes, with the free [Laws of Bangladesh app](https://laws.sayed.app/app) for Windows, Android, Linux and macOS.

### Can an AI assistant search these laws?

Yes. The site has a public MCP server at `https://laws.sayed.app/mcp`, with no account needed. In Claude Code:

```sh
claude mcp add --transport http laws-of-bangladesh https://laws.sayed.app/mcp
```

Steps for other assistants: [laws.sayed.app/connect](https://laws.sayed.app/connect).

### Is there a database I can download?

Yes: [laws.sqlite.gz](https://bdlit.sayed.app/laws.sqlite.gz), a compressed SQLite file with full-text search tables (about 42 MB). It is replaced at the same address when the laws are updated, and its structure may change; see `schema_version` in the `meta` table.

### How do I report a mistake or a missing law?

[Open an issue](https://github.com/lawsofbangladesh/laws/issues) with the page link and what is wrong. Files in `laws/` are generated from the official site, so an edit made directly to them can be overwritten by the next update. See the [contribution guide](contribute.mdx) for other ways to help.

## What is in this repository

| Path | Content |
|---|---|
| `laws/act-*.mdx` | One file per law |
| `laws/volume-*.mdx`, `laws/<year>.mdx` | Lists by volume and by year |
| `list.mdx`, `years.mdx` | Chronological list and list of years |
| `docs.json` | Website menu and settings |

## Author

Made by Abu Sayed: [sayed.app](https://sayed.app). For help, write to [hello@sayed.app](mailto:hello@sayed.app).

## License

The repository is licensed under [Apache 2.0](LICENSE).
