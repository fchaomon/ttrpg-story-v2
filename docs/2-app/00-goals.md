# Goals

## ผู้ใช้ `APPROVED`
- GM และ Player (เห็นข้อมูลต่างกันตามบทบาท)

## ช่วงที่ใช้ `APPROVED`
| ช่วง | ตัวอย่าง |
|---|---|
| เตรียมเกม | สร้าง character, GM สร้าง item / setting module |
| ระหว่างเล่น | VTT, combat tracker, dice, character sheet |
| นอก session | ใช้ SP, จัด inventory |

- MVP ครอบคลุมช่วงใดบ้าง → `scope.md`

## รูปแบบการเล่น `APPROVED`
- Base: เล่นออนไลน์ทั้งหมดแบบ VTT (แผนที่ + token)
- เล่นที่โต๊ะจริงได้ โดยทุกคนดู map และ token เดียวกัน
- แผนที่ / grid มีตั้งแต่ MVP

### การเล่นที่โต๊ะจริง `APPROVED`
- จอกลาง 1 จอ (TV / projector) แสดง map + token
- แต่ละคนใช้อุปกรณ์ตัวเองดู sheet / ทอย dice / สั่ง action

## Platform `APPROVED`
- Web app (responsive): PC / แท็บเล็ต / มือถือ / จอกลาง ใช้ link เดียว

## Tech stack `APPROVED`
| ส่วน | เลือก |
|---|---|
| ภาษา | TypeScript ทั้ง frontend / backend (logic กฎใช้ร่วมกัน) |
| Frontend | React |
| Map | PixiJS |
| Backend | Node server + WebSocket |
| Database | PostgreSQL |

## Sync `APPROVED`
- Server กลาง = source of truth ของข้อมูล + คำนวณกฎ
- Sync realtime ทุกอุปกรณ์

## Campaign `APPROVED`
- GM สร้าง Setting module → สร้าง Campaign โดยเลือก Setting module 1 ตัว
- Player สร้าง character ใน loadout ของตัวเอง (เลือก Setting module ก่อน)
- Player เข้าร่วมผ่าน invite link → เลือก character จาก loadout → คัดลอกเข้า Campaign → GM approve
- คัดลอก character จาก Campaign กลับไป loadout ได้

### เกณฑ์เลือก character เข้า Campaign `APPROVED`
- Setting module ตรงกับของ Campaign
- Lineage / Class / Skill ที่ character ใช้ ยังมีอยู่ใน module
- ไม่ผ่าน → แสดงเหตุผล → แก้ก่อนเข้า Campaign

## Setting module `APPROVED`
- เก็บ Content library (→ `data-model.md`)
- GM แก้ content (P5) → แก้ที่ module → ทุก Campaign ที่ใช้ module เปลี่ยนตาม (Item: สำเนาแยกชิ้น ไม่เปลี่ยน → `data-model.md`)

### การมองเห็น `APPROVED`
- GM เลือกตอนสร้าง module: publish / ไม่ publish
- Publish → ทุกคนใช้ได้: เลือกตอนสร้าง Campaign, เลือกตอนสร้าง character
- ไม่ publish → ใช้ได้เฉพาะ GM เจ้าของ
- คัดลอก module ที่ publish เป็น module ของตัวเองได้
- Campaign ที่ใช้ module ของ GM อื่น: ใช้ร่วมกันจริง, แก้ไม่ได้, โดนผลจากการแก้ของเจ้าของ → ไม่อยากโดน = คัดลอกเป็น module ของตัวเองก่อน

## Dice `APPROVED`
- ทอยใน app ทั้งหมด
- ทุกคนเห็นผล
