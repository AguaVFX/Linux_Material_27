# Session 5: Text Processing

[Session Slides](https://github.com/Open-Source-Community/Linux_Material_27/blob/master/Beginners/session5/Text%20Processing%20Slides.pdf)


A very simple overview of processing text from the Linux terminal.

## What is text processing?
Using tools or scripts to extract, transform, or analyze text. It makes working with big files like logs and configs faster and less error-prone.

## 1. grep: search text
Searches files for lines that match a text or pattern.
```bash
grep [option] 'pattern' file
```
Tip: use single quotes `'...'` when writing patterns, so the shell doesn't change them.

## 2. Regex: pattern matching
Regular expressions (regex) are patterns used to search, find, and manipulate text. Tools like `grep` and `sed` use them.

Main versions:
- **BRE**: Basic Regular Expressions (the default in `grep` and `sed`)
- **ERE**: Extended Regular Expressions (easier to write, `grep -E`)
- **PCRE**: Perl-Compatible Regular Expressions (advanced, `grep -P`)

Main building blocks:
- **Anchors:** `^` start of line, `$` end of line
- **Repetition:** `.` any character, `*` zero or more, `+` one or more, `?` zero or one, `{n,m}` a number range
- **Alternation:** match one pattern OR another
- **Character classes:** `[abc]`, `[1-8]`, `[^abc]`, `[[:digit:]]`
- **Grouping and capturing:** treat part of a pattern as one unit and reuse it later (`\1`, `\2`)

## 3. sed: stream editor
Edits text without opening the file. It is most often used for find and replace.
```bash
sed 's/old/new/' file
```
It can also delete lines, insert lines, and search like `grep`.

## 4. Basic text manipulation commands
- **cut**: extract specific columns or characters from each line
- **sort**: arrange lines in order
- **uniq**: remove duplicate lines (usually used after `sort`)

They can be chained together with pipes:
```bash
cut -d ',' -f 3 file.csv | sort | uniq
```
## Cool video to watch 🥸

- [UTF-8 Explained Simply](https://youtu.be/vpSkBV5vydg?i=OzUMiv63R0Spna46)
