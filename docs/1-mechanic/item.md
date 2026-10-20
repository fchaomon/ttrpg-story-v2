# Item

## Equipment slot `APPROVED`
| Slot | หมายเหตุ |
|---|---|
| มือหลัก | — |
| มือรอง | โจมตีด้วยมือรอง: Attack Roll ได้ mod ปกติ, damage ไม่ได้ Attribute mod |
| เกราะ | slot เดียวที่ให้ Armor (Armor จาก Skill → `skill.md`) |
| เครื่องประดับ | ไม่จำกัดจำนวน, ไม่มี durability |
| กระเป๋า | ใส่ได้เฉพาะ item กระเป๋า → กำหนดขนาด inventory |

## Durability `APPROVED`
- ลดใน combat → `combat.md`
- Durability = 0 → พัง ใช้งานไม่ได้จนกว่าจะซ่อม
- Scale: ใช้ปกติแล้วพังใน session ที่ 3 (ช่วงก่อนจบ Tier เริ่มต้น)
- สมมติฐาน: ส่วนใหญ่ 2 combat ต่อ session (บางครั้ง 3)
- สมมติฐานอาวุธ: โจมตีโดน 4 ครั้งต่อ combat = ปกติ 2 + Art 2 (cost 3) → 16 ต่อ session
- สมมติฐานเกราะ (Tank): ถูกโจมตีโดน 9 ครั้งต่อ combat (3 ครั้ง / round × 3 round) → 18 ต่อ session

| Item | Durability เริ่มต้น | สถานะ |
|---|---|---|
| อาวุธ | 40 | `APPROVED` |
| เกราะ | 40 | `APPROVED` |

## Inventory `APPROVED`
- ขนาด inventory = จำนวนช่องของกระเป๋าที่ใส่
- น้ำหนักที่แบก = item ในกระเป๋า + เครื่องประดับ (item ที่สวมใส่อื่นไม่นับ)
- น้ำหนักที่แบก > Carry Capacity (→ `character.md`) → ติด Encumbered (→ `combat.md`)
- ทุก item มีน้ำหนัก รวมของใช้สิ้นเปลือง
- ของใช้สิ้นเปลือง: ซ้อนในช่องเดียวกันได้ถึงจำนวนสูงสุดที่ item กำหนด → น้ำหนักนับตามช่อง

| น้ำหนัก | ช่อง |
|---|---|
| เบา | 1 |
| ปกติ | 2 |
| หนัก | 3 |
| หนักมาก | 4 |

## เงิน `APPROVED`
- สกุลเดียว (ชื่อตาม setting)
- ไม่มีน้ำหนัก ไม่ใช้ช่อง inventory

## ซ่อม `APPROVED`
- ร้านช่าง: จ่ายเงิน (ค่าซ่อม: GM / setting module กำหนด)
- Skill ที่ให้ action ซ่อมเอง (อาจมี Skill เสริมประสิทธิภาพ)

## Weapon template `APPROVED`
| ค่า | หมายเหตุ |
|---|---|
| Proficiency skill | เช่น ดาบ |
| Damage dice | benchmark → `combat.md` |
| Action type ของการโจมตี | แต่ละอาวุธกำหนดเอง |
| Durability | — |
| น้ำหนัก | ตามตารางน้ำหนัก |
| มูลค่า | setting module กำหนด |
| Properties | ดูด้านล่าง |

## Weapon properties `APPROVED`
| Property | ผล |
|---|---|
| Ranged (X) | โจมตีระยะไกลได้ X ช่อง; ไม่มี property นี้ = อาวุธระยะใกล้ |
| Reach (X) | อาวุธระยะใกล้ที่โจมตีเป้าหมายห่างเกิน 1 ช่องได้ ถึง X ช่อง |
| Style | Power = MIG, Precision = FIN, Adaptive = MIG หรือ FIN ที่สูงกว่า, None = ไม่มี mod |
| Thrown | ขว้างใช้ Damage dice ของอาวุธ |
| Two-Handed | ต้องถือในมือหลัก และถืออะไรในมือรองไม่ได้ |
| Versatile | อาวุธมือเดียว ถือในมือหลักแล้วเลือกถือ 2 มือได้ → Damage dice ขึ้น 1 ขั้น |
| Parry (X) | Parry ได้เฉพาะอุปกรณ์ที่มี property นี้ → EC +X (พื้นฐาน X = 2) |

- ขั้น dice: d4 → d6 → d8 → d10 → d12
- ขว้างของที่ไม่มี Thrown → damage ตามน้ำหนัก: เบา d4, ปกติ d6, หนัก d8, หนักมาก d10

## Shield `APPROVED`
- ใช้ Weapon template + properties
- Damage dice พื้นฐาน: d4

## Armor template `APPROVED`
| ค่า | หมายเหตุ |
|---|---|
| Proficiency skill | — |
| Armor | benchmark → `combat.md` |
| Durability | — |
| น้ำหนัก | ตามตารางน้ำหนัก |
| มูลค่า | setting module กำหนด |
| Properties | ดูด้านล่าง |

## Armor properties `APPROVED`
- Trade-off (Armor / Durability ของแต่ละ property): กำหนดตอน design item
| Property | ผล |
|---|---|
| Heavy | EC ไม่ได้ Attribute mod |
| Medium | EC ได้ Attribute mod ไม่เกิน +3 |
| ไม่มี | EC ได้ Attribute mod เต็ม |
