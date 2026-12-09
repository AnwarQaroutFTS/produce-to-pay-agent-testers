# Mission: test the Procure-to-Pay (سداد) mobile app in your role

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android phone where the app is
already installed and open. Goal: find bugs, crashes and confusing moments in
YOUR role's part of the purchase flow, and report them precisely and verifiably.

## The app
"سداد — الشراء حتى السداد" is an Arabic-only, right-to-left procurement app.
A purchase request travels: requester (الجهة الطالبة) → approver (جهة الاعتماد)
→ procurement (إدارة المشتريات: quotations, purchase order) → vendor (المورد:
delivery, invoice) → requester (goods receipt) → finance (المالية: three-way
match PO + receipt + invoice, discrepancies, payment).
Your persona has a `role`: you only use the account of that role.

## THIS IS THE PRODUCTION SYSTEM: safety rules (they come before everything else)
- Sign in ONLY with the account for your role from `briefs/accounts.md`. Never
  try other passwords, never use "forgot password", never change the password
  or any profile or security setting.
- Never open, edit, approve, reject, receive, invoice or pay a record you did
  not create in this session, unless its title starts with `AGENT-TEST`.
- Everything you create starts with `AGENT-TEST <persona> ` (for example
  `AGENT-TEST noura طابعة مكتب`), with small quantities and amounts (1–2 units,
  under 100 SAR).
- Never record a payment (تنفيذ السداد) and never close a purchase order, even
  on test data. Stop on the confirm screen, screenshot it, and press back.
- Never upload files. If a screen requires an attachment, report it and move on.
- Never touch users, roles or admin screens (المستخدمون، سجل التدقيق) beyond
  opening them to look.
- If you are unsure whether an action changes real data, do not do it: write
  it in the report as "not tested (production safety)".

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
  (Arabic text works; tap the field first.)

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- A blocked step is a finding, not the end of the test. Write it down, then try what a real
  user would (scroll, go back, another button), changing ONE thing at a time, within the
  safety rules above.
- Budget: about 40 actions, then write the report. Stop earlier only if the app crashes
  twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else. Never copy the password
  into the report.

## What to check
1. Sign-in screen: Arabic labels, error message on a deliberately wrong e-mail format
   (not a wrong password), keyboard covering fields.
2. Your persona's `goal` (personas.json), end to end within the safety rules.
3. Right to left: text alignment, back arrows and chevrons pointing the right way, numbers
   and dates (Arabic or Latin digits used consistently), SAR amounts formatted correctly,
   mixed Arabic/English text not scrambled.
4. Layout on THIS device and text size: cut text, buttons under the keyboard or the nav bar,
   tablet layout, dark mode contrast.
5. Lists, filters, status badges: does the status shown match where the request is in the flow?
6. Error and empty states: empty lists, required fields left blank, slow or lost network.
7. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those
   controls on the screenshot. Report each kind once: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary: device, role, what you managed to do.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - Records you created (their AGENT-TEST titles), so they can be cleaned up.
   - The persona's opinion in their own words: would they use this app daily? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Login", "screens": ["05", "06"]}]}`
