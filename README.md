# sotaleg

sotaleg is a Python translation file validator; a config file says how to validate.

## Overview

When a product ships in several languages, the string tables drift. Someone adds a button label in English and forgets the others. A translator drops a placeholder, and the app prints a raw `{name}` or crashes on the spot. sotaleg compares each language against your source language and lists what does not match, before a user in another country finds it for you.

Run it whenever new strings land. It reads the tables, prints its findings and changes nothing.

## Installation

Copy the file named `sotaleg` into a folder on your path and set it to executable. If you want to build from source, that gives you one binary you can copy in the same way.

## Usage

Compare every language in a folder against English:

```bash
sotaleg locales/ --source en
```

Check only French and German while you work on them:

```bash
sotaleg locales/ --source en --only fr,de
```

## Options

Team rules live in `.sotalegrc`. A flag given at the prompt replaces the stored value.

| Option | What it does |
|---|---|
| `--source CODE` | names the language treated as the original |
| `--only LIST` | limits the run to the listed languages |
| `--ignore KEY` | skips a key that is meant to differ |
| `--batch-size N` | keys handled per round, no more than 1000 items |
| `--timeout N` | seconds before the run stops, 10 by default |
| `--port N` | local port, 44810 by default |

A short settings file is enough:

```
source = en
ignore = brand.tagline, legal.notice
```

## Exit codes

- `0` is ok. Every table matches the source.
- `1` means problems were found and listed.
- `7` means bad input, such as a table that will not parse.

Add the command to your build so a `1` blocks the merge.

## Example output

```
locales/fr.json
  missing      checkout.pay_now
  placeholder  greeting.hello   expects {name}, has {nom}
locales/de.json
  empty        errors.timeout
  extra        menu.old_promo
4 findings in 2 languages
```

Fix placeholders first. A missing label often falls back to English and merely looks odd, but a wrong placeholder can break the screen.

## Limitations

sotaleg checks structure, not language. It cannot tell you that a phrase is rude, stiff or simply wrong, and it will happily accept English text pasted into the French table. A human reader is still needed for that.

It does not measure how long a label will be on screen, so a correct German word may still overflow its button. It also cannot find strings that were hard-coded in your pages and never made it into a table at all.

Plural rules vary a great deal between languages. Some need more forms than the source has, and those extra keys may be reported as unexpected. List them under `ignore` once you have confirmed they are wanted. Large projects are processed in several rounds, so expect a slightly longer wait there.

Review the ignore list now and then. A key that was skipped for a good reason last year may have changed since, and a skipped key is never checked again. When a translator sends new work, run the check before you thank them, while their questions about each string are still easy to answer.

Start small on a big project. Pick the two languages that most of your users read, clear their findings, and only then widen the run. A short report gets fixed; a report with hundreds of lines gets closed and forgotten. Note who owns each language, so a finding reaches someone who can act on it. When the list is empty, make the check a required step, and it will stay that way.

Your future releases will be calmer for it.
