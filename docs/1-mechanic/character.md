# Character

## Modifier `APPROVED`
- `modifier = Attribute + Proficiency skill` (→ `skill.md`)
- Attribute สูงสุด +3
- Proficiency skill สูงสุด +4
- รวมสูงสุด +7

## Attribute `APPROVED`
- 6 ตัว แบ่ง 2 group
- ติดลบได้

| Group | Attribute | ใช้กับ event |
|---|---|---|
| Body | พละกำลัง | ใช้ร่างกายออกแรง |
| Body | คล่องตัว | ใช้ร่างกายทรงตัว คล่องแคล่ว รวดเร็ว |
| Body | แม่นยำ | ใช้ร่างกายอย่างแม่นยำ ใช้อุปกรณ์อย่างมีประสิทธิภาพ |
| Mind | ประสาทสัมผัส | การรับรู้ reflex ลางสังหรณ์ |
| Mind | ปัญญา | การจดจำ การวิเคราะห์ |
| Mind | เสน่ห์ | ความน่าเชื่อถือ ดึงดูดความสนใจ ให้กำลังใจ |

### ชื่อ Attribute `APPROVED`
| Attribute | ชื่อ | ย่อ |
|---|---|---|
| พละกำลัง | Might | MIG |
| คล่องตัว | Agility | AGI |
| แม่นยำ | Finesse | FIN |
| ประสาทสัมผัส | Awareness | AWA |
| ปัญญา | Wits | WIT |
| เสน่ห์ | Presence | PRE |

## Character creation `APPROVED`
- Attribute ทุกตัวเริ่มที่ 0
- ใช้ Point-buy
- Attribute สูงสุด +2
- จะมี Attribute +2 ได้ ต้องมี Attribute อื่น −1
- −1 ได้ไม่จำกัดจำนวน
- Budget 3 point (ตายตัว)
- ราคา: +1 = 1, +2 = 2, −1 = คืน 1 → ผลรวม Attribute = 3 เสมอ

## Lineage `APPROVED`
- เลือกตอนสร้าง character
- Imagian (imagine + human): อยู่ใน core, รูปลักษณ์เป็นอะไรก็ได้
- Lineage อื่น: setting module กำหนด
- รูปลักษณ์ไม่มีผลต่อ mechanic → player นิยามที่มาของความสามารถเอง (เช่น action บิน มาจากปีก หรือพลังอื่น)

| Lineage | Skill set จาก Lineage | Proficiency SP | Origin SP |
|---|---|---|---|
| Imagian | — | 3 | 2 |
| Lineage อื่น | ✓ (ตาม concept ของ Lineage) | 1 | — |

## Class `APPROVED`
- รายชื่อ Class และ Skill set ของแต่ละ Class: setting module กำหนด
- เลือกตอนสร้าง character
- ผลของ Class (ตาม P6):
  - ตอนสร้าง character: ได้ item ติดตัว + Skill set ของ Class (เฉพาะ Class ที่เลือกตอนสร้าง)
  - เรียน Skill ได้เฉพาะของ Class ปัจจุบัน (ตัวเดียว ไม่ใช่ทุก Class ที่เคยได้)
- หลังสร้าง character: เปลี่ยน Class / มีหลาย Class / ลำดับขั้น Class และสิ่งที่ได้ → GM assign ให้ character โดยตรง (ตาม setting และความต้องการของ GM)

## Skill `APPROVED`
- รายละเอียด → `skill.md`

## Progression `APPROVED`
- ไม่มี Level
- GM ให้ Skill point (แนวทาง: ~2 SP ต่อ session)
- ความแข็งและ Tier ของ character วัดจาก Skill point ที่ GM ให้รวมทั้งหมด (ไม่นับ SP ตอนสร้าง character → `skill.md`)
- Character ที่ Skill point เท่ากันอาจเก่ง combat ไม่เท่ากัน = ยอมรับได้ (ขึ้นกับการ build)
- GM แจ้งก่อน session: น้ำหนัก combat และระดับ reward → player ตัดสินใจเอง

## Rest `APPROVED`
| | พักสั้น (1 ชม. ในเกม) | พักยาว (8 ชม. ในเกม) |
|---|---|---|
| HP | ฟื้น 1d8 | ฟื้นเต็ม |
| Mana ของ character | ฟื้น 1d4 | ฟื้นเต็ม |
| เปลี่ยน Technique Slot | ได้ | ได้ |
| ล้าง Death save | ได้ | ได้ |

- พักสั้นได้ไม่จำกัด (แค่ใช้เวลาในเกม)
- ถูกขัดจังหวะระหว่างพัก → GM ตัดสิน

## Attribute growth `APPROVED`
- เพิ่ม Attribute ได้ด้วย point จาก creation หรือจาก Skill
- ราคา: 0 → +1 = 1, +1 → +2 = 1, +2 → +3 = 2
- ตอน creation ลง point สะสมไว้ที่ +2 ได้ แต่ยังไม่ขึ้น +3 (เขียน `+2(1)`)
- Skill เพิ่ม Attribute = 1 point, ลงได้ตั้งแต่ Tier กลาง, ไม่เกิน 1 ครั้งต่อ Tier
- ตัวอย่าง:
  - `+2 +2 +1 0 −1 −1` → +3 ต้องใช้ 2 Skill (Tier กลาง 1 + Tier ปลาย 1)
  - `+2(1) +1 +1 0 −1 −1` → +3 ใช้ 1 Skill (Tier กลาง หรือ Tier ปลาย)

## Derived stats `APPROVED`
| Stat | ความหมาย | มาจาก |
|---|---|---|
| HP | พลังชีวิต | MIG |
| Technique Slot (TS) | จำนวน Technique ที่เลือกใช้ได้ใน combat | WIT |
| Attack Roll | ทอยโจมตี | FIN |
| Evasion Class (EC) | การหลบพื้นฐาน เป้าหมายของ Attack Roll | AGI + AWA |
| Command Class (CC) | ความยากในการปัดป้อง ที่ผู้ใช้ Technique กำหนด | WIT หรือ PRE (Technique กำหนด) |
| Resist Roll | ทอยผ่าน CC | Attribute ที่เป้าหมายเลือกได้ (ตาม Technique) |
| Initiative | ลำดับการเล่น | AGI หรือ AWA (player เลือก / GM กำหนดในบาง event) |
| Movement | ระยะเคลื่อนที่ฟรีต่อ turn (เพิ่มด้วย movement action → `combat.md`) | — |
| Reaction Point (RP) | จำนวน Reaction ต่อ round | AWA |
| Carry Capacity | น้ำหนักที่แบกได้ | MIG |
| Attribute Check | ใช้ Attribute กับ event / สิ่งแวดล้อม (= Check ใน core-resolution) | ตาม event |

- ค่าที่เป็นเป้าหมายให้ทอยผ่าน ต้องลงท้ายด้วย `Class`
- Technique / Art / Spell → `technique.md`

### หลักการสูตร `APPROVED`
- `Stat = base + Attribute mod` + ส่วนเพิ่มจาก Skill / Item / อื่นๆ
- Skill อาจเปลี่ยนสูตรได้ (เช่น Attribute mod × 2)

### สูตร
| Stat | สูตร | สถานะ |
|---|---|---|
| TS | 3 + WIT | `APPROVED` |
| RP | max(1, AWA) | `APPROVED` |
| Initiative | 2d10 + (AGI หรือ AWA) | `APPROVED` |
| Movement | 2 ช่อง | `APPROVED` |
| EC | 11 + AGI + AWA | `APPROVED` |
| CC | 11 + (WIT หรือ PRE) | `APPROVED` |
| HP | 9 + 4×MIG | `APPROVED` |
| Carry Capacity | 8 + MIG | `APPROVED` |

## Modifier tier `APPROVED`
| Tier | Attribute สูงสุด | Proficiency skill สูงสุด | รวม |
|---|---|---|---|
| เริ่มต้น | +2 | +1 | +3 |
| กลาง | +3 | +2 | +5 |
| ปลาย | +3 | +4 | +7 |

| Tier | SP ที่ GM ให้รวม |
|---|---|
| เริ่มต้น | 0–5 |
| กลาง | 6–35 |
| ปลาย | 36+ |
