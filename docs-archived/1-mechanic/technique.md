# Technique

## นิยาม `APPROVED`
- Technique = ชื่อรวมของท่าพิเศษ
  - Art = ท่ากายภาพ
  - Spell = ท่าเวท
- ได้มาจาก: Skill, Item, Event, GM มอบให้
- การตัดสินผล: แต่ละ Technique กำหนดเอง (Attack Roll vs EC / CC vs Resist Roll / สำเร็จทันที)
- Action type: แต่ละ Technique กำหนดเอง

## Technique Slot `APPROVED`
- จำนวน slot (TS) → `character.md`
- เลือก Technique ใส่ slot ก่อนเข้า combat
- เปลี่ยนได้ตอนพัก (story: ทบทวน Technique ที่เคยเรียนแต่ลืมไป)
- อาจมี Skill ที่เปลี่ยนระหว่าง combat ได้ (ยังไม่กำหนด)

## Resource `APPROVED`
- แต่ละ Technique กำหนด resource เอง (ใช้หลายแบบพร้อมกันได้)

| Resource | ที่มา | การฟื้นฟู |
|---|---|---|
| Durability ของอาวุธ | อาวุธที่ใช้ (cost ที่ Art ระบุ รวม −1 จากการโจมตีโดนแล้ว → `combat.md`; Art พลาด = เสีย cost เต็ม); Technique ที่ใช้ร่างกาย → ไม่มี durability cost (cost อื่นได้) | → `item.md` |
| Mana ของ character | Origin skill / Lineage skill set | action ฟื้น Mana (ได้จาก Skill ที่ปลดล็อก Mana) + พักสั้น / พักยาว (ปริมาณต่างกัน) |
| Mana ของอุปกรณ์ (เช่น คทา ลูกแก้ว) | อุปกรณ์ | ฟื้นเองตามเวลา → GM บอกปริมาณ (story: วัสดุดูดซับ mana จากธรรมชาติ) |

### Mana ของ character `APPROVED`
- Max Mana เริ่มต้น: Origin skill / Lineage skill set ที่ปลดล็อก Mana กำหนด
- เพิ่ม Max Mana ได้ภายหลังผ่าน Skill

### Mana scale `APPROVED`
- Mana : ระดับความแรง = 1 : 1 (ขั้นแรก = 1 Mana, ขั้นที่แรงกว่า = 2 Mana, ...)
- Upcast (เฉพาะ Spell): จ่าย Mana เพิ่ม → เพิ่มประสิทธิภาพ
- Upcast ได้ต้องเรียน Skill ที่ unlock Upcast ก่อน

## Balance `APPROVED`
- การฟื้น HP ของ Support ใน Balance benchmark (→ `combat.md`) คิดจาก Technique
- การฟื้นจาก item คิด balance แยก (มีปัจจัยราคา)
- Mana ของอุปกรณ์ช่วงต้น: ใช้ Spell 1 Mana ได้ ~4 ครั้ง
- Art ช่วงต้น: durability cost 2–4
