# Scope

## Feature `APPROVED`
| # | Feature | รอบ |
|---|---|---|
| S1 | Account + Campaign + loadout (สร้าง Campaign, invite link, บทบาท GM / Player, loadout character) | MVP |
| S2 | สร้าง character (point-buy, Lineage, Class, SP ตอนสร้าง) | MVP |
| S3 | Character sheet (Derived stats, Tier, Technique Slot, inventory + น้ำหนัก) | MVP |
| S4 | Dice (2d10, Adv/Dis, Crit/Fumble) | MVP |
| S5 | VTT (map, grid, token, วัดระยะเป็นช่อง) | MVP |
| S6 | Combat tracker (Initiative, action, RP, Snap Turn, HP, Condition, durability, Mana) | MVP |
| S7 | ใช้ SP / เรียน Skill | MVP: list, ภายหลัง: skill tree แบบภาพ (P7) |
| S8 | GM editor (Item, Skill, Technique, Condition, Class, Lineage, แก้ character ได้ทุกเมื่อ ตาม P5) | MVP: form พื้นฐาน |
| S9 | Setting module | MVP: entity + publish, ภายหลัง: export / import |
| S10 | Rule automation ขั้นสูง (Speed advantage, ฉวยโอกาสโจมตี, เงื่อนไข Reaction) | ภายหลัง |
| S11 | Fog of war | MVP |
| S12 | Action card log | MVP |
| S13 | Chat / voice / video | ไม่ทำ (ใช้ app อื่น) |
| S14 | แสง / เสียง บน map | ภายหลัง |
| S15 | Grid หกเหลี่ยม (เลือกต่อ scene) | ภายหลัง |

## Rule automation `APPROVED`
- Default: manual ทั้งหมด (GM / Player หักลบตัวเลขเอง)
- จุดที่ทำ auto → ดูหัวข้อ "จุด auto"

## Dice visibility `APPROVED`
- ทุกการทอยแสดงใน log ให้ทุกคนเห็น
- GM ทอยลับได้: Player เห็นว่ามีการทอยลับ แต่ไม่เห็นผล

## Action card `APPROVED`
- Player / GM กดใช้ action → card ขึ้นใน log ให้ทุกคนเห็น
- Card แสดงรายละเอียด (เช่น ชื่อ Technique, cost) + ปุ่มสิ่งที่ต้องทำ + ปุ่ม confirm
- ปุ่มทอยบน card: กด 1 ครั้ง = ได้ 1 ผล, กดอีก = ได้ผลใหม่
- GM กด confirm → card ล็อก กดปุ่มไม่ได้อีก

ตัวอย่าง flow: ใช้ Technique โจมตี
1. Player กด Technique → card ขึ้น (ชื่อ, cost)
2. GM / Player หัก cost (ถ้าต้องหักตอนนั้น)
3. Player / GM กดทอยโจมตีบน card
4. GM เทียบกับ EC ของเป้าหมาย → ถามเป้าหมายว่าจะใช้ Reaction ไหม → ตัดสินผ่าน / ไม่ผ่าน
5. ผ่าน → Player / GM กดทอย damage บน card
6. GM / เป้าหมาย หัก HP เอง
7. GM กด confirm → card ล็อก

### รายละเอียด Action card `APPROVED`
| # | เรื่อง | ข้อตกลง |
|---|---|---|
| AC1 | กดทอยซ้ำ | เก็บทุกผลบน card (เห็นว่ากดกี่ครั้ง ผลอะไรบ้าง) |
| AC2 | ผู้กดปุ่มได้ | เจ้าของ action + GM |
| AC3 | ปลดล็อก card | GM ปลดล็อกได้ (P5) |
| AC4 | ที่มาของปุ่มบน card | ข้อมูลของ action นั้นกำหนด (เช่น Technique ระบุ: ทอยโจมตี, ทอย damage, cost) |

## จุด auto `APPROVED`
| # | จุด | ทำงานเมื่อ |
|---|---|---|
| AU1 | คำนวณ Derived stats, Modifier, Tier จาก SP | ตลอด (sheet) |
| AU2 | สูตรทอยบนปุ่ม (2d10 + mod, Adv/Dis, ตรวจ Crit/Fumble) | กดทอย |
| AU3 | ปุ่ม "หัก cost" บน card → หัก Mana / durability จากแหล่งที่ระบุ | กดปุ่ม |
| AU4 | ปุ่ม "หัก damage" → เลือกเป้าหมาย, หัก Armor แล้วหัก HP | กดปุ่ม |
| AU5 | เรียงลำดับ Initiative | ทอย Initiative |
| AU6 | รวมน้ำหนักที่แบก + แจ้งเตือน Encumbered | ตลอด (sheet) |
| AU7 | หัก action ตาม Action type ของ card (GM แก้ตัวเลขได้) | GM confirm card |
| AU8 | ปุ่มทอยเปิด Adv/Dis จาก Condition ของผู้ทอย (ผู้ทอย / GM สลับปิดได้); Condition ของเป้าหมาย = ป้ายเตือนบน card | กดทอย |
