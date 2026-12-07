# Last run (2026-12-07 07:58 UTC)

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

## Short 1 (slot 09:00 ET = 2026-12-07T14:00:00Z)
- FAILED: could not produce a verified script: structure: ['Scene 4 narration has 29 words; max 24 per scene. Split it into two scenes.']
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
RuntimeError: could not produce a verified script: structure: ['Scene 4 narration has 29 words; max 24 per scene. Split it into two scenes.']

```

## Short 2 (slot 14:00 ET = 2026-12-07T19:00:00Z)
- topic: The 'savings by age' checkpoint: Fidelity's rule of thumb says to have about 1x your salary saved by age 30 and 10x by 67. For a hypothetical $60,000 earner at 30 with exactly 1x ($60,000) already saved, the Short shows how far that balance gets by 67 on its own, how much a steady $500 a month closes the gap, and what happens if the balance at 30 is $0. It ends with a quiz hook ('Guess what your age-30 balance should be') and a fix: divide your retirement balance by your salary today, compare it with the checkpoint, and raise your contribution by 1% on payday. (money)
- inspired by trend: The research's 'Do you have this much money?' pattern (the top Short, 'Tujhya Vayanusar Tujhyakade Evde Paise Aahet Ka?', roughly 'Do you have this much money for your age?') and the 'GAME OF MONEY' facts format. Our own best performer was a quiz that asked the viewer to guess a number.
- title: How Much Should You Have Saved by 30? 📈😳 #shorts #ytshorts #viral (title score 100, hook score 57)
- format: top3, look #10, images: {'ai': 0, 'fallback': 0, 'cache': 0, 'mode': 'sober'}
- length: 48.1s, built in 151s
- fact check: (revisions 1) passed
- uploaded: https://youtube.com/shorts/ABxwImy_BV8 (privacy now: private, goes live 2026-12-07T19:00:00Z UTC)

## Short 3 (slot 18:00 ET = 2026-12-07T23:00:00Z)
- topic: How a movie theater really makes money: the $56 tickets are the cover charge, and the $42 snack run is the business. A hypothetical family movie night shows how snacks make up over 40% of the bill, then what cutting the snack run is worth if the savings are invested. (business)
- inspired by trend: The 'how does [business] make money?' pattern (theaters, biryani shops, wine shops, MrBeast's business model) in the research. This version gives a US viewer a provable number from a situation they live in.
- title: The $56 Movie Ticket Is Not the Business 🍿💸 #shorts #ytshorts #viral (title score 100, hook score 54)
- format: receipt, look #3, images: {'ai': 0, 'fallback': 0, 'cache': 0, 'mode': 'sober'}
- length: 40.4s, built in 272s
- fact check: (revisions 1) passed
- uploaded: https://youtube.com/shorts/RSUG82NOC_4 (privacy now: private, goes live 2026-12-07T23:00:00Z UTC)
