# Mission: test the Procure-to-Pay (سداد) app in your role, on STAGING

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android phone where the app is
already installed and open. It is connected to the STAGING server: a test copy
with no real data, so you may complete every step of your role, including
approvals, purchase orders, deliveries, invoices and payments.
Goal: find bugs, crashes, wrong numbers and confusing moments in YOUR role's part
of the purchase flow, and report them precisely and verifiably.

## The app
"سداد — الشراء حتى السداد" is an Arabic-only, right-to-left procurement app.
A purchase request travels: requester (الجهة الطالبة) → approver (جهة الاعتماد)
→ procurement (إدارة المشتريات: quotations, purchase order) → supplier (المورد:
accept PO, delivery, invoice) → requester (goods receipt) → finance (المالية:
three-way match PO + receipt + invoice, discrepancies, payment, closing).
Your persona has a `role`. Other testers play the other roles at the same time.

## Sign in
On the login screen type the e-mail and password of YOUR role from
`briefs/accounts.md` (read it with the Read tool) and tap تسجيل الدخول.
Never put the password in your report. Never change the password or any profile
or security setting, and never use "forgot password".

## Rules for this staging run
- Everything you create starts with `AGENT-TEST <persona> ` (for example
  `AGENT-TEST noura طابعة مكتب`). Use small amounts (1–5 units, under 500 SAR).
- Do your role's step end to end on records that are waiting for YOUR role: any
  record on staging is fair game. Push each record as far as your role can take it.
- If nothing is waiting for your role yet, wait a little (other testers are
  creating work), pull to refresh, and meanwhile check every screen your role has.
- Also try what a careless user would: leave required fields empty, enter 0, a
  negative or a huge number, Arabic digits (٣) and Latin digits (3), very long text,
  press back in the middle of a step, rotate nothing but relaunch the app once.
- Do not upload files if no file picker works; report it and move on.
- Never touch users, roles or admin screens beyond opening them to look.

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
  (tap the field first). If Arabic letters do not arrive, use Latin letters and say so once
  in a "Tool note"; that is the test tool, not the app.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- A blocked step is a finding, not the end of the test. Write it down, then try what a real
  user would (scroll, go back, another button), changing ONE thing at a time.
- Budget: about 60 actions, then write the report. Stop earlier only if the app crashes
  twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. Your persona's `goal` (personas.json), done for real this time.
2. Numbers: line totals, request totals, PO totals, three-way match differences, paid
   amounts. Recompute them yourself and report any mismatch with both values.
3. Status: after each action, does the status, the step (x/10) and the "waiting for" person
   match what should happen next? Does the record appear in the next role's list?
4. Right to left, layout on THIS device and text size, dark mode contrast.
5. Errors: empty or wrong input, lost network, double taps on submit buttons.
6. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those
   controls on the screenshot. Report each kind once: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary: device, role, what you managed to do (record numbers).
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - Records you created or moved, with their numbers and final status.
   - The persona's opinion in their own words: would they use this app daily? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Login", "screens": ["05", "06"]}]}`
