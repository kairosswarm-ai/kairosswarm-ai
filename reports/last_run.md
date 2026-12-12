# Last run (2026-12-12 08:04 UTC)

## Setup check
- secret `OPENROUTER_API_KEY`: OK
- secret `YT_CLIENT_ID`: OK
- secret `YT_CLIENT_SECRET`: OK
- secret `YT_REFRESH_TOKEN`: OK
- OpenRouter (anthropic/claude-sonnet-5.5): OK
- YouTube auth: OK, channel **Compound Shock** (UCGUCJClqgxEoWc1xwqG4XUQ), subscribers 1
- token scopes: youtube
- comment reply permission: MISSING (probe: 403 {
  "error": {
    "code": 403,
    "message": "Request had insufficient authentication scopes.",
    "errors": [
  )

## Own channel: 40 past Shorts checked, best so far 73 views

## Market research: OK, 20 trending Shorts analysed (see reports/research.md)

## Short 1 (slot 09:00 ET = 2026-12-12T14:00:00Z)
- FAILED: could not produce a verified script: structure: ['Scene 7 narration has 25 words; max 24 per scene. Split it into two scenes.']
```
Traceback (most recent call last):
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/main.py", line 214, in main
    out = make_short(True, publish_at=t, res=res, avoid=made, lessons=lessons); lines += out; done += 1
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/main.py", line 136, in make_short
    script = script_gen.generate(hist, trends=research.summary_for_prompt(res) if res else None,
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/script_gen.py", line 399, in generate
    raise RuntimeError(f"could not produce a verified script: {last_err}")
RuntimeError: could not produce a verified script: structure: ['Scene 7 narration has 25 words; max 24 per scene. Split it into two scenes.']

```

## Short 2 (slot 14:00 ET = 2026-12-12T19:00:00Z)
- FAILED: could not produce a verified script: structure: ['Scene 3 narration has 26 words; max 24 per scene. Split it into two scenes.']
```
Traceback (most recent call last):
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/main.py", line 214, in main
    out = make_short(True, publish_at=t, res=res, avoid=made, lessons=lessons); lines += out; done += 1
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/main.py", line 136, in make_short
    script = script_gen.generate(hist, trends=research.summary_for_prompt(res) if res else None,
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/script_gen.py", line 399, in generate
    raise RuntimeError(f"could not produce a verified script: {last_err}")
RuntimeError: could not produce a verified script: structure: ['Scene 3 narration has 26 words; max 24 per scene. Split it into two scenes.']

```

## Short 3 (slot 18:00 ET = 2026-12-12T23:00:00Z)
- FAILED: could not produce a verified script: structure: ['Scene 1 caption is too long; max 14 words.', "Receipt rows must be short: label <= 20 chars, amount <= 9 chars like $9,212 (bad: ['Days unpaid (hypothetical)', '25']).", "Receipt rows must be short: label <= 20 chars, amount <= 9 chars like $9,212 (bad: ['Days unpaid (hypothetical)', '25'])."]
```
Traceback (most recent call last):
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/main.py", line 214, in main
    out = make_short(True, publish_at=t, res=res, avoid=made, lessons=lessons); lines += out; done += 1
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/main.py", line 136, in make_short
    script = script_gen.generate(hist, trends=research.summary_for_prompt(res) if res else None,
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/kairosswarm-ai/kairosswarm-ai/src/script_gen.py", line 399, in generate
    raise RuntimeError(f"could not produce a verified script: {last_err}")
RuntimeError: could not produce a verified script: structure: ['Scene 1 caption is too long; max 14 words.', "Receipt rows must be short: label <= 20 chars, amount <= 9 chars like $9,212 (bad: ['Days unpaid (hypothetical)', '25']).", "Receipt rows must be short: label <= 20 chars, amount <= 9 chars like $9,212 (bad: ['Days unpaid (hypothetical)', '25'])."]

```
