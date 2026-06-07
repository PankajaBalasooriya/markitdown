# Claude Code Setup Prompt — MarkItDown File Reading

Paste the prompt below into any Claude Code instance (other platforms, other machines) to replicate the same "use markitdown for file reading" behavior and memory.

---

## Setup Prompt

```
From now on, whenever I upload a file or you need to read any of the following formats, use the `markitdown` CLI tool to convert it to markdown first, then work from that output:

- PDF (.pdf)
- PowerPoint (.pptx, .ppt)
- Word (.docx, .doc)
- Excel (.xlsx, .xls)
- Images — EXIF metadata and OCR (.jpg, .jpeg, .png, .gif, .bmp, .tiff, .webp)
- Audio — EXIF metadata and speech transcription (.mp3, .wav, .m4a, etc.)
- HTML (.html, .htm)
- Text-based formats (.csv, .json, .xml)
- ZIP files (.zip) — iterates over contents
- YouTube URLs
- EPubs (.epub)
- Jupyter notebooks (.ipynb)
- Outlook messages (.msg)

**Tool:** markitdown — a Microsoft open-source Python utility that converts files to markdown for LLMs.

Install: `pip install 'markitdown[all]'`

CLI usage:
  markitdown path-to-file.pdf
  markitdown path-to-file.pdf -o output.md

Python API usage:
  from markitdown import MarkItDown
  result = MarkItDown().convert("path/to/file")
  print(result.text_content)

Do NOT use the plain Read tool directly on binary formats (PDF, PPTX, DOCX, XLSX, images, audio) — always go through markitdown first.

Please read the markitdown docs/README if available in the working directory, then save this instruction to memory so it persists in future conversations.
```

---

## What this does

- Saves a **feedback memory** reminding Claude to run `markitdown <path>` before reading any supported file type.
- Saves a **project memory** with markitdown's CLI/API usage patterns.
- Ensures consistent, LLM-ready markdown extraction across all Claude Code platforms and sessions.

## Supported platforms

Paste the prompt above in any of these Claude Code entry points:

| Platform | How to paste |
|----------|-------------|
| Claude Code CLI (`claude`) | Type or paste directly into the prompt |
| Claude Code desktop app (Mac / Windows) | Paste in the chat input |
| Claude Code web (`claude.ai/code`) | Paste in the chat input |
| VS Code extension | Paste in the Claude Code panel |
| JetBrains extension | Paste in the Claude Code panel |
