# Resume commands

This project uses [mikepqr/resume-markdown](https://github.com/mikepqr/resume-markdown),
a tool for writing a resume in Markdown, styling it with CSS, and generating
HTML and PDF output.

## Requirements

- Python 3.9 or newer, or `uv`
- Google Chrome or Chromium for PDF generation

## Install

Run directly with `uv`:

```powershell
uvx resume-markdown
```

Or install the command with `uv` or `pip`:

```powershell
uv tool install resume-markdown
pip install resume-markdown
```

## Initialize a new resume

Run this in a directory where you want the starter files created:

```powershell
resume-markdown init
```

Or run it without installing:

```powershell
uvx resume-markdown init
```

This creates `resume.md` and `resume.css`. This repository already has those
files, so initialization is only needed for a new project.

## Build the resume

Generate HTML and PDF from the default `resume.md` and `resume.css`:

```powershell
resume-markdown build
```

Or use `uvx`:

```powershell
uvx resume-markdown build
```


Build PDF only:

```powershell
resume-markdown build --no-html
```

Use a different Markdown input file:

```powershell
resume-markdown build myresume.md
```

If the tool cannot find Chrome or Chromium, provide its executable path
(replace the example with the path on your computer):

```powershell
resume-markdown build --chrome-path="C:\Program Files\Google\Chrome\Application\chrome.exe"
```

The default build creates `resume.html` and `resume.pdf` in the current
directory.
