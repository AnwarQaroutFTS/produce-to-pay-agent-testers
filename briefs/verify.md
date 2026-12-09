# Mission: check that resolved issues are really fixed (STAGING)

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android phone where the latest build
of "سداد — الشراء حتى السداد" is installed and open. It is connected to the STAGING
server (test data only): you may complete every step of your role, payments included.

Your job is NOT to explore. It is to check, one by one, the issues listed for your
persona below, and give each a verdict with screenshots:
- **FIXED**: the expected behaviour is there.
- **NOT FIXED**: the old problem is still there (describe what you saw).
- **PARTLY**: some of it is fixed, some not.
- **COULD NOT TEST**: you could not reach the screen or the data (say why).
Report anything new you notice on the way in a short "Other findings" section.

The testers run ONE AFTER ANOTHER in this order: noura → khalid → sara → omar →
faisal → huda. Each one moves the same purchase request one step further, so the
next tester has work waiting. Use the record numbers the previous step created:
look for the newest request whose title starts with `AGENT-TEST verify`.

## Sign in
On the login screen, type the e-mail and password of YOUR role from
`briefs/accounts.md` (read it with the Read tool) and tap تسجيل الدخول.
Never put the password in your report. Never change the password or any setting.

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
  (tap the field first). If Arabic letters do not arrive, type the Arabic DIGITS anyway
  (they are needed for #3) and say in a "Tool note" what did not arrive.
- Put the test PDF on the phone before any upload:
  `adb push briefs/test-document.pdf /sdcard/Download/test-document.pdf`
  then pick it in the file picker (Downloads).
- Turn the network off / on (omar only): `adb shell svc wifi disable; adb shell svc data disable`
  and `adb shell svc wifi enable; adb shell svc data enable`.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- Budget: about 70 actions. Do the checks in the order listed; if one blocks, mark it and move on.
- Write everything under `results/<persona>/`. Nothing else.

## Checks per persona

### noura (requester, Pixel 7)
Create ONE request titled `AGENT-TEST verify <today's time>` with 3 items, and on the way check:
1. **#5 unit picker**: tapping الوحدة opens a list (وحدة، قطعة، جهاز، علبة، كرتون، رزمة، كيلوغرام، لتر، متر، ساعة، خدمة، أخرى). Choosing أخرى shows a «اسم الوحدة» box; type a unit there.
2. **#3 Arabic digits**: item 1 quantity `٣`, unit price `١٢٫٥٠` → line total and request total ٣٧٫٥٠ ر.س. Then change the price to `١٢,٥٠` (Arabic comma style) → must NOT become ١٢٥٠; it should read as 12.50 or be refused with a message.
3. **#7 line total**: each item shows «إجمالي الصنف» as you type (item 2: quantity 3 × price 10 → ٣٠٫٠٠ ر.س).
4. **#19 small quantities**: item 3 quantity `0.0004`, price `10000` → line total ٤٫٠٠ ر.س; after submitting, the item list on the details shows ٠٫٠٠٠٤, not ٠.
5. **#30 visible validation**: before filling the title, tap رفع للاعتماد → an error must be VISIBLE on screen (near the button or scrolled to), and the field highlighted. Also put `-5` in a price and `0` in a quantity → both flagged. Tap the quantity field that shows `1` and type `2` → it must become 2, not 21. Fix everything afterwards.
6. **#4 and #10 attachments**: the form has an «المرفقات» section. Push and attach the test PDF. It must upload without the error "Unsupported FormDataPart implementation".
7. Submit. **#20 back after submit**: on the new request's detail, tap back → you land on the requests list, not on an empty form.
8. **#4**: the attachment shows under المرفقات on the request details.
9. **#8 action log**: in سجل الإجراءات, finished actions show a filled green circle with a check and «تم»; the waiting step shows a dashed orange circle with «قيد الانتظار» and «بانتظار: …».
10. **#2 RTL**: on the details, Arabic text mixed with PR-2026-xxxx, "0.0004" and prices is aligned right and readable.
Write the request number in your report.

### khalid (approver, small phone, text 130%)
Open the newest `AGENT-TEST verify` request (from noura).
1. **#29 login keyboard**: on the login screen, tap the e-mail field → the form scrolls so the password field and تسجيل الدخول stay above the keyboard.
2. **#9 order**: the request information and الأصناف (items) come BEFORE the decision card «قرار الاعتماد».
3. **#33 error clears**: tap إعادة للتعديل with an empty comment → red error. Start typing in the comment → the error disappears while you type. (Then clear the comment; do NOT return the request.)
4. **#24 keyboard**: with the comment box focused, the comment box AND the approve / return buttons are visible above the keyboard.
5. **#32 check mark**: the approve button shows a check ICON, not a character that looks like ٧.
6. **#26 accessibility**: the accessibility check line from screen.py: are logout, review, filter chips, show stages and the password eye still under 48 dp? Does the comment field now have a name?
7. **Approve** the request (comment `AGENT-TEST verify approved`) so procurement can continue.

### sara (procurement, Pixel 8, dark)
1. **#29 login keyboard** (as khalid).
2. **#22 heading**: open الحساب → the password section heading reads the full «تغيير كلمة المرور» or «تعيين كلمة المرور», not cut.
3. Take the newest `AGENT-TEST verify` request: receive it, add 2 quotations, and issue the PO to the supplier **شركة AGENT-TEST للتوريد** (account «AGENT-TEST المورد»). It must go to that supplier, so the next tester gets it.
4. **#26**: note the accessibility check results on the screens you saw.
Write the PO number in your report.

### omar (supplier, Pixel 4, flaky network)
1. **#29 login keyboard** (as khalid).
2. **#1 (open issue, check anyway)**: the PO from sara appears in your list and you CAN open it, accept it, and move it forward.
3. **#25 live indicator**: on the home list, the label next to the count says «مباشر». Turn the network off, pull to refresh → it must change to «غير متصل» (grey). Turn it on again, refresh → «مباشر».
4. Accept the PO, record dispatch/delivery, and send the invoice for the full amount.
5. **#10 PDF upload**: on the delivery notice and on the invoice, attach the test PDF → upload works, no "Unsupported FormDataPart implementation".

### faisal (requester, tablet)
1. Open the `AGENT-TEST verify` PO. Confirm receipt of the goods and send the goods receipt (سند الاستلام) for the full quantities, with the test PDF attached (**#10**).
2. **#19**: in the receipt form and in المطابقة الثلاثية, the 0.0004 quantity shows as ٠٫٠٠٠٤, not ٠.
3. **#20**, **#8** again on the tablet (back behaviour, action log).
4. Note any tablet layout problem.

### huda (finance, Pixel 7, text 200%)
1. **#23 large text**, on the home screen: the count badge on «مطلوب إجرائي» shows its number (not clipped); your name/role/department line under the greeting is not cut; supplier names on PO cards are not cut to «..».
2. Open the `AGENT-TEST verify` PO at the three-way match step.
3. **#31 order**: the «المطابقة الثلاثية» card with the PO / receipt / invoice figures comes BEFORE the decision buttons «مطابق» / «اختلاف».
4. **#6 receipt price**: in the match, it is clear that the goods receipt is quantity-only and that the price is compared between the PO and the invoice.
5. **#19**: the 0.0004 quantity shows as ٠٫٠٠٠٤.
6. Recompute every figure yourself (3 lines + total). Report any mismatch with both values.
7. **#32 check mark**: the «مطابق» button and the payment / closed messages show a check ICON, not a ٧-looking character.
8. Approve the match and record the payment (reference `AGENT-TEST-verify-PAY`), close the order.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 3-line summary: device, role, records used (numbers).
   - **Verdicts**: a table with one row per issue you were given:
     `| #N | FIXED / NOT FIXED / PARTLY / COULD NOT TEST | what you saw | screenshots |`
   - Other findings (new bugs), each with steps, actual, expected, severity, screenshots.
2. `results/<persona>/findings.json`:
   `{"score": 7, "verdicts": [{"issue": 20, "verdict": "FIXED", "screens": ["14"]}], "issues": [{"title": "...", "severity": "minor", "screen": "...", "screens": ["05"]}]}`
