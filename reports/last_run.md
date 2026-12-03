# Last run (2026-12-03 09:12 UTC)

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

## Own channel: 33 past Shorts checked, best so far 73 views

## Market research: OK, 20 trending Shorts analysed (see reports/research.md)

## Short 1 (slot 09:00 ET = 2026-12-03T14:00:00Z)
- FAILED: could not produce a verified script: structure: ['Scene 4 caption is too long; max 14 words.']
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
RuntimeError: could not produce a verified script: structure: ['Scene 4 caption is too long; max 14 words.']

```

## Short 2 (slot 14:00 ET = 2026-12-03T19:00:00Z)
- topic: The 300x retirement price tag: every $100 a month you spend is a $30,000 bill you must save for. Using the common 4% withdrawal rule of thumb, a hypothetical $3,500-a-month lifestyle needs about $1.05 million, and a $500-a-month habit (car payment, subscriptions, takeout) adds roughly $150,000 to that number. (money)
- inspired by trend: The Question hook (e.g. 'Why the Rich Get Richer and the Poor Get Poorer', 'Why Rich People Keep Their Mortgage Debt') plus the rich-vs-poor money-mindset theme, made ours with a provable multiply-by-300 number. Also borrows the format of our best performer (a hidden-fee quiz where the viewer guesses the number).
- title: Your Retirement Number Is Spending x 300 💸😳 #shorts #ytshorts #viral (title score 100, hook score 56)
- format: top3, look #12, images: {'ai': 0, 'fallback': 0, 'cache': 0, 'mode': 'sober'}
- length: 53.6s, built in 190s
- fact check: (revisions 1) passed
- uploaded: https://youtube.com/shorts/mo44eBpwGjI (privacy now: private, goes live 2026-12-03T19:00:00Z UTC)

## Short 3 (slot 18:00 ET = 2026-12-03T23:00:00Z)
- topic: The checkout 'protection plan': a hypothetical $120 plan on a $600 gadget only pays off if more than 1 in 5 of those gadgets fails and gets fully replaced. Run the math, then put the $10 a month in your own repair fund instead. (business)
- inspired by trend: Rich-vs-poor 'why the rich get richer' question pattern and the 'how businesses really make money' angle (the 'Theaters ela sampadestay' and GTA-budget business explainers). It is framed as a Question hook: 'Why does the cashier always ask this?' with a pricing-trick reveal and a clean break-even chart.
- title: The $120 Add-On That Needs 20% to Fail 🧾😳 #shorts #ytshorts #viral (title score 100, hook score 68)
- format: story, look #2, images: {'ai': 0, 'fallback': 0, 'cache': 0, 'mode': 'sober'}
- length: 49.0s, built in 516s
- fact check: (revisions 2) passed
- uploaded: https://youtube.com/shorts/D4VrUoVkxfE (privacy now: private, goes live 2026-12-03T23:00:00Z UTC)
