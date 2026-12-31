# Contributing to botapi-schema

Thank you for helping keep **botapi-schema** accurate!

## Pull Requests Are Not Accepted

The source data and build pipeline are maintained privately, and all files in `dist/` are generated automatically. **Please do not open Pull Requests**, as any manual edits to `dist/` cannot be merged.

## Reporting Issues (Typos, Inaccuracies & Missing Data)

If you spot an error in `dist/latest/` or any `dist/v*/` release, please [open an issue](https://github.com/adasThePrime/botapi-schema/issues/new).

You can report:
- **Typo / Description error**
- **Wrong or missing `type` / `required`**
- **Wrong or missing `bot_api_version` / `deprecation`**
- **Broken `reference`, `link`, or `mention` ID**
- **Formatting UTF-16 offset mismatch**
- **Key-map / inflation mismatch**
- **Missing Bot API data**

### What to Include
1. **Schema Version**: e.g. `v10.5` or `latest`
2. **Entry or Member ID**: e.g. `botapi.Poll.correct_option_id`
3. **Current vs. Expected Value**: the current JSON snippet and what it should be
4. **Official Telegram Docs Link** *(optional)*: e.g. `https://core.telegram.org/bots/api#poll`
