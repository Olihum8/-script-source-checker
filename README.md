# Script Source Checker

Script Source Checker is an open-source browser tool in development for independent documentary creators and video editors. It will help editors track which claims in an AI-assisted script have been checked against a source and which still need review.

## Why this project exists

When a script goes through several drafts, it's easy to lose track of where a date, name, or quote came from. A list of links at the end of the draft can make it hard to tell which source supports each line. This project gives every claim its own source and review status.

## What the first version will do

1. Record a claim exactly as it appears in the script.
2. Attach a source link and note the page number, timestamp, or passage to check.
3. Mark the claim as **Needs review**, **Supported by source**, or **Needs correction**.

The editor reads the source and assigns the status. For example, if a draft gives an exact date and the source confirms only the month, the editor can flag the line for correction before recording.

## Try the prototype

[Open Script Source Checker](https://olihum8.github.io/-script-source-checker/)

1. Paste one claim from your script.
2. Add the source URL and a page number, timestamp, or note so you can find the evidence again.
3. Choose a review status. Use **Edit claim** to update it after checking the source.

Claims are saved in the browser you use. Keep a separate copy of important research.
## Project files

- [`index.html`](index.html) contains the browser tool.
- [`FACT_CHECKING_GUIDE.md`](FACT_CHECKING_GUIDE.md) walks through checking and correcting a claim using a public source.

## Contributing

Try the tool with a claim from a documentary script. If a step is unclear or something breaks, describe what you tried, what you expected, and what happened in [GitHub Issues](https://github.com/Olihum8/-script-source-checker/issues).

If you have a new worked example or an improvement to the guide or tool, open a pull request. Use public sources or fictional examples in anything you post.
[MIT](LICENSE)
