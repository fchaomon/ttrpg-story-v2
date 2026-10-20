# Data model

## Entity `APPROVED`
- ภาพรวม: อาจเปลี่ยนตอนลงรายละเอียดของแต่ละ entity

| Entity | เก็บอะไร |
|---|---|
| User | บัญชี |
| Campaign | GM, Player, invite link, Setting module |
| Setting module | Content library: Lineage, Class, Skill, Technique, Item template, Condition + สถานะ publish |
| Character | อยู่ใน loadout ของ Player หรือสำเนาใน Campaign; Setting module, Attribute, Lineage, Class, Skill ที่มี, ประวัติ SP, HP / Mana ปัจจุบัน, equipment, inventory, Technique Slot, Condition ที่ติด |
| Item instance | อ้างอิง template + durability / Mana ปัจจุบันของชิ้นนั้น |
| Scene | Map, grid, token, fog |
| Combat | ลำดับ Initiative, round, action / RP ที่เหลือของแต่ละ unit |
| Session | ช่วงเล่นแต่ละครั้ง (GM เริ่ม / จบ) |
| Log | Dice roll, Action card (ปุ่ม, ผลทอย, สถานะล็อก) |
| Edit history | การแก้ไข character / Item |

## ผลของ Skill / Item / Technique `APPROVED`
- Field ตัวเลขเฉพาะที่ auto ต้องใช้ (→ `scope.md` จุด auto) เช่น Armor +1, EC +X, Proficiency mod, cost, แก้สูตร
- ผลอื่น: ข้อความอิสระ → GM ตัดสิน

## Template vs instance `APPROVED`
| ข้อมูล | แบบ | GM แก้ template |
|---|---|---|
| Item | สำเนาแยกชิ้น | ของที่มีอยู่ไม่เปลี่ยน (แก้รายชิ้นได้) |
| Skill / Technique / Condition | อ้างอิง template | เปลี่ยนตามทั้งหมด |

## ศัตรู / NPC `APPROVED`
- ใช้ model เดียวกับ Character
- GM สร้างแบบย่อได้: ข้ามกฎ point-buy, แก้ค่าใดก็ได้ (P5)

## Edit history `APPROVED`
- เก็บ ใคร / แก้อะไร / เมื่อไหร่ สำหรับ character และ Item
- ใช้ย้อนกลับเมื่อแก้ผิด

## Character

### Field `APPROVED`
| กลุ่ม | Field | อ้างอิง |
|---|---|---|
| ตัวตน | owner, ที่อยู่ (loadout / Campaign), ต้นฉบับที่คัดลอกมา, Setting module, ประเภท (PC / NPC), สถานะ approve | `00-goals.md` |
| ข้อมูล | ชื่อ, portrait, Notes (รูปลักษณ์ / Background / บันทึกอิสระ) | `flows.md` F3 |
| Build | Lineage, Class, Attribute 6 ตัว (ค่า + point สะสม), Skill (+ ที่มา), Technique ที่รู้ (+ ที่มา), Technique Slot | `../1-mechanic/` |
| SP | ประวัติการได้รับ | `../1-mechanic/character.md` |
| ค่าปัจจุบัน | HP, Mana, RP, Death save (สำเร็จ / ล้มเหลว) | `flows.md` CS2 |
| Condition | Condition, round ที่เหลือ, CC ของผู้ทำให้ติด, จำนวนที่ติดซ้ำ | `../1-mechanic/combat.md` |
| ของ | Equipment ตาม slot, inventory (item instance + ช่อง), เงิน | `../1-mechanic/item.md` |

### ข้อตกลง `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| DM1 | ค่าสูงสุด / Derived stats | ไม่เก็บ → คำนวณจากสูตร (AU1) + field override ต่อ stat ให้ GM (แสดงใน CS1) |
| DM2 | SP | เก็บประวัติแต่ละครั้ง (จำนวน, วันที่, Session, หมายเหตุ) → คำนวณยอดรวม / Tier; SP ที่ใช้ = คำนวณจาก Skill ที่ซื้อ |
| DM3 | Class | list ของ Class ที่เคยได้ + ป้าย "Class ตอนสร้าง" + ป้าย "Class ปัจจุบัน" (GM เลือก, เป็น Class เก่าได้); ลำดับขั้น Class = ข้อความ |
| DM4 | ที่มาของ Skill / Technique | ป้าย: ซื้อด้วย SP / Class / Lineage / Item / GM ให้; Item ถอด → Technique จาก Item หายด้วย |

## Item

### Item template `APPROVED`
| กลุ่ม | Field |
|---|---|
| ทั่วไป | ชื่อ, icon, ประเภท, น้ำหนัก, มูลค่า, ข้อความรายละเอียด |
| อาวุธ / Shield | Proficiency, damage dice, Action type, Durability สูงสุด, properties (+ ค่า X) |
| เกราะ | Proficiency, Armor, Durability สูงสุด, property |
| กระเป๋า | จำนวนช่อง |
| ของใช้สิ้นเปลือง | จำนวนซ้อนสูงสุดต่อช่อง |
| อุปกรณ์ที่มี Mana | Mana สูงสุด, อัตราฟื้น (ข้อความ) |
| ผลเพิ่มเติม | field ตัวเลข (D1), Technique ที่ได้จาก item |

### Item instance `APPROVED`
- สำเนาของ template (แก้ทุก field รายชิ้นได้ → Template vs instance)
- ตำแหน่ง: equipment slot / ช่องใน inventory
- Durability / Mana ปัจจุบัน, จำนวน (ของใช้สิ้นเปลือง)
- พัง = durability 0 (คำนวณ ไม่เก็บ)

### ประเภท `APPROVED`
- อาวุธ / Shield / เกราะ / เครื่องประดับ / กระเป๋า / ของใช้สิ้นเปลือง / อื่นๆ
- ออกแบบให้เพิ่มประเภทได้ในอนาคต: ทีมพัฒนาเพิ่มใน core (ประเภทใหม่มักต้องมี field / กฎใหม่)

## Skill

### Field `APPROVED`
| กลุ่ม | Field |
|---|---|
| ทั่วไป | ชื่อ, icon, ข้อความรายละเอียด, ประเภท (Proficiency / Attribute / Origin / อื่นๆ), Skill tier, SP |
| จัดกลุ่ม | Tree ที่สังกัด (ไม่มีได้) |
| เงื่อนไข | เงื่อนไขการได้ |
| ผล | field ตัวเลข (D1), Technique / action ที่ได้ |

### ข้อตกลง `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| SK1 | เงื่อนไขการได้ | เก็บเป็นโครงสร้าง (มี Skill X / Class ปัจจุบัน = Y / Attribute ≥ N / character Tier ≥ T), รวมแบบ "และ" / "หรือ" ได้ → app ตรวจตอนเรียน, GM ข้ามได้; สิทธิ์เรียน Skill ของ Class เก็บที่นี่ที่เดียว |
| SK2 | Proficiency skill | 1 tier = 1 Skill, tier สูงกว่ามีเงื่อนไข = tier ก่อนหน้า |
| SK3 | Tree | จัดกลุ่มด้วย Tree, เชื่อมกันด้วยเงื่อนไข (SK1); รูปแบบ UI ยังไม่กำหนด (→ `scope.md` S7) |

## Technique

### Field `APPROVED`
| กลุ่ม | Field |
|---|---|
| ทั่วไป | ชื่อ, icon, Art / Spell, ข้อความรายละเอียด, Action type (รวม Reaction), ระยะ, พื้นที่ |
| Reaction | เงื่อนไขที่ทำงาน (ข้อความ) |
| ตัดสินผล | Attack Roll vs EC / CC vs Resist Roll (CC: WIT / PRE, Attribute ที่ Resist ได้) / สำเร็จทันที |
| ผล | damage dice + mod, Condition ที่ทำให้ติด |
| Cost | durability (รวม −1 แล้ว), Mana ของ character, Mana ของอุปกรณ์, RP (Reaction) |
| Upcast | ข้อความ (Spell) |

### ข้อตกลง `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| TQ1 | ปุ่มบน Action card | app สร้างจาก field (ทอยโจมตี, CC, ทอย damage, หัก cost) + GM เพิ่มปุ่มทอยเองได้ (สูตร เช่น `1d6`) |
| TQ2 | Reaction | Action type "Reaction" (1 RP) + field เงื่อนไข |

## Condition

### Field `APPROVED`
| กลุ่ม | Field |
|---|---|
| ทั่วไป | ชื่อ, icon, ข้อความรายละเอียด |
| ผล | field ตัวเลข (D1) เช่น Movement = 0, Disadvantage (Attack Roll / ทุกอย่าง), ผู้โจมตีได้ Advantage, Action type ช้าลง, เหลือ 1 action, ใช้ Reaction ไม่ได้, เสีย HP ต้น turn |
| การหมดผล | จำนวน round / Resist Roll vs CC (+ Attribute ที่ใช้ได้) / ทั้งคู่ / เงื่อนไขข้อความ |
| ติดซ้ำ | ต่อระยะเวลา / ผลแรงขึ้น / ใช้อันใหม่แทน / หักล้างกับ Condition ที่ระบุ |

### ข้อตกลง `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| CN1 | Condition กับปุ่มทอย | AU8 (→ `scope.md`) |
| CN2 | เสีย HP ต้น turn | tracker ขึ้นป้ายเตือนต้น turn + ปุ่ม "หัก damage" (แบบ AU4) |

## Lineage

### Field `APPROVED`
- ชื่อ, icon, ข้อความรายละเอียด, Skill set, Proficiency SP, Origin SP
- Core (Imagian): ข้อมูลในตัว ไม่อยู่ใน module (→ `flows.md` GE1)

## Class

### Field `APPROVED`
- ชื่อ, icon, ข้อความรายละเอียด, item เริ่มต้น (Item template + จำนวน), Skill set ตอนสร้าง
- Skill ที่เรียนได้: ไม่เก็บที่ Class → เงื่อนไขของ Skill (SK1)

### ข้อตกลง `APPROVED`
- LC1: Skill set ตอนสร้าง = list บน Class / Lineage; สิทธิ์เรียน = SK1

## Campaign

### Field `APPROVED`
| กลุ่ม | Field |
|---|---|
| ทั่วไป | ชื่อ, GM, Setting module, scene ที่ Player เห็น (`flows.md` PV1) |
| สมาชิก | User, บทบาท, character ใน Campaign + สถานะ approve |
| Invite | link + สถานะ (เปิด / ยกเลิก) |
| ตั้งค่า | Player ขยับ token เองได้ (`flows.md` E2), กฎ HP 0 (`../1-mechanic/combat.md`) |

## Session

### Field `APPROVED`
- Campaign, เวลาเริ่ม / จบ (GM กด)
- Log และการให้ SP ผูกกับ Session

## Scene

### Field `APPROVED`
| กลุ่ม | Field |
|---|---|
| Map | ชื่อ, รูป, ขนาดช่อง + ตำแหน่ง grid |
| Fog | พื้นที่ที่เปิดแล้ว |
| Token | ตัวที่ผูก (character / NPC / ไม่ผูก = รูป + ชื่อ), ตำแหน่ง, ซ่อนจาก Player |

## Combat

### Field `APPROVED`
| กลุ่ม | Field |
|---|---|
| ทั่วไป | Scene, round, turn ปัจจุบัน, สถานะ (กำลังสู้ / จบ) |
| ผู้ร่วม | unit, Initiative + ลำดับ, action ที่เหลือ, RP ที่เหลือ, ใช้ turn แล้ว |
| Snap Turn | ผู้ขอ, สถานะ (รอ / confirm / ยกเลิก) |

## Log

### Field `APPROVED`
| กลุ่ม | Field |
|---|---|
| ทั่วไป | Session, ประเภท (dice / Action card / ระบบ), ผู้ทำ, เวลา, การมองเห็น (ทุกคน / GM ทอยลับ) |
| Dice | สูตร, Adv/Dis, ผลแต่ละลูก, ผลรวม, Crit / Fumble |
| Action card | ที่มา (action / Technique / item), ผู้ทำ, ปุ่ม, ประวัติผลทอย (AC1), สถานะ (เปิด / confirm) |
