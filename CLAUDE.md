# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

wordAlignment is the translationCore checking tool that aligns target-language words with the original-language (Greek/Hebrew) words of each verse. It is not a standalone app: it is a git submodule at `src/tC_apps/wordAlignment` in translationCore and runs inside that host. The parent repo's `CLAUDE.md` covers the host app.

## Commands

This repo has no `node_modules` of its own. The `package.json` scripts (`npm test`) and `.travis.yml` are legacy (Node 8) and don't work here. Run everything from the translationCore root (`../../..`), which supplies the dependencies:

```bash
# Tests: one file or a folder
npm run test-one -- --watchAll=false src/tC_apps/wordAlignment/src/utils/__tests__/
# Lint: the parent ignores tC_apps by default, so pass --no-ignore. This repo's .eslintrc applies
./node_modules/.bin/eslint --no-ignore src/tC_apps/wordAlignment/src
```

The parent's `npm test` skips `src/tC_apps/`, so this tool's tests only run when you name them. Tests live in `__tests__/` folders next to the code they cover.

Commits go in this submodule (branch off `develop`, PR to `develop`). Afterwards, the parent repo needs its submodule pointer updated.

## Architecture

**Host integration.** `index.js` calls `connectTool('wordAlignment', { localeDir, reducer, api })(Container)` from `tc-tool`. The host passes its own state and helpers in as `props.tc`. Examples: `targetBook`, `projects`, `readProjectDataSync`, `writeProjectData`, and `resourcesReducer` (which holds lexicons). This tool's own Redux state lives under `state.tool`.

**`src/Api.js`** (extends `ToolApi`) holds the tool's lifecycle and its contract with the host:
- `toolWillConnect` / `toolWillReceiveProps` load each chapter from `alignmentData/<bookId>/<chapter>.json` in the project folder. The data goes through `utils/migrations.js` (`migrateChapterAlignments`) before it reaches the reducers.
- `stateChangeThrottled` saves state. Whenever `state.tool` changes, it rewrites every chapter of the book in the legacy on-disk format (`getLegacyChapterAlignments`).
- Validation (`validateBook` / `_validateChapter` / `_validateVerse`) finds verses whose target text or original-language text no longer matches the saved alignments, then resets or flags them.
- Methods the host or other tools call: `getProgress`, `getInvalidChecks`, `setVerseFinished`, `setVerseInvalid`, and `getGlobalAlignmentMemory`. The last one gathers alignments from the user's other projects with the same target language and resource.

**`src/components/Container.js`** is the main UI. It also runs alignment suggestions: it builds a `wordmap` `WordMap` from alignment memory, then calls `map.predict` on the current verse. The predictions are dispatched with `setAlignmentPredictions`. Drag and drop uses `react-dnd` (`AlignmentGrid`, `AlignmentCard`, `WordCard`, `WordList`).

**Reducers** (`src/state/reducers/`). `index.js` combines the slices and exports selectors that take the full state and pass `state.tool.<slice>` down. The most complex slice is `alignments/`. It stores alignments and suggestions per chapter → verse. `render.js` / `renderedAlignments.js` merge saved alignments with suggestions into the rendered view that the UI shows, and `compile.js` turns that view back into saved alignments. The `checks/`, comments, bookmarks, selections, verseEdit and groups slices hold the check-tracking data that this tool shares with the other checking tools.

**Lexicons.** `utils/lexiconHelpers.js` looks for a lexicon (`ugl`/`uhl`) in the gateway language under the user's resources folder. If that language has none, it falls back to `en`.

**Localization.** Strings are in `src/locale/*.json`. Edit only `English-en_US.json`, then run `npm run locales:wa-copy-missing` from the parent root. That copies new keys to the other languages (see the parent's `.claude/rules/locales.md`), and you commit the result here. Crowdin (`crowdin.yml`) provides the translations.

## Conventions

- Babel 6 with legacy decorators and class properties (see `.babelrc`).
- The code uses 2-space indentation, single quotes and semicolons. Follow the code, not the linter: `.eslintrc` sets `indent` and `quotes` to "warn" with no options, so ESLint wants 4 spaces and double quotes. That's why lint shows thousands of warnings. Only errors matter.
- `react-localize-redux` provides `translate('section.key')`. Use literal keys so the parent's locale scripts can find them.

## warnings

after running tests, the node_modules folder must be removed or hidden since this is a submodule.  Otherwise translationCore will crash at runtime.
