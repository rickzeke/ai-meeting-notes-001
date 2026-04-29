# AI会议笔记 — Paste → Structured Summary

## Concept
Pure frontend tool: paste meeting transcript text → AI generates structured summary (action items, key decisions, timeline). No backend, no API key needed (demo mode with template matching).

## Features
- Text input with paste detection
- AI summary generation (template-based for demo, extensible to real AI)
- Structured output: Summary, Key Decisions, Action Items (who/what/when), Timeline
- Export: Copy as Markdown / Download
- History: localStorage saves recent summaries
- Clean, professional UI

## Tech
- Single HTML file
- Tailwind CSS via CDN
- localStorage for history
- No build step