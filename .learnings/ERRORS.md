# Errors

## [ERR-20260131-001] moltbot_polish_cycle (OpenAI API 429)

**Logged**: 2026-01-31T08:34:54Z  
**Priority**: high  
**Status**: pending  
**Area**: infra

### Summary
OpenAI Responses API returned HTTP 429 (rate limit) during overnight polish cycle.

### Error


### Context
- Repo: /home/anboas/clawd/Whitepaper
- Command: python3 scripts/moltbot_polish_cycle.py --repo anboas/Whitepaper --paper agentic-force-creation --max_fixes 6
- Endpoint: https://api.openai.com/v1/responses

### Suggested Fix
- Add retry w/ exponential backoff + jitter on 429 in scripts/moltbot_polish_cycle.py.
- Optionally cap max wait (e.g., 60-120s) to keep cron runs bounded.
- Consider using a cheaper/faster model at night or reducing request frequency.

### Metadata
- Reproducible: unknown (depends on rate limit window)
- Related Files: scripts/moltbot_polish_cycle.py
- Tags: openai, rate-limit, cron

---

## [ERR-20260201-001] autonomy-error-logging

**Logged**: 2026-02-01T01:35:41.437804+00:00  
**Priority**: medium  
**Status**: pending  
**Area**: infra

### Summary
Bash heredoc was malformed while appending JSONL error logs, causing an unnecessary command failure.

### Error
```
/bin/bash: warning: here-document delimited by end-of-file (wanted `PY`)
NameError: name 'PY' is not defined
```

### Context
- Intended to append a JSON line to `logs/moltbot-autonomy/errors.jsonl` after an autonomy run failure.
- Used `python3 - <<'PY' ... PY >> file` inside a longer bash command; delimiter placement/quoting was wrong.

### Suggested Fix
Use a single `python3 -c` that opens the file in append mode, or ensure the heredoc delimiter is on its own line with no trailing whitespace, and avoid mixing heredoc with output redirection.

### Metadata
- Reproducible: yes
- Related Files: logs/moltbot-autonomy/errors.jsonl
- Tags: bash, heredoc, logging

---

## [ERR-20261104-001] paper-checkbox-glyph

**Logged**: 2026-11-04T10:25:00-05:00
**Priority**: low
**Status**: resolved
**Area**: docs

### Summary
The shared paper preamble does not load a package that defines `\square`, so math-style checklist bullets fail PDF compilation.

### Error
```
! Undefined control sequence.
<recently read> \square
```

### Context
- A draft paper used `\item[$\square$]` for readiness and review checklists.
- The document compiled until the first checklist, then stopped.

### Suggested Fix
Use the preamble-safe `\item[\texttt{[ ]}]` convention for printable checklists, or add a shared checkbox command to the preamble in a separate backwards-compatible change.

### Metadata
- Reproducible: yes
- Related Files: papers/agentic-software-development-reference-design/tex/paper.tex
- Tags: latex, checklist, preamble

### Resolution
- **Resolved**: 2026-11-04T10:25:00-05:00
- **Notes**: Replaced the unsupported glyph with a text checkbox that requires no additional package.

---

## [ERR-20261104-002] local-qpdf-unavailable

**Logged**: 2026-11-04T10:29:00-05:00
**Priority**: low
**Status**: resolved
**Area**: infra

### Summary
Local PDF linearization could not run because `qpdf` is not installed on the workspace host.

### Error
```
/bin/bash: qpdf: command not found
```

### Context
- The paper PDF had already compiled successfully with embedded fonts and extractable text.
- CI explicitly installs `qpdf` before its PDF optimization step, but the local host does not.

### Suggested Fix
Treat local linearization as optional. Run the repository CI for release artifacts, or install `qpdf` only when local optimized delivery is required.

### Metadata
- Reproducible: yes
- Related Files: .github/workflows/build-papers.yml
- Tags: pdf, qpdf, local-build

### Resolution
- **Resolved**: 2026-11-04T10:29:00-05:00
- **Notes**: Kept the valid unoptimized local PDF for draft review; no publication was attempted.

---
