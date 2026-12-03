# backend-api

Agent Skill ภาษาไทยสำหรับพัฒนาและแก้บั๊ก backend ในโปรเจกต์ ASP.NET Core ใช้แนวทางร่วมของทีมตั้งแต่ทำความเข้าใจคำขอ วางโครงสร้าง API เขียน test ไปจนถึงเตรียมการเปลี่ยนฐานข้อมูล

## Skill นี้ช่วยอะไร

- ไล่เส้นทางจาก Controller → Service → Repository และรักษาสัญญาของ API เดิม
- ถามเรื่องที่มีผลต่อวิธีแก้โดยเสนอช้อยส์พร้อมคำแนะนำ เช่น สิทธิ์ของ endpoint ใหม่
- ใช้ `ResultOutput` เมื่อเหมาะกับสัญญา API และตรวจรหัส `msgCode` ที่มีอยู่ก่อนเพิ่มรหัสใหม่
- ใช้ mock เป็นหลักในการทดสอบ และจัดทำไฟล์ `.sql` ให้ dev ตรวจเมื่อโปรเจกต์แบบ database-first ต้องเปลี่ยน schema
- ถามว่าต้องการรายงาน diff แบบ HTML หรือไม่ก่อน commit หรือ push

## ติดตั้ง

ใช้กับเครื่องมือที่รองรับ Agent Skills ได้โดยคัดลอก **`SKILL.md` และโฟลเดอร์ `references/` ทั้งชุด** ไปไว้ในโฟลเดอร์ชื่อ `backend-api` เลือกตำแหน่งตามเครื่องมือและขอบเขตที่ต้องการ

| เครื่องมือ | ใช้เฉพาะโปรเจกต์ | ใช้ทุกโปรเจกต์บนเครื่อง |
| --- | --- | --- |
| [Codex CLI / IDE](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) | `.agents/skills/backend-api/` | `~/.agents/skills/backend-api/` |
| [Claude Code](https://code.claude.com/docs/en/skills#choose-where-skills-load) | `.claude/skills/backend-api/` | `~/.claude/skills/backend-api/` |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills#adding-a-skill-that-someone-else-has-created) | `.github/skills/backend-api/` หรือ `.agents/skills/backend-api/` | `~/.copilot/skills/backend-api/` หรือ `~/.agents/skills/backend-api/` |

`~` คือโฟลเดอร์ของผู้ใช้ เช่น `%USERPROFILE%` บน Windows ส่วน path แบบเฉพาะโปรเจกต์ให้นับจากราก repo ของโปรเจกต์ที่ต้องการใช้ Skill

### ดาวน์โหลด ZIP

1. บน GitHub เลือก **Code → Download ZIP** แล้วแตกไฟล์
2. สร้างโฟลเดอร์ปลายทางตามตาราง แล้วคัดลอก `SKILL.md` กับ `references/` ไปไว้ข้างกันในโฟลเดอร์ `backend-api`
3. เปิดเครื่องมือจากโปรเจกต์ ASP.NET Core แล้วตรวจว่าเจอ Skill ตามหัวข้อ [วิธีใช้งาน](#วิธีใช้งาน)

### ติดตั้งด้วย Git บน Windows (PowerShell)

รันจากรากของโปรเจกต์ที่จะใช้ Skill ตัวอย่างนี้ติดตั้งให้ Codex และ Copilot CLI ใช้ร่วมกันใน repo เดียว หากต้องการติดตั้งส่วนตัวสำหรับ Codex ให้ใช้ `$dest = Join-Path $HOME '.agents/skills/backend-api'` หรือเลือกโฟลเดอร์ตามตาราง

```powershell
$source = Join-Path ([System.IO.Path]::GetTempPath()) ('backend-api-' + [guid]::NewGuid())
git clone https://github.com/panupongkongkate/backend-api-skill.git $source
if ($LASTEXITCODE -ne 0) { throw 'Could not download backend-api' }

$dest = '.agents/skills/backend-api'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -LiteralPath (Join-Path $source 'SKILL.md') -Destination $dest -Force
$refs = Join-Path $dest 'references'
New-Item -ItemType Directory -Force -Path $refs | Out-Null
Get-ChildItem -LiteralPath (Join-Path $source 'references') | ForEach-Object {
    Copy-Item -LiteralPath $_.FullName -Destination $refs -Recurse -Force
}
```

### ติดตั้งด้วย Git บน macOS / Linux

รันจากรากของโปรเจกต์ที่จะใช้ Skill หากต้องการติดตั้งส่วนตัวสำหรับ Codex ให้ใช้ `dest="$HOME/.agents/skills/backend-api"`

```sh
source_dir=$(mktemp -d)
git clone https://github.com/panupongkongkate/backend-api-skill.git "$source_dir" || exit 1

dest='.agents/skills/backend-api'
mkdir -p "$dest"
cp "$source_dir/SKILL.md" "$dest/"
cp -R "$source_dir/references" "$dest/"
```

สำหรับแชร์กับทีม ให้เพิ่มโฟลเดอร์ Skill ที่ติดตั้งไว้ใน repo ของโปรเจกต์ สำหรับอัปเดต ให้รันขั้นตอนติดตั้งอีกครั้งโดยใช้ปลายทางเดิม

## วิธีใช้งาน

- **Codex:** พิมพ์ `$backend-api` หรือเรียกผ่าน `/skills` เช่น `$backend-api ช่วยเพิ่ม API สำหรับค้นหารายการสินค้า ถ้ามีทางเลือกสำคัญให้ถามพร้อมช้อยส์ก่อนแก้`
- **Claude Code:** พิมพ์ `/backend-api` ตามด้วยงานที่ต้องการ
- **GitHub Copilot CLI:** ใช้ `/skills reload` และ `/skills get backend-api` เพื่อตรวจว่าเจอ Skill จากนั้นระบุ `/backend-api` ใน prompt เช่น `ใช้ /backend-api เพื่อแก้ API ค้นหารายการสินค้า`

ถ้าเครื่องมือยังไม่พบ Skill ให้ตรวจว่า `backend-api/SKILL.md` และ `backend-api/references/` อยู่ระดับเดียวกันแล้วเริ่ม session ใหม่

## ไฟล์ใน Skill

- [SKILL.md](SKILL.md) วิธีทำงานหลักและจุดเริ่มต้น
- [project-structure.md](references/project-structure.md) โครงสร้าง ASP.NET Core ที่ทีมใช้ร่วมกัน
- [api-and-testing.md](references/api-and-testing.md) รูปแบบ API, การกำหนดสิทธิ์, `msgCode` และ test
- [database-changes.md](references/database-changes.md) การส่งมอบ SQL หรือ migration ตามวิธีของโปรเจกต์
- [diff-report.md](references/diff-report.md) วิธีสร้างรายงาน diff เมื่อผู้ใช้เลือกให้สร้าง
