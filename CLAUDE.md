# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Zero to Hero PM is a self-contained educational web app teaching product management through 13 interactive modules and a final quiz assessment. Built with vanilla HTML, CSS, and JavaScript — no frameworks, no dependencies, no build system.

## Running Locally

```bash
# Any static file server works. Examples:
python -m http.server 8000
npx http-server .
# Or just open index.html directly in a browser
```

No install, build, or compile step required. Deploy by serving the two files from any static host.

## Architecture

The entire app is two files:

- **index.html** (~173 KB) — Contains all HTML, CSS (~2500 lines in `<style>`), and JS (~150 lines inline). Houses 13 course modules + welcome + assessment as `<section class="module">` elements, shown/hidden via JS.
- **quiz-questions.js** (~37 KB) — Exports `window.quizQuestions`, an array of 80 question objects (8 per category × 10 categories). Each has `cat`, `q`, `opts` (4 choices), and `answer` (correct index).

### Navigation

Client-side routing via `goTo(id)` — hides all `.module` sections, shows the target, updates sidebar active state, tracks visited modules in a `Set`, and updates the progress bar. Sidebar links use `data-mod` attributes.

### Quiz System

`submitQuiz()` collects radio selections, validates against `window.quizQuestions[i].answer`, calculates per-category scores, and renders a color-coded results grid.

### CSS Theming

All colors/spacing use CSS variables on `:root` — `--primary` (#1a1a2e), `--accent` (#e94560), `--accent2` (#0f3460), `--success`, `--warning`, `--sidebar-w` (280px). Responsive breakpoint at 900px switches to hamburger menu.

## Content Patterns

### Module Template

Every module follows this structure:
```html
<section class="module" id="modN">
  <div class="module-header">
    <div class="mod-num">Module N</div>
    <h1>Title</h1>
    <p class="subtitle">Description</p>
  </div>
  <!-- content -->
  <div class="nav-buttons">
    <button onclick="goTo('modPrev')">← Previous</button>
    <button onclick="goTo('modNext')">Next →</button>
  </div>
</section>
```

### Card Variants

`.card` is the base container. Variants: `.card.brew` (BrewRight examples), `.card.exercise` (practice), `.card.success` (takeaways), `.card.warning` (anti-patterns), `.card.blue` (frameworks), `.card.highlight`.

### Running Example

All modules illustrate concepts through **BrewRight**, a fictional coffee chain building a mobile ordering app, with recurring characters Maya (PM), Jordan (Designer), Alex (Tech Lead).

## Adding Content

- **New module**: Add `<section class="module" id="modN">` to index.html, add sidebar link with `data-mod="modN"`, update the `modules` array in the JS.
- **New quiz questions**: Append objects to the array in quiz-questions.js with `{cat, q, opts, answer}`. Quiz renders dynamically.
