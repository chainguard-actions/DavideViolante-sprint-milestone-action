<!-- markdownlint-disable -->

# Hardening Report: DavideViolante--sprint-milestone-action/v2.1.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **DavideViolante--sprint-milestone-action/v2.1.4** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 31dba41..1e780d0 100644
--- a/action.yml
+++ b/action.yml
@@ -17,4 +17,5 @@ outputs:
     description: 'Milestone due on'
 runs:
   using: 'node12'
-  main: 'dist/index.js'
\ No newline at end of file
+  main: 'dist/index.js'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

The previous harden only added a trailing newline at the end of action.yml. That isn't a security change. I re-applied it so this version matches the last one. The manifest has no uses:, run: steps or expressions, so there is nothing else to harden in it. It still declares the node12 runtime as upstream does; I left that unchanged.

