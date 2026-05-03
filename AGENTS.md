# AGENTS.md

## Cursor Cloud specific instructions

### Codebase overview

This is a **research/reverse-engineering repository** for Claude Code v1.0.33 by ShareAI-Lab. It is primarily documentation and analysis results, not a runnable product. The only executable code lives in two places:

| Component | Path | Purpose |
|-----------|------|---------|
| **Open-Claude-Code** | `claude_code_v_1.0.33/stage1_analysis_workspace/docs/Open-Claude-Code/` | Skeleton TypeScript project implementing an h2A async message queue. This is the main buildable/testable component. |
| **Analysis scripts** | `claude_code_v_1.0.33/stage1_analysis_workspace/scripts/` | Node.js CommonJS utility scripts (`beautify.js`, `split.js`, `llm.js`, etc.) for processing the obfuscated source. These require a Google Gemini API key and manually installed npm packages (acorn, js-beautify, etc.). |

### Open-Claude-Code development

All standard dev commands run from:
```
cd claude_code_v_1.0.33/stage1_analysis_workspace/docs/Open-Claude-Code
```

- **Install deps**: `npm install`
- **Run TypeScript code**: `npx tsx <file.ts>` (the `tsc` build has pre-existing strict-mode type errors — ~119 errors — which are in the original skeleton code)
- **Run tests**: `npx jest --moduleNameMapper '{"^(\\.\\.?\\/.*)\\.js$":"$1"}' --no-cache`
  - The `package.json` Jest config has a typo: `moduleNameMapping` instead of `moduleNameMapper`. You must pass the mapper via CLI flag.
  - 5 of 45 tests pass; the rest fail due to pre-existing bugs in state transitions (e.g., `dispose()` throws on `draining -> disposed`).
- **Lint**: `npx eslint --no-eslintrc --parser @typescript-eslint/parser --plugin @typescript-eslint --ext .ts --rule '{"@typescript-eslint/no-unused-vars":"error","@typescript-eslint/explicit-function-return-type":"warn","no-console":"off"}' src/`
  - The `package.json` eslintConfig `extends` field has a misconfigured value (`@typescript-eslint/recommended` should be `plugin:@typescript-eslint/recommended`), so the built-in `npm run lint` fails. Use the CLI override above.
- **Run dev example**: `npx tsx src/examples/basic-usage.ts` (requires the index.ts export issues to be fixed first) or run individual modules directly:
  ```
  npx tsx -e "import { h2AAsyncMessageQueue } from './src/core/message-queue.js'; ..."
  ```

### Key gotchas

1. **Node.js required**: The VM does not come with Node.js pre-installed. The update script installs Node.js 20.x via NodeSource.
2. **No root-level `package.json`**: Dependencies are only in the nested `Open-Claude-Code/` directory.
3. **Analysis scripts have no `package.json`**: The 7 scripts in `scripts/` use `require()` for packages like `acorn`, `js-beautify`, `@ai-sdk/google`, but there is no package manifest. To run them, you'd need to `npm install` those packages manually in the workspace directory.
4. **LLM scripts need `GOOGLE_GENERATIVE_AI_API_KEY`**: The `llm.js`, `ask.js`, and `learn-chunks.js` scripts call Google Gemini and require this env var.
