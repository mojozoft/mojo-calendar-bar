# Mojo Calendar Bar

ปฏิทินบนแถบเมนู macOS สลับ พ.ศ./ค.ศ. ได้ในคลิกเดียว · วันพระ ข้างขึ้นข้างแรม วันหยุดไทย · 10 ภาษา

**[ซื้อบน Mac App Store](https://apps.apple.com/app/id6835091274)** (฿29 / $0.99 · จ่ายครั้งเดียว)

โดย [Mojozoft](https://mojozoft.com) · [ช่วยเหลือ](https://mojozoft.com/support/) · [Help (English)](https://mojozoft.com/en/support/) · [ความเป็นส่วนตัว](https://mojozoft.com/privacy/)

<p align="center">
  <img src="docs/screenshot-th.png" width="296" alt="Mojo Calendar Bar ภาษาไทย พ.ศ. มีวันพระ">
  &nbsp;
  <img src="docs/screenshot-en.png" width="296" alt="Mojo Calendar Bar English AD">
</p>

## ดาวน์โหลด
- [Mac App Store](https://apps.apple.com/app/id6835091274) — ทางเดียวที่แนะนำ (เซ็นโดย Apple · อัปเดตอัตโนมัติ)
- ต้องใช้ macOS 14 ขึ้นไป · Mac ทั้ง Apple Silicon และ Intel (หน้าต่างแบบ Liquid Glass บน macOS 26+)
- Release v0.1.0 บน GitHub เป็นรุ่นเก่าก่อนขึ้น Store (arm64 · ไม่ notarize · ไม่มีฟีเจอร์ใหม่) ไม่อัปเดตแล้ว

## วิธีใช้
- **ไอคอนบนแถบเมนู** = เลขวันที่วันนี้ เปลี่ยนเองตอนข้ามวัน/ตื่นจากหลับ · คลิกเพื่อเปิดปฏิทิน
- **‹ ›** เลื่อนเดือน · **วันนี้** กลับมาเดือนปัจจุบัน
- **พ.ศ. / ค.ศ.** สลับระบบปี (ญี่ปุ่น/ไต้หวัน เลือกในตั้งค่า)
- **กดชื่อเดือน** วนรูปแบบหัวปฏิทิน 4 แบบ (ตุลาคม 2569 · ตุลาคม พ.ศ. 2569 · ต.ค. 69 · 10/2569)
- **กดวันที่** ดูวันที่เต็ม · ข้างขึ้นข้างแรม · วันหยุด · นับว่าอีกกี่วัน / ผ่านมาแล้วกี่วัน · **คลิกขวา** คัดลอกวันที่
- **ป้ายภาษา** (แถวล่าง) เลือก 10 ภาษา หรือตามเครื่อง
- **⚙︎ / ⌘,** หน้าต่างตั้งค่า: ทั่วไป (เปิดตอนเข้าเครื่อง · ภาษา · ระบบปี · วันเริ่มสัปดาห์ · เลขสัปดาห์) · ไอคอน (พื้น/สี/การแสดง) · ปฏิทินไทย (วันพระ · วันหยุด · ข้างขึ้นข้างแรม) · เกี่ยวกับ (ลิงก์ [ช่วยเหลือ](https://mojozoft.com/support/))
- **⏻** ปิดแอป

## Build
```bash
./build-app.sh            # ได้ build/MojoCalendarBar.app
./build-app.sh --install  # ก๊อปไป /Applications แล้วเปิด
```

## โครงสร้าง
- `DateText.swift` — ระบบปี/ภาษา/ข้อความวันที่ · กริดคำนวณด้วย Gregorian เสมอ ข้อความวันที่ให้ `DateFormatter` จัดตามภาษา
- `CalendarView.swift` — หน้าต่างปฏิทิน · `SettingsView.swift` — หน้าต่างตั้งค่า · `MenuIcon.swift` — ไอคอนแถบเมนู · `App.swift` — ตัวจับข้ามวัน, launch at login

## กับดักที่เจอ
- `Text("\(Int)")` ใส่ลูกน้ำคั่นหลักพัน (ค.ศ. 2,026) ⇒ ใช้ `Text(verbatim:)` หรือ String
- ปุ่มแรกในหน้าต่างมีกรอบโฟกัสฟ้าค้าง ⇒ `.focusable(false)`
- `MenuBarExtra(.window)` วาดพื้นแบบเก่า (ทึบ มุมเล็ก ขอบเทา) ไม่ใช่ Liquid Glass แบบเมนูระบบ ⇒ `Glass.swift` ซ่อน NSVisualEffectView เดิม + หน้าต่างโปร่ง + ตัดมุม layer + `.glassEffect` (macOS 26+)
- หน้าต่างเปลี่ยนขนาด (เช่นเปิดเลขสัปดาห์) ⇒ กรอบเดิมของระบบโผล่กลับ ⇒ ความกว้างคงที่ 296 + ซ่อนพื้นเดิมซ้ำตอน resize
  · ⚠️ ซ่อนซ้ำเฉพาะ effect view ที่จำไว้ตอนเปิดครั้งแรก — ไล่หาใหม่หลัง SwiftUI วาดแล้วจะไปซ่อน Divider + วงวันนี้ด้วย (เคยหายทั้งคู่)
- `Menu` แบบ `.borderlessButton` บน macOS 26 มีพื้นกลมโผล่ ⇒ `.menuStyle(.button)` + `.buttonStyle(.borderless)`

- ภาษาอื่น + ถิ่นไทย (เช่น `en_TH`) ระบบถือว่าปีเริ่มต้นคือ พ.ศ. แล้วแปะศักราชเองทุกรูปแบบ ("10/2026 A") ⇒ locale ของ `DateFormatter` ต้องมี `@calendar=<ระบบปี>`
- กฎพหูพจน์ (stringsdict) หายถ้าแปลงผลของ `localizedString` เป็น Swift `String` ก่อน format ⇒ ผ่าน `NSString(format:locale:arguments:)`
- หน้าต่างตั้งค่า: `openSettings()` / Settings scene จาก MenuBarExtra ในแอป LSUIElement กดแล้วเงียบ ⇒ `SettingsWindow` สร้าง NSWindow เอง + แถบแท็บทำเอง (TabView นอก Settings scene ไม่ได้แท็บแบบแถบเครื่องมือ) · เปิดจากปุ่มใน popover ต้อง `orderFrontRegardless` + ทำซ้ำรอบถัดไป
- ทดสอบด้วย `cliclick` ใน popover บางทีคลิกไม่ถึงปุ่ม (ปุ่มเลื่อนเดือนก็ไม่ติด) ⇒ ยืนยันด้วย AX: `perform action "AXPress" of (first button of UI element 1 of window 1 whose help is "ตั้งค่า")`
- ไอคอนแถบเมนู (`MenuIcon.swift`): `iconStyle` 0 มีพื้น/1 กรอบ/2 ไม่มีพื้น · `iconColor` "" = template · `iconContent` 0 วัน/1 +เดือน/3 +ปีย่อ/2 +ปีเต็ม (เลขดิบห้ามเปลี่ยน — เป็นค่าที่ผู้ใช้จำไว้)

## จันทรคติ · วันพระ · วันหยุดไทย
- `ThaiLunar.swift` = port ของ pythaidate (MIT · `THIRD_PARTY_NOTICES.md`) — ตรวจเทียบต้นฉบับ Python ทุกวัน 1900–2100 (73,414 วัน) ตรง 100%
- `ThaiHolidays.swift`: วันพระ = ขึ้น/แรม 8 · ขึ้น 15 · วันสิ้นเดือน (แรม 14/15) แบบมหานิกาย (ธรรมยุตบางวันต่าง 1 วัน) · มาฆะ/วิสาขะเลื่อนเดือนในปีอธิกมาส · อาสาฬหะ/เข้าพรรษาอยู่เดือน 8 หลัง
- ตรวจแล้ว: ปี 1950–2100 วันสำคัญปีละครั้งพอดี · วันพระห่าง 6–8 วันเสมอ · วันที่จริง 33 วัน (2560–2569) ตรงหมด
- ⚠️ ยังไม่มีวันหยุดชดเชย/วันหยุดพิเศษ ครม. (กติกาชดเชยมีข้อยกเว้น เช่น สงกรานต์ 2567 ชดเชยวันเดียว · เข้าพรรษาไม่ชดเชย) ⇒ ต้องเป็นข้อมูลอัปเดตจากเน็ต ไม่ใช่เดา
- เปิด/ปิดแยก 3 สวิตช์ (ตั้งค่า › ปฏิทินไทย) · ค่าเริ่มต้นเปิดเมื่อภาษาไทยหรืออยู่ไทย

## ไอคอนแอป
- แบบที่เลือก = **T** (ช่องมน 3×3 · ช่องกลาง = วันนี้ · หัวปฏิทินขาวจาง · พื้นส้ม Mojozoft) — ทุกแบบที่ลองอยู่ใน `design/logo/index.html`
- สร้างใหม่: `python3 design/icon/make_icon.py` → `Resources/AppIcon.icns` (ตัวเลขต้องตรงกับ `FINAL()` ในหน้าเทียบ)
- เงาต้องวาดเป็นชั้นแยก + `filterUnits="userSpaceOnUse"` — `feDropShadow` ใน rsvg โดนตัดเป็นกรอบเหลี่ยม
- macOS 26+ ใส่เอฟเฟกต์กระจกให้ไอคอนเอง ไม่ต้องวาดเงา/ไฮไลต์เพิ่ม

## License
[PolyForm Noncommercial 1.0.0](LICENSE) — อ่าน แก้ build ใช้เองได้ (ไม่ใช่เชิงพาณิชย์) · **ห้ามขายหรือใช้เชิงพาณิชย์** · ต้องการใช้เชิงพาณิชย์ติดต่อ Mojozoft
Copyright (c) 2026 Mojozoft
