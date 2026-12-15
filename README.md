# dn3_skill

คลัง skill สำหรับ agent (OpenCode / Claude Code) — แต่ละ skill อยู่ในโฟลเดอร์ของตัวเอง มี `SKILL.md` เป็นไฟล์หลัก

## skill ที่มี

| skill | ใช้ทำอะไร |
| --- | --- |
| [`article`](skills/coding/article/SKILL.md) | เขียนบทความ/บล็อกภาษาไทยสไตล์เบียว ล้ออนิเมะ-มังงะ ปิดท้ายประโยคด้วยคำสร้อยญี่ปุ่น (เดสึ, จัง, นะโนะดะ, …) — [ฉบับภาษาไทย (อ่านง่าย)](skills/coding/article/SKILL.th.md) |

## โครงสร้าง

```
skills/
└── coding/
    └── article/
        └── SKILL.md
```

- `skills/` = ต้นฉบับ (source of truth) ที่ commit ขึ้น git
- `.agents/skills/` = สำเนาที่ติดตั้งไว้ให้ agent ใช้ในเครื่องนี้ (ไม่ commit — ดู `.gitignore`)
- `skills-lock.json` = บันทึกว่า skill ไหนติดตั้งมาจากไหน ใช้ commit hash / hash ของเนื้อหาเพื่อตรวจการอัปเดต

## วิธีใช้

**ในเครื่องนี้** — แก้ที่ `skills/coding/article/SKILL.md` แล้วคัดลอกไปยังที่ติดตั้ง:

```bash
cp skills/coding/article/SKILL.md .agents/skills/article/SKILL.md
```

**จาก repo นี้** — ใช้ตัวติดตั้ง skill ของ agent แล้วชี้ไปที่ repo `suttipong9684/dn3_skill`
เมื่อแก้เนื้อหา skill แล้ว ให้ติดตั้ง/อัปเดตซ้ำเพื่อให้ `computedHash` ใน `skills-lock.json` ตรงกับไฟล์จริง

## การเขียน skill ใหม่

1. สร้าง `skills/<หมวด>/<ชื่อ-skill>/SKILL.md`
2. ใส่ frontmatter: `name` (ต้องตรงกับชื่อโฟลเดอร์) และ `description` ที่บอกทั้ง "ทำอะไร" และ "เรียกใช้เมื่อไหร่"
3. เขียนเนื้อหาแบบคำสั่ง (imperative) อธิบายเหตุผลของแต่ละข้อ ไม่ใช่กฎแข็ง ๆ
