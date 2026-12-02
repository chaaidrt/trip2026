# Shenzhen × Hong Kong Trip Planner (14–20 Dec 2026)

เว็บวางแพลนเที่ยว — เลือกสถานที่จากลิสต์ แล้วจัดเวลาเอง (มี AM/PM ชัด ๆ, ราคา, รูป)
ไฟล์เดียว `index.html` ไม่ต้อง build อะไร

## ขึ้น GitHub Pages
1. สร้าง repo ใหม่ แล้วอัปโหลด `index.html` + โฟลเดอร์ `images/`
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)` → Save
3. รอ ~1 นาที เว็บจะอยู่ที่ `https://<username>.github.io/<repo>/`

## ใส่รูปสถานที่
วางไฟล์ไว้ใน `images/` ตามชื่อด้านล่าง (ถ้ายังไม่มีรูป เว็บจะโชว์ไอคอนแทน)
หรือกด **เปลี่ยนรูป** ใต้การ์ดเพื่อวาง URL รูปได้เลย

| ไฟล์ | สถานที่ |
|---|---|
| `images/sz-freesky.jpg` | Ping An Finance Centre — Free Sky 116 |
| `images/sz-lianhuashan.jpg` | Lianhuashan Park |
| `images/sz-civic.jpg` | Civic Center & Futian CBD Lights |
| `images/sz-cocopark.jpg` | COCO Park |
| `images/sz-huaqiangbei.jpg` | Huaqiangbei Electronics Market |
| `images/sz-wotw.jpg` | Window of the World |
| `images/sz-octharbour.jpg` | OCT Harbour (Happy Coast) |
| `images/sz-octloft.jpg` | OCT-LOFT Creative Culture Park |
| `images/sz-bay.jpg` | Shenzhen Bay Park |
| `images/sz-talent.jpg` | Talent Park |
| `images/sz-mixc.jpg` | Shenzhen Bay MixC |
| `images/sz-seaworld.jpg` | Sea World Shekou |
| `images/sz-nantou.jpg` | Nantou Ancient City |
| `images/sz-dafen.jpg` | Dafen Oil Painting Village |
| `images/sz-dongmen.jpg` | Dongmen Pedestrian Street |
| `images/sz-dimsum.jpg` | Dim sum — Dian Du De |
| `images/sz-hotpot.jpg` | Chaoshan Beef Hotpot |
| `images/sz-milktea.jpg` | HEYTEA / CHAGEE milk tea |
| `images/mv-sz-airport.jpg` | DiDi → Shenzhen Bao'an Airport |
| `images/mv-border.jpg` | Futian Port → Lok Ma Chau → MTR |
| `images/hk-peak.jpg` | Victoria Peak — Peak Tram + Sky Terrace 428 |
| `images/hk-escalator.jpg` | Mid-Levels Escalator & SoHo |
| `images/hk-taikwun.jpg` | Tai Kwun |
| `images/hk-pmq.jpg` | PMQ |
| `images/hk-kennedy.jpg` | Sai Ying Pun & Kennedy Town Waterfront |
| `images/hk-starferry.jpg` | Star Ferry (Central ↔ TST) |
| `images/hk-symphony.jpg` | Avenue of Stars + Symphony of Lights |
| `images/hk-temple.jpg` | Temple Street Night Market |
| `images/hk-ladies.jpg` | Ladies' Market |
| `images/hk-harbourcity.jpg` | Harbour City & 1881 Heritage |
| `images/hk-westk.jpg` | West Kowloon Art Park & M+ |
| `images/hk-disney.jpg` | Hong Kong Disneyland |
| `images/hk-timhowan.jpg` | Tim Ho Wan |
| `images/hk-australia.jpg` | Australia Dairy Company |
| `images/hk-kams.jpg` | Kam's Roast Goose |
| `images/hk-maks.jpg` | Mak's Noodle |
| `images/mv-disney.jpg` | MTR → Disneyland Resort |
| `images/mv-hk-airport.jpg` | → Hong Kong Airport (T2) |

แนะนำรูปแนวนอน ~1200×750 px, .jpg

## การใช้งาน
- **＋ ใส่ตาราง** หรือลากการ์ดไปวางในตาราง → เลือกวัน เวลาเริ่ม (AM/PM) และระยะเวลา
- 🔒 = การจองที่มีอยู่แล้ว (ไฟลท์, โรงแรม, Disney) — Disney แก้เวลาได้
- ⚠️ เวลาชน = รายการทับเวลากัน
- ⚙️ เรท & ราคา → แก้เรท CNY/HKD และใส่ราคาตั๋ว/โรงแรม Disney
- แพลนเซฟใน browser (localStorage) — ใช้ **Export/Import** ย้ายข้ามเครื่องหรือแชร์ให้คนอื่น
- **Print / PDF** พิมพ์ตารางทั้ง 7 วัน

## แก้ข้อมูลสถานที่
อยู่ใน `const PLACES = [...]` ในไฟล์ `index.html` ราคาที่มี `~` เป็นราคาประมาณ เช็คอีกทีก่อนไป

> ⚠️ ถ้า repo เป็น public คนอื่นจะเห็นเลขไฟลท์และชื่อโรงแรม (ไม่มีเลข booking/PIN อยู่ในไฟล์) ถ้าไม่อยากให้เห็น ทำ repo เป็น private
