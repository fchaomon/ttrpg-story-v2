# Combat

## Action economy `APPROVED`
ต่อ turn มี 2 action

| Action type | Cost | เงื่อนไข |
|---|---|---|
| Free | 0 | ได้ 1 ครั้งต่อ round |
| Fast | 1 | — |
| Normal | action ที่เหลือทั้งหมด (1 หรือ 2) | ต้องเหลือ ≥ 1 |
| Slow | 2 | ต้องเหลือ 2 |

## Speed advantage `APPROVED`
- Concept: ผู้ทำขยับตัวได้ไวกว่าเป้าหมาย
- ใช้ได้กับ action กายภาพที่มีเป้าหมายเท่านั้น (ไม่ใช้กับ เช่น สังเกต / ค้นหา, เตรียมการ)
- AGI mod ผู้ทำ ≥ AGI mod เป้าหมาย + 2 → Action type ลด 1 ระดับ: Slow → Normal → Fast → Free
- หลายเป้าหมาย: ต้องเข้าเงื่อนไขกับเป้าหมายทุกตัว
- Free ที่ได้จาก Speed advantage นับรวมในโควตา Free 1 ครั้งต่อ round

## Action พื้นฐาน `APPROVED`
| Action | Type | ผล |
|---|---|---|
| โจมตี | ตามอาวุธ (→ `item.md`) | Attack Roll vs EC |
| ใช้ Technique | Technique กำหนด | → `technique.md` |
| เดิน / วิ่ง / กระโดด / ว่ายน้ำ / ปีน | → Movement action | — |
| หยิบ / เก็บ / สลับ item | Fast | — |
| ใช้ item | Fast | — |
| พูดสั้นๆ / ส่งสัญญาณ | Free | — |
| ตั้งรับ (Defend) | Normal | EC +2 ถึง turn ถัดไป |
| ช่วยเหลือ (Help) | Fast | เพื่อน 1 คนได้ Advantage ในการทอยครั้งถัดไป |
| ซ่อนตัว (Hide) | Fast | Attribute Check |
| สังเกต / ค้นหา | Fast | Attribute Check |
| เตรียมการ (Ready) | Normal | ตั้งเงื่อนไข → ทำ action ทันทีเมื่อเงื่อนไขเกิด |
| จับ / ผลัก / พันธนาการ (Grapple / Shove) | Normal | CC vs Resist Roll ของเป้าหมาย → จับ / พันธนาการ = Restrained |

- ปัดป้องด้วยอุปกรณ์ → ดู Parry

## Natural attack `APPROVED`
- Action โจมตีด้วยร่างกาย (เช่น ต่อย ข่วน กัด) ได้จาก Skill / Lineage → ไม่ใช่ item (สวมใส่ / ถอด / พัง ไม่ได้)
- Field: เหมือน Weapon template (→ `item.md`) ยกเว้น durability, น้ำหนัก, มูลค่า
- ใช้กฎเดียวกับการโจมตีด้วยอาวุธ (Attack Roll, Damage, Style, properties, Parry, ฉวยโอกาสโจมตี, Art) ยกเว้นไม่เสีย durability
- Property เพิ่ม: ต้องใช้มือว่าง (แต่ละ Natural attack เลือกมี / ไม่มี)
- Skill ที่ให้ Natural attack รวม Proficiency ของท่านั้นในตัว

| Natural attack พื้นฐาน (ทุก character) | ค่า |
|---|---|
| ต่อย | d4, Style Power, Normal, ต้องใช้มือว่าง, ไม่ต้องมี Proficiency |

## Snap Turn `APPROVED`
- Cost: 1 RP
- เงื่อนไข: มีผู้อื่นทำ action ที่ใช้ ≥ 1 action แล้ว action นั้นสำเร็จผล
- ผู้ประกาศ: พัก turn ของคนที่ถูกแทรก → เข้า turn ของผู้ประกาศทันที
- Penalty: ผู้ประกาศมีแค่ 1 action ใน turn นั้น
- ประกาศซ้อนกันได้ → เข้า turn เรียงตาม Initiative ของผู้ประกาศ
- ผู้ประกาศจบ turn → กลับไป turn ของคนที่ถูกแทรก
- ผู้ประกาศถือว่าใช้ turn ของ round นั้นแล้ว

## Reaction `APPROVED`
- Action ที่ทำงานเมื่อเกิดเหตุการณ์ตรงตามเงื่อนไข
- Cost: 1 RP (RP → `character.md`)
- RP ฟื้นเต็มตอนเริ่ม turn ของตัวเอง
- Reaction แต่ละอันนิยามเงื่อนไขและผลเอง (เป็น action หรือ Technique ก็ได้)

| Reaction | เงื่อนไข | ผล |
|---|---|---|
| ฉวยโอกาสโจมตี | unit ขยับออกห่างจากเรา โดยไม่ได้ทำ action เว้นระยะห่าง | โจมตีเป้าหมายนั้น 1 ครั้ง (เหมือน action โจมตี) |

## Parry `APPROVED`
- Concept: หลบไม่พ้น → ใช้อุปกรณ์ช่วยปัด
- ประกาศได้หลัง Attack Roll โดน ก่อนคิด damage
- ใช้ได้ไม่จำกัดครั้ง
- ผล: EC + ค่า Parry (X) ของอุปกรณ์ (→ `item.md`) เฉพาะการโจมตีครั้งนั้น → Attack Roll < EC ใหม่ = พลาด
- Cost: durability ของอุปกรณ์ −1

## Attack resolution `APPROVED`
- Attack Roll vs EC ของเป้าหมาย (→ `character.md`)
- EC = การหลบ (ค่าเริ่มต้น)
- หลบไม่พ้น → Parry ได้ (→ Parry)

## Condition `APPROVED`
### การหมดผล
แต่ละ Condition กำหนดเอง:
- อยู่ตามจำนวน round, หรือ
- ทอย Resist Roll ตอนจบ turn ตัวเอง vs CC ของผู้ทำให้ติด, หรือ
- ทั้ง 2 อย่าง

### ติดซ้ำ / ติดร่วมกัน
แต่ละ Condition กำหนดเอง:
1. ต่อระยะเวลา
2. ผลแรงขึ้น
3. ลบ Condition เก่า → ใช้ Condition ใหม่
4. หักล้างกัน → ลบทั้งคู่

### Condition พื้นฐาน
| Condition | ผล |
|---|---|
| Restrained (ถูกพันธนาการ) | Movement = 0, Attack Roll มี Disadvantage, ผู้โจมตีได้ Advantage, หลุดได้ด้วย Normal action + Resist Roll |
| Prone (ล้มลง) | ลุกขึ้น = Fast action, ผู้โจมตีระยะประชิดได้ Advantage, ผู้โจมตีระยะไกลได้ Disadvantage |
| Stunned (มึนงง) | เหลือ 1 action ต่อ turn, ใช้ Reaction / Snap Turn ไม่ได้ |
| Blinded (มองไม่เห็น) | Attack Roll มี Disadvantage, ผู้โจมตีได้ Advantage |
| Frightened (หวาดกลัว) | ทอยทุกอย่างมี Disadvantage เมื่อเห็นต้นเหตุ, เข้าใกล้ต้นเหตุไม่ได้ |
| Slowed (เชื่องช้า) | Action type ช้าลง 1 ระดับ |
| Bleeding / Burning / Poisoned | เสีย HP ทุกต้น turn (ปริมาณ: แหล่งที่ทำให้ติดกำหนด) |
| Unconscious (หมดสติ) | ทำอะไรไม่ได้ (HP 0 → Death save) |
| Encumbered (แบกเกิน) | Movement ฟรี = 0, ทอยทุกอย่างมี Disadvantage, หายเมื่อน้ำหนักที่แบก ≤ Carry Capacity (→ `item.md`) |

## Durability ใน combat `APPROVED`
| เหตุการณ์ | ผล |
|---|---|
| โจมตีด้วย item แล้วโดน (พลาด = ไม่เสีย; Art → `technique.md`) | item นั้น durability −1 |
| ถูกโจมตีโดนขณะสวมเกราะ (แม้ Armor กันได้หมด, Critical ก็ −1) | เกราะ durability −1 |
| Parry | อุปกรณ์ที่ใช้ durability −1 (→ Parry) |

## Grid `APPROVED`
- ช่องสี่เหลี่ยม
- แนวทแยง = 1 ช่อง
- ระยะทั้งหมด (Movement, Ranged, Reach ฯลฯ) นับเป็นช่อง

## Movement action `APPROVED`
- Movement ฟรี: ดู `character.md`
- จ่าย action → ได้ระยะเพิ่มตามประเภท
- กระโดด / ว่ายน้ำ / ปีน ใช้ base เดียวกัน

| Action | Action type | ระยะที่เพิ่ม | หมายเหตุ |
|---|---|---|---|
| เดิน | Fast | 4 + AGI | เงียบ |
| วิ่ง | Normal | 6 + 2×AGI | มีเสียง |
| กระโดด / ว่ายน้ำ / ปีน | Normal | 2 + 2×MIG + AGI (ต่ำสุด 1) | เน้น MIG |

## Damage `APPROVED`
- `Damage = dice ของอาวุธ + Attribute mod (ตามอาวุธ) − Armor ของเป้าหมาย`
- Armor ≥ damage → ไม่เสีย HP (ยกเว้น Critical)
- Armor มาจาก: ชุดเกราะ, Skill ที่ให้ Armor

- Attribute mod ของอาวุธ → property รูปแบบ ใน `item.md`

## Critical (combat) `APPROVED`
- `(dice + Attribute mod) × 2 − Armor`
- Damage ต่ำสุด 1
- Improvise ได้ → ดู Improvised action

## Improvised action `APPROVED`
- ใช้ action ปกติแล้วบรรยายเสริม (เช่น โจมตี + เล็งขา, ปาของ 2 ชิ้นพร้อมกัน) → Action type ตาม action ปกตินั้น
Player บรรยายลักษณะการ improvise → GM ตัดสินผล (เช่น ฟันตัดขา → ขาขาด / เคลื่อนที่ได้น้อยลง)

| Pattern | เงื่อนไข |
|---|---|
| ประกาศก่อนทอย | ทอยด้วย Disadvantage เสมอ |
| ไม่ได้ประกาศ แต่ทอย Critical | GM ให้ player improvise หรือ GM improvise ให้เอง |

## HP 0 `APPROVED`
- GM เลือกกฎตามแต่ละ campaign
- ค่าเริ่มต้น: หมดสติ + Death save

### Death save `APPROVED`
ทอยตอนเริ่ม turn

| ทอย | ผล |
|---|---|
| 2d10 ≥ 11 | สำเร็จ 1 ครั้ง → ครบ 3 = stable |
| 2d10 < 11 | ล้มเหลว 1 ครั้ง → ครบ 3 = ตาย |
| Critical (20) | ฟื้น HP 1 |
| Fumble (2) | ล้มเหลว 2 ครั้ง |

## Balance benchmark (ช่วงต้น) `APPROVED`
ใช้อ้างอิงตอนออกแบบ Item / Technique / Skill

| สมมติฐาน | ค่า |
|---|---|
| อาวุธเบา / ปกติ / หนัก | d6 / d8 / d12 |
| Armor ต่อ 1 แหล่ง | 1 |
| Support ฟื้น HP ต่อ round | ~10 |
| Party | 4 คน: Tank, Attacker, All rounder, Support |

เป้าหมาย (คิดโอกาสพลาดด้วย):
- MIG 0: โดน All rounder 1–2 ครั้งล้ม
- MIG −1: โดน All rounder 1 ครั้งล้มได้ง่าย, โดน Attacker 1 ครั้งแทบล้มแน่นอน
- Tank 3 ระดับ (4 vs 4, party หยุดศัตรูได้ 1 → Tank โดน 3 ครั้ง / round):

| Tank | เป้าหมาย |
|---|---|
| Pure HP (Armor 0) | รอด round 1 แล้วล้ม round 2 |
| Armor 1 แหล่ง | รอด ~3 round |
| Armor 2 แหล่ง | รอด ≥ 3 round แต่ล้มได้ถ้าโดน Attacker รุม |

## Enemy `APPROVED`
- ใช้ model เดียวกับ character (GM สร้างแบบย่อได้)
- ระดับ (สมมติ PC และศัตรูอยู่ Tier เดียวกัน):

| ระดับ | เป้าหมาย |
|---|---|
| Minion | มาเป็นกลุ่ม, ตายเมื่อโดน 1–2 ครั้ง (HP ต่ำ ไม่มีกฎพิเศษ) |
| Standard | สู้ได้ ~1 ต่อ 1 กับ PC |
| Elite | สู้ได้ ~2 PC |
| Boss | สู้ได้ทั้ง party; มีหลาย turn ต่อ round (แต่ละ turn มีลำดับ Initiative ของตัวเอง) |

- ความยาว combat ที่ตั้งเป้า: ปกติ ~3 round, Boss ~4–5 round

### Enemy benchmark: Tier กลาง (~6 SP) `APPROVED`
- ทบทวนใหม่หลังออกแบบ content และ character สำเร็จรูปของ campaign 0

PC อ้างอิง (party 4 คน → Balance benchmark):

| PC | Attack Roll | Damage | การโจมตี / round | HP |
|---|---|---|---|---|
| Attacker | +5 | d8 + 3 | 2 | ~13 |
| All rounder | +4 | d8 + 2 | 1.5 | ~13 |
| Tank | +3 | d8 + 3 | 1 | ~21 (Armor 2, Parry) |
| Support | +3 | d6 + 1 | 0.5 (ฟื้น HP ~10 / round) | ~11 |

| ระดับ | HP | EC | Armor | Attack Roll | Damage | การโจมตี / round | ผลคำนวณ (ค่าเฉลี่ย) |
|---|---|---|---|---|---|---|---|
| Minion | 8 | 12 | 0 | +3 | d6 + 1 | 1 | Attacker โจมตีโดน ~1.2 ครั้งตาย |
| Standard | 20 | 13 | 1 | +5 | d8 + 3 | 2 | ชนะ PC 1 ตัวใน ~1.3 round, PC ชนะใน ~2 round |
| Elite | 40 | 14 | 2 | +6 | d10 + 3 | 2 | Attacker + All rounder ชนะใน ~3.2 round, Elite ล้ม 2 PC ใน ~2 round (ไม่นับ Support) |
| Boss | 75 | 14 | 2 | +6 | d8 + 3 | 4 (2 turn × 2) | party ชนะใน ~4.6 round, Boss ล้ม party ใน ~4.7 round (นับการฟื้นของ Support) |
