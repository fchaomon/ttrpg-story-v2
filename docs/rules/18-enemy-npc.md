# ศัตรู / NPC

## Component ของ monster — `DRAFT`
- monster 1 ชนิด = 1 ชุด card

| Card | เทียบกับผู้เล่น | ข้อมูล |
|---|---|---|
| Monster card | Character card | คุณลักษณะ + resource ต่างๆ |
| Monster skill card | Skill card | skill ที่มาเป็นชุดกับ monster card |
| Monster action card | Action card | action ที่มาเป็นชุดกับ monster card |

## Monster card — `DRAFT`
- resource ทุกค่า (HP, RP, Stamina ฯลฯ) **พิมพ์ตัวเลขตรงๆ** ไม่คำนวณจากคุณลักษณะ
- monster ใช้ action/reaction พื้นฐานที่ไม่ต้องมี card ได้เหมือนตัวละคร: เดิน, โจมตีพื้นฐาน, โจมตีฉวยโอกาส, dodge, interactive action
- monster card ระบุค่าของโจมตีพื้นฐานเอง (damage, ระยะ, คุณลักษณะที่ใช้) แทนการอ้างอิงอาวุธ

## Monster ชนิดเดียวกันหลายตัว — `DRAFT`
- ใช้ card ชุดเดียวร่วมกัน แยกตัวด้วยหมายเลขบน standee, HP token แยกตามหมายเลข
- skill/action card ใช้ร่วมกันทั้งกลุ่ม (cooldown และจำนวนครั้งนับรวม)
- card ที่ติด cooldown หมุนตอนต้น turn ของ monster ตัวแรกในกลุ่มตามลำดับ initiative
- หลักออกแบบ: monster ระดับล่างที่มาหลายตัวต้องเรียบง่าย / monster ซับซ้อน (เช่น boss) มีตัวเดียวต่อ encounter

## Check deck ของ monster — `DRAFT`
- GM ใช้ check deck กลาง 1 กองร่วมกันสำหรับ monster ทั่วไป สูตรเหมือนผู้เล่น
- boss มี check deck ของตัวเอง (custom ได้ เพื่อสร้างเอกลักษณ์)

## ระดับ monster — `DRAFT`
- ตัวเลขเป็นค่าอ้างอิงตั้งต้น ปรับหลัง playtest

| ระดับ | HP | คุณลักษณะที่ใช้โจมตี | damage | ลักษณะ | แต้ม encounter |
|---|---|---|---|---|---|
| ลูกกระจ๊อก | 1 (โดนครั้งเดียวล้ม) | 1–2 | 2 | มาเป็นฝูง, action 1 ใบ | 1 |
| ปกติ | 5–7 | 2–3 | 2–3 | เทียบผู้เล่น 1 คน | 2 |
| หัวหน้า | 10–14 | 3–4 | 3 | skill พิเศษ 1–2 ใบ | 4 |
| Boss | 20+ | 4+ | 3–4 | check deck ของตัวเอง | 8 |

- **Action economy ของ boss:** ไม่มีกฎกลาง กำหนดผ่าน card ของ boss แต่ละตัว (เช่น ได้ 2 turn ต่อ round, ชิงจังหวะฟรี)

## การจัด encounter (แนวทาง GM) — `DRAFT`
- งบ encounter ปกติ = จำนวนผู้เล่น × 2 แต้ม
- ง่าย ×0.5 / ยาก ×1.5
- ตัวอย่างผู้เล่น 4 คน (8 แต้ม): ปกติ 4 ตัว / หัวหน้า 1 + ลูกกระจ๊อก 4 / boss 1
- **คำเตือน GM:** จำนวนตัวศัตรูมีผลมากกว่าแต้ม เพราะทุกตัวได้ turn ของตัวเอง
  - ผลจำลอง ผู้เล่น 2 คน level 1 vs โจรระดับปกติ: 2 ตัว ชนะ 98% / 3 ตัว ชนะ 62% / 4 ตัว ชนะ 8%
  - เพิ่มความยากด้วยการเพิ่มจำนวนตัว ให้ค่อยๆ เพิ่มทีละตัว

## Monster ตามช่วง — `DRAFT`
- monster ใช้ 3 ช่วงเหมือนผู้เล่น (ต้น / กลาง / ท้าย)
- monster card แสดงค่าแยกตามช่วง → ชนิดเดียวใช้ได้หลายช่วง (บางชนิดอาจมีแค่บางช่วง)
- monster skill/action card ใช้ระดับการใช้เหมือนผู้เล่น: ใช้ได้ถึงระดับตามช่วงของ monster
