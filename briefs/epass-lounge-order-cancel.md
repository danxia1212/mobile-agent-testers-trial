# Mission: book a lounge ePass, then cancel the order

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). With PLATFORM=web you drive a phone's browser where
the site under test is already open (a UAT environment). Stay a tester.

Your mission is the ONE journey below, not the generic `goal` in personas.json.
Do each step, take a screenshot after every action, and report precisely and
verifiably: bugs, dead ends, confusing moments, cut text, off-screen controls.

## The journey (do exactly this, in order)
1. Start: the site is already open at the share link
   `https://i-uat.dp8.co/HVd3oaYc2J`. Look at screen 01 before you act.
2. Tap the button **"Search for lounges"**.
3. In the search field, type **sin** (Singapore Changi) and pick the Changi
   airport result from the suggestions/list.
4. Open the **Changi Airport** lounge (the "Changi Airport" 网点 / outlet).
5. On the lounge/product screen, choose the **ePass** card (the epass
   product/tier) and start the order.
6. Place the order: complete the checkout / booking (pay or confirm as the flow
   asks). Note every field, price, fee and any confusing wording.
7. After the order is placed successfully, open the **order detail** page of
   that ePass order (from the confirmation, or from "my orders"/profile).
8. From the order detail, **cancel that order** and confirm the cancellation is
   accepted. Check the final state shown to the user (status text, any refund /
   balance wording, any error).

Then keep testing this area: the goal is to prove the whole loop
(search → choose → order → detail → cancel) and report where it breaks.

## If a step is blocked
- A login, OTP, one-time code or real payment card can stop you: that is a
  finding, write it down (which screen, what it asked). You may NOT enter real
  card numbers or guess OTPs; a test account, if the site offers one, is fine.
- Try ONE alternative a real user would (back, reload, another entry point to
  the same screen, scroll) before you give up on a step; after 4 different
  attempts on the same blocked step, move on and report it.
- A blocked step is not the end of the test.

## Tools (only these) — Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN =
  01, 02...; positions are CSS pixels). It also prints the address, how far the
  page is scrolled, the options of any drop-down, and what went wrong since the
  last screenshot. Read the PNG, then the element list.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 |
  long-press X Y | back | enter | reload`
- A drop-down draws no picker here: the screen lists its `options`; pick one
  with `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link that opens a new tab brings it to the front; `back` closes it. A link
  to a blocked host is not loaded and the screen says where it would have gone.

## Rules
- Take a screenshot after EVERY action and look at it before the next one.
  Number them in order.
- Never clear app data. Never use real card numbers or a real e-mail.
- A blocked step is a finding, not the end of the test.
- Before you report that a setting does nothing, leave the screen, open it again
  and look.
- Budget: about 40 actions, then write the report. Stop earlier only if the site
  crashes twice, or after 4 attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. The journey above, step by step (does each control do what it says?).
2. Layout on THIS device: cut text, buttons hidden by the keyboard or fixed
   bars, sideways scrolling, broken layout.
3. Error and empty states: bad search term, no results, empty order list, wrong
   input, a failed/again-tapped action.
4. Amounts and wording: price/fee/total, currency, the cancel confirmation and
   any refund text; report anything unclear or wrong.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary: device, whether the whole journey succeeded, where it
     stopped if it did not.
   - Issues, most severe first. For each: screenshot number(s), steps to
     reproduce, actual result, expected result, severity (blocker / major /
     minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep using it? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "...", "screens": ["05", "06"]}]}`
