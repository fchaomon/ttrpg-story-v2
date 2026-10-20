# Flows

## หน้าจอ `APPROVED`
- ภาพรวม: อาจเปลี่ยนตอนลงรายละเอียดของแต่ละหน้าจอ

| # | หน้าจอ | ผู้ใช้ | ช่วง |
|---|---|---|---|
| F1 | Campaign list + สร้าง / เข้าร่วม Campaign + loadout character | ทุกคน | เตรียมเกม |
| F2 | สร้าง character (ทีละขั้น) | Player / GM | เตรียมเกม |
| F3 | Character sheet (ใช้ SP, เรียน Skill, equipment, inventory, Technique Slot) | Player / GM | ทุกช่วง |
| F4 | GM editor (Setting module, NPC) | GM | เตรียมเกม |
| F5 | Play view (map, token, fog, combat tracker, log + Action card) | ทุกคน | ระหว่างเล่น |
| F6 | จอกลาง | ดูอย่างเดียว | เล่นที่โต๊ะจริง |
| F7 | Campaign settings (เปิดจาก F1) | GM | นอกการเล่น |

## Play view บนมือถือ `APPROVED`
- มือถือ: แยก tab Map / Sheet / Log
- PC: แสดงพร้อมกัน

## การขยับ token `APPROVED`
- Default: GM ขยับได้ทุกตัว
- GM เปิด / ปิด option ให้ Player ขยับ token ตัวเองได้
- ช่วง combat: Player ขยับ token ตัวเองได้ใน turn ตัวเองเสมอ (รวม Snap Turn)

## Snap Turn `APPROVED`
กฎ → `../1-mechanic/combat.md`

1. Player กดปุ่มขอ Snap Turn → ขึ้นสถานะ "ขอ Snap Turn" (ขอได้หลายคน, แสดงทุกคน, app เรียงตาม Initiative)
2. GM confirm หรือยกเลิกคำขอแต่ละอัน (ข้ามลำดับได้ ตาม P5)
3. GM confirm → หัก 1 RP → Player คนนั้นเข้า Snap Turn (ยกเลิก = ไม่เสีย RP)
4. จบ Snap Turn → Player คนนั้นสถานะ "ใช้ turn แล้ว" → ไปคนถัดไปที่ confirm แล้ว → ครบ → กลับไป turn ของคนที่ถูกแทรก

## Fog of war `APPROVED`
- GM ระบายเปิด / ปิดพื้นที่เอง (manual)

## จอกลาง `APPROVED`
- GM สร้าง link ดูอย่างเดียว ไม่ต้อง login
- แสดง map + fog ตามมุมมอง Player

## F3 Character sheet
- Layout (มือถือ / PC): ยังไม่กำหนด
- Hover = ดู detail (มือถือ: tap)

### ส่วนของหน้า `APPROVED`
| # | ส่วน | เนื้อหา |
|---|---|---|
| CS-A | Header | Portrait, ชื่อ, Lineage, Class, Tier (จาก SP), HP (ปัจจุบัน / สูงสุด), Condition เป็น icon (hover → detail), ตัวชี้ Death save (สำเร็จ / ล้มเหลวกี่ครั้ง) บน portrait, ปุ่ม Rest |
| CS-B | Attribute | 6 ตัว + mod + point สะสม (เช่น `+2(1)`) |
| CS-C | Combat | Derived stats: Mana, RP, EC, Initiative, Movement + list action / Technique ที่ทำได้ + Technique Slot (ใช้ / TS) |
| CS-E | Skill | Skill ที่มีแยกตามประเภท (รวม Proficiency + mod), SP ที่ได้ / ใช้ / คงเหลือ, ปุ่มเรียน Skill (list → `scope.md` S7) |
| CS-G | Equipment | icon ของ item ในแต่ละ slot (hover → detail รวม durability) |
| CS-H | Inventory | Carry Capacity + น้ำหนักที่แบก, เงิน, ช่องของกระเป๋า + item ในแต่ละช่อง |
| CS-J | Notes | แบ่งหัวข้อชัดเจน |

- Action / Technique ใน CS-C แสดง: Attack Roll, CC, damage dice, ข้อความรายละเอียด

### กฎของหน้า `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| CS1 | ที่มาของตัวเลข | กด stat → เห็นที่มา (base + Attribute + Skill + Item) |
| CS2 | สิทธิ์แก้ไข | Player: ค่าปัจจุบัน (HP, Mana, RP, durability, Death save), ใช้ SP, จัด equipment / inventory / Technique Slot; GM เท่านั้น: ค่าพื้นฐาน (Attribute, SP ที่ได้รับ, ค่าสูงสุด, Skill ที่ GM ให้) |
| CS3 | เปลี่ยน Technique Slot ระหว่าง combat | ไม่ล็อก แต่ขึ้นคำเตือน |
| CS4 | ปุ่ม Rest | อยู่ที่ CS-A |
| CS5 | Player ดู sheet คนอื่น | เห็นสรุป (ชื่อ, แถบ HP, Condition); sheet เต็มเฉพาะเจ้าของ + GM |
| CS8 | หัวข้อ Notes | รูปลักษณ์ / Background / บันทึกอิสระ |
| CS9 | เงิน | ตัวเลขเดียว (กฎ → `../1-mechanic/item.md`) |

### รายละเอียดเพิ่ม `APPROVED`
| # | เรื่อง | ข้อเสนอ |
|---|---|---|
| CS6 | List action ใน CS-C | Action พื้นฐาน (`../1-mechanic/combat.md`) + โจมตีด้วยอาวุธที่ถือ + Technique ใน slot; กด → สร้าง Action card (`scope.md` S12) |
| CS7 | ปุ่ม Rest | Player กดให้ตัวเองได้ + GM กดให้ทั้ง party ได้; ผลขึ้น log |

## F2 สร้าง character
- สร้างใน loadout ของ Player (→ `00-goals.md` Campaign)

### ขั้นตอน `APPROVED`
| # | ขั้น | เนื้อหา | อ้างอิง |
|---|---|---|---|
| CC-0 | Setting module | เลือก module ที่ publish | `00-goals.md` |
| CC-1 | Lineage | Imagian หรือ Lineage ของ module → กำหนด SP ตอนสร้าง | `../1-mechanic/character.md` |
| CC-2 | Class | เลือก Class → แสดง item + Skill set ที่ได้ | `../1-mechanic/character.md` |
| CC-3 | Attribute | Point-buy budget 3 (รองรับ `+2(1)`) | `../1-mechanic/character.md` |
| CC-4 | Skill | ใช้ Proficiency SP / Origin SP | `../1-mechanic/skill.md` |
| CC-5 | ข้อมูล | ชื่อ, portrait, Notes | F3 CS8 |
| CC-6 | Review | preview sheet → ยืนยัน | F3 |

### กฎของหน้า `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| CC1 | ตรวจกฎ | Player ผิดกฎ → ไปขั้นต่อไม่ได้; GM ข้ามได้ (P5) |
| CC2 | ลำดับขั้น | บังคับตามลำดับ ย้อนกลับแก้ได้ |
| CC3 | บันทึก | ร่างอัตโนมัติ กลับมาทำต่อได้ |

## F4 GM editor

### ส่วนของหน้า `APPROVED`
| # | ส่วน | เนื้อหา |
|---|---|---|
| GE-A | Module list | สร้าง module, ตั้ง publish, เลือก module ที่จะแก้ |
| GE-B | Content editor | form: Lineage, Class, Skill, Technique, Item template, Condition (field ตัวเลข + ข้อความอิสระ → `data-model.md`); หน้า Class แสดง list Skill ที่เรียนได้ (รวบรวมจาก SK1, อ่านอย่างเดียว) |
| GE-C | NPC | สร้างแบบย่อ (→ `data-model.md`) |

### กฎของหน้า `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| GE1 | Content ของ core (Imagian, Condition พื้นฐาน, Action พื้นฐาน) | ข้อมูลในตัว ทุก module ใช้ได้ แก้ไม่ได้ |
| GE2 | Module ที่คนอื่น publish | คัดลอกเป็น module ของตัวเองแล้วแก้ต่อ |
| GE3 | NPC | template อยู่ใน module; ใน Campaign = สำเนาแยกตัว |
| GE4 | ลบ content ที่มีคนใช้ | ลบไม่ได้ → archive (ซ่อนจากการเลือกใหม่, ของเดิมใช้ต่อได้, นับเป็น "ไม่มีอยู่" ในเกณฑ์เลือก character เข้า Campaign) |

## F7 Campaign settings

### ส่วนของหน้า `APPROVED`
- Approve / ปฏิเสธ character ที่ขอเข้า Campaign
- ให้ SP, assign Class
- แก้ character (P5)
- Invite link, สมาชิก

## F5 Play view

### ส่วนของหน้า `APPROVED`
| # | ส่วน | เนื้อหา |
|---|---|---|
| PV-A | Map | grid, token, fog, วัดระยะเป็นช่อง |
| PV-B | Combat tracker | ลำดับ Initiative, turn ปัจจุบัน, round, action / RP ที่เหลือของแต่ละ unit, คำขอ Snap Turn |
| PV-C | Log | dice, Action card |
| PV-D | Sheet | F3 ของตัวเอง (GM: unit ที่เลือก) |
| PV-E | GM toolbar | ระบาย fog, วาง NPC, เริ่ม / จบ combat, ทอยลับ, สลับ scene |

### กฎของหน้า `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| PV1 | Scene | 1 Campaign มีหลาย scene; GM เลือก scene ที่ Player เห็น |
| PV2 | Map | GM อัปโหลดรูป + วาง grid ทับ (ปรับขนาดช่องได้) |
| PV3 | เริ่ม combat | GM เลือก token → เริ่ม → ทุก unit ทอย Initiative ผ่าน card → app เรียง (AU5) |
| PV4 | นับ action | AU7 (→ `scope.md`) |
| PV5 | Grid | → `../1-mechanic/combat.md` Grid (หกเหลี่ยม → `scope.md` S15) |

## F1 Campaign list + loadout

### ส่วนของหน้า `APPROVED`
| # | ส่วน | เนื้อหา |
|---|---|---|
| CL-A | Campaign ของฉัน | แยก GM / Player, ปุ่มเข้า F5, ปุ่ม F7 (GM) |
| CL-B | สร้าง Campaign | ชื่อ + เลือก Setting module (ของตัวเอง / publish) |
| CL-C | Loadout | character ของฉัน, ปุ่มสร้าง (F2), คัดลอกจาก Campaign กลับมา |
| CL-D | คำเชิญ | เปิด invite link → เลือก character (แสดงตัวที่เลือกได้ / ไม่ได้ + เหตุผล) → ส่งให้ GM approve |

### กฎของหน้า `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| CL1 | character ต่อ Player ใน 1 Campaign | 1 ตัว (เปลี่ยนตัว: GM จัดการใน F7) |
| CL2 | ผู้สร้าง Campaign | ทุก account (บทบาท GM / Player ผูกกับ Campaign) |

## F6 จอกลาง
- → หัวข้อ "จอกลาง"
