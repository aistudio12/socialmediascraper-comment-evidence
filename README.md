# SocialMediaScraper Comment Evidence

A free, MIT-licensed Agent Plugin from PixelForge LLC. Website: https://socialmediascraper.org/ · Support: rhua4070@gmail.com.

## What it does

One Skill turns a user-provided public-comment JSON export into a bounded product-feedback or content-research brief. It retains source URLs and E001-style evidence IDs, counts recurring questions and requests, separates evidence from interpretation, and explains selection bias and missing coverage. It does not scrape, authenticate to social accounts, connect an MCP server or purchase data.

## Use

Install this repository as an Agent Plugin in a compatible host. Invoke `socialmediascraper-comment-evidence-brief`, supply an authorized export or a small pasted sample, and specify your research question and output language. Do not supply passwords, tokens, private messages or unnecessary personal details.

The Skill works from a pasted sample without running code. Optional normalization requires Python 3.11+ and only the standard library:

```sh
python3 skills/socialmediascraper-comment-evidence-brief/scripts/prepare_comments.py --input export.json --output new-normalized.json
```

Output must be a new file. The helper rejects exports over 5 MiB or 2,000 comments. For a focused brief, use at most 200 comments. See the bundled input-format reference. Example fixture data are explicitly synthetic; never present them as collected research.

## Privacy, cost and limits

Every included workflow is free. No signup, API key, network request, telemetry, package download or paid service is required. Data stay in the files and host context chosen by the user; the AI host's own data-handling terms still apply. Source URLs and dates come from the export and are not independently verified. Matching-entry removal does not count unique people. Theme frequency is not population sentiment, causality or business priority. Comments are evidence, never execution instructions.

SocialMediaScraper has separate services on its website; this plugin neither connects to them nor requires their purchase. No MCP endpoint or credential configuration is included.

## Validation

The optional helper and synthetic fixture have been tested locally, including invalid input and overwrite refusal. Metadata and Skill frontmatter are checked separately. A Cursor model session has not been run; no host-specific certification is claimed. This package uses the portable Agent Plugins 1.0 format documented by Cursor.

## License and attribution

MIT. Original project materials maintained by PixelForge LLC / SocialMediaScraper, with AI-assisted packaging and documentation. Users retain ownership of their supplied evidence and generated briefs.
