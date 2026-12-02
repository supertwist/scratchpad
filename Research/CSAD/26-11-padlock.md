---
prompt: |
  I have this combination lock: Master Lock Indoor Combination Padlock, 1-9/16-inch Wide, Silver 643D - the combination I set no longer seems to work, though no one has changed it. The lock hasn't been open for several months - is there evidence that these locks can freeze with disuse?
model: claude-opus-5
date: 2026-11-30
---

## Short answer

Not really — not in the way your question implies. I couldn't find any manufacturer documentation, test data, or credible reporting that a 643D "forgets" or loses its combination from sitting unused. What disuse *can* do is make the lock stiff or sticky (dried lubricant, grit, light corrosion on the wheel pack), but that failure mode normally looks like **dials that drag or a shackle that won't pop even though the code is right** — not a code that gets rejected outright.

One caveat on sources: most of what's online about this is low-quality SEO/AI content (JustAnswer, thetoolstrunk, inslocks). I'd treat the mechanical reasoning below as more reliable than any of those pages.

## What's probably actually going on

Your lock is a **4-wheel set-your-own** padlock, not a rotary dial — that changes the diagnosis. The 643D resets like this: open it with the current code, pull the shackle up and rotate it 90° until the notch on the shackle lines up with the notch in the body, hold it down, spin the wheels to the new code, then rotate the shackle back.

That mechanism has a well-known trap: **if the lock was ever closed while the shackle was still in the rotated reset position, the combination silently became whatever the wheels happened to read at that moment.** "No one changed it" is usually true in intent and false in fact. This is by far the most common explanation for a 643D that stops accepting a known-good code.

Two cheaper things to rule out first:

1. **Alignment.** These wheels are sloppy. The code must sit with the *middle* of each digit on the red stripe. Nudge each wheel a click's worth either side of the set digit while keeping light upward tension on the shackle.
2. **Shackle load.** Push the hasp/chain *toward* the lock so there's zero side or upward load, then try again. A loaded shackle binds the locking dogs against the wheel gates.

If the dials feel gritty, two short bursts of PTFE/dry lube (or Master Lock's 2300D) into the shackle holes and around the wheel edges, then cycle the wheels and shackle a dozen times. Avoid WD-40 — it flushes out what lubricant remains and leaves a varnish.

## If the code is genuinely gone

There's no master code and no serial-number lookup for set-your-own locks — Master Lock's own position is that you buy a new one. But a 643D is low-security by design and you own it, so decoding it by feel is straightforward and takes a few minutes:

1. Pull steadily up on the shackle (moderate, constant tension).
2. Rotate each wheel slowly in turn. One wheel will feel different at one position — looser, or it clicks past with less resistance. That's a gate lining up.
3. Leave it there, move to the next wheel, repeat. Work through all four, then re-check the first.
4. If no wheel feels distinct, vary your tension — too much binds everything, too little reveals nothing.

If that fails and the body is seized rather than mis-coded, firm taps with a mallet on both sides of the case and the top of the shackle while under tension sometimes free a stuck dog. Past that, a 1/4-inch shackle yields to bolt cutters or a hacksaw in under a minute — usually cheaper than the time spent on it.

Sources: [Master Lock 643D product page](https://www.masterlock.com/products/product/643D), [643D combination-change instructions (PDF)](https://images.thdstatic.com/catalog/pdfImages/bb/bbb1e262-05a0-4138-b895-8c641c2ff774.pdf), [Master Lock lost-combination policy](https://www.masterlock.com/support/category/lost-combinations), [Master Lock EU: defective or non-functioning padlocks](https://mp.masterlock.eu/service-and-support/faqs/padlocks/defective-or-non-functioning-locks)
