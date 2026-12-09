# Singapore Run & Ride 🏃🚲

แผนที่ 3 มิติสำหรับวางแผนวิ่งและปั่นจักรยานในสิงคโปร์ ไฟล์เดียวเปิดได้เลย รองรับมือถือ ภาษาไทย/อังกฤษ

A single-file 3D map for planning runs and rides in Singapore. Mobile-first, Thai / English UI.

**Live:** https://keng14.github.io/sg-ride-run-guide/

---

## ฟีเจอร์ / Features

- **แผนที่ 2D / 3D** พร้อมอาคาร 3 มิติ แสงและเงาตามเวลาจริงของสิงคโปร์ (ปรับอัตโนมัติ)
- **เส้นทางแนะนำ 3 เส้น** Marina Bay Loop, MacRitchie Loop (วิ่ง) และ East Coast – Changi Loop (ปั่น) พร้อมหมุดจุดแวะ รูป และคำอธิบาย
- **เล่นพรีวิวเส้นทาง** (fly-through) มุมมองภาพรวม / ตามหลัง / Street View ไอคอนนักวิ่งหรือนักปั่นเคลื่อนไปตามเส้น และกราฟความสูง
- **สร้างเส้นทางเอง** แตะแผนที่เพื่อวาด ตั้งชื่อ เลือกประเภท (วิ่ง/ปั่น) สีและขอบ เลือกหมุดสำคัญได้ไม่เกิน 3 จุด
- **เพิ่มเส้นทางได้ไม่จำกัด** ปุ่ม "เพิ่มเส้นทางใหม่" บันทึกไว้ในเครื่อง ซ่อนบนแผนที่หรือลบได้
- **นำเข้า GPX / ดาวน์โหลด GPX / แชร์ลิงก์** ลิงก์แชร์เก็บพิกัดไว้ในลิงก์เอง ไม่ต้องมีเซิร์ฟเวอร์
- **ชั้นข้อมูล เปิด/ปิดได้:** MRT/LRT, ป้ายรถเมล์, PCN, เส้นปั่นจักรยาน LTA, สวนสาธารณะ NParks, สนามกีฬา ActiveSG, Hawker centres, ห้องน้ำ/น้ำดื่ม/ที่พัก/ร้านสะดวกซื้อ (OSM)
- **โซนสี** เลือกโซนที่อยากไป พร้อมเส้นทางตัวอย่างและ MRT ใกล้เส้นทาง
- **อากาศ / PSI / ตำแหน่ง GPS ของคุณ** และลิงก์ Street View

## วิธีใช้ / Quick start

1. เปิดเว็บ เลือกภาษา แล้วกดเริ่ม
2. แท็บ **เส้นทาง** เลือกเส้นแนะนำ (👁 ซ่อนบนแผนที่ · 🗑 ลบออกจากรายการ กู้คืนได้)
3. แท็บ **สร้างเอง** กด "เริ่มวาด" แตะแผนที่ตามลำดับที่จะวิ่ง/ปั่น แล้วกด "จบเส้นทาง"
4. กด "📍 เลือกจุดสำคัญ" แล้วแตะบนเส้นเพื่อเพิ่มหมุด (แตะหมุดเพื่อลบ)
5. กด "➕ เพิ่มเส้นทางใหม่" เพื่อบันทึกและวาดเส้นถัดไป
6. กด "🔗 แชร์ลิงก์" เพื่อส่งเส้นทางให้คนอื่น หรือ "ดาวน์โหลด GPX"

## โครงสร้างไฟล์ / Structure

```
index.html            แอปทั้งหมด (HTML + CSS + JS ในไฟล์เดียว)
data/
  pcn-loop.geojson    วงรอบ PCN
  cycling.geojson     เส้นปั่นจักรยาน LTA
  parks.geojson       สวน NParks
  sport-facilities.geojson   ActiveSG
  mrt-exits.geojson   ทางออก MRT/LRT
  hawker.geojson      Hawker centres
img/                  รูปประกอบเส้น Marina Bay (merlion, mbs, helix, esplanade ฯลฯ)
```

ไฟล์ใน `data/` เป็นตัวเลือก ถ้าไม่มี ชั้นข้อมูลนั้นจะไม่แสดง แอปส่วนอื่นยังทำงานได้

## ติดตั้ง / Deploy (GitHub Pages)

1. อัปโหลด `index.html`, โฟลเดอร์ `data/` และ `img/` ขึ้น repo
2. Settings → Pages → เลือก branch `main` และโฟลเดอร์ root
3. รอ 1–2 นาที แล้วเปิด `https://<username>.github.io/<repo>/`
4. ถ้าอัปเดตแล้วหน้าไม่เปลี่ยน ให้รีเฟรชแบบล้างแคช (Ctrl+Shift+R)

ทดสอบในเครื่อง: `python3 -m http.server 8000` แล้วเปิด http://localhost:8000 (ต้องเปิดผ่านเซิร์ฟเวอร์ ไม่ใช่ดับเบิลคลิกไฟล์ เพราะต้องโหลดไฟล์ใน `data/`)

## ปรับแต่ง / Customising

ทุกอย่างอยู่ใน `index.html`

| อยากแก้ | ที่ไหน |
|---|---|
| เส้นทางแนะนำ พิกัด หมุด รูป คำอธิบาย | ค่าคงที่ `ROUTES` (แต่ละหมุดมี `pi` = ลำดับจุดบนเส้น) |
| ข้อความ ไทย/อังกฤษ | ออบเจกต์ `T = {th, en}` |
| จำนวนหมุดสูงสุดของเส้นที่วาดเอง | `MAXPIN` (ค่าเริ่มต้น 3) |
| ค่าเริ่มต้นของชั้นข้อมูล | ออบเจกต์ `LS` |
| สีเส้นให้เลือก | `SWC` |

เส้นแนะนำที่มี `nosnap:true` จะใช้พิกัดตามที่กำหนดทุกประการ ส่วนเส้นอื่นจะถูกปรับให้ตรงถนนและทางเดินเท้าด้วย OSRM ตอนเปิดครั้งแรก (ต้องออนไลน์ ผลเก็บไว้ในเครื่อง)

## ข้อมูลที่เก็บในเครื่อง / Privacy

แอปไม่มีเซิร์ฟเวอร์ของตัวเองและไม่เก็บข้อมูลผู้ใช้ สิ่งที่บันทึกใน `localStorage` ของเบราว์เซอร์: เส้นทางที่บันทึกไว้ สถานะซ่อน/ลบเส้นแนะนำ ภาษา โหมด 2D/3D และผลปรับเส้นตามถนน ตำแหน่ง GPS ใช้เฉพาะเมื่อกดปุ่มตำแหน่ง และไม่ถูกส่งไปที่ใด

## ข้อจำกัด / Known limits

- ระยะทางและความสูงของเส้นที่วาดเองเป็นค่าประมาณ ตรวจสภาพทางจริงก่อนออกวิ่ง
- เส้น MacRitchie ยังเป็นเส้นประมาณ ถ้ามีไฟล์ GPX จริงจะแม่นกว่า (ใช้ "นำเข้า GPX")
- ตำแหน่งหมุด Marina Bay Sands อยู่บนเส้นที่ใกล้ตึกที่สุด ไม่ได้อยู่ที่ตัวตึก
- ต้องมีอินเทอร์เน็ตสำหรับแผนที่ อากาศ PSI ชั้นห้องน้ำ/น้ำดื่ม และการปรับเส้นตามถนน
- เส้นที่บันทึกอยู่ในเครื่องและเบราว์เซอร์นั้นเท่านั้น ย้ายเครื่องให้ใช้ลิงก์แชร์หรือไฟล์ GPX

## เครดิตข้อมูล / Credits

- แผนที่: [MapLibre GL JS](https://maplibre.org/) และ [OpenFreeMap](https://openfreemap.org/) © OpenMapTiles, © OpenStreetMap contributors
- ห้องน้ำ/น้ำดื่ม/ที่พัก/ร้านค้า: OpenStreetMap contributors (ODbL) ผ่าน Overpass API
- ปรับเส้นตามถนน: OSRM บน routing.openstreetmap.de
- อากาศ: [Open-Meteo](https://open-meteo.com/) · PSI: NEA ผ่าน [data.gov.sg](https://data.gov.sg/)
- ชั้น MRT, PCN, จักรยาน LTA, NParks, ActiveSG และ Hawker: ข้อมูลเปิดของหน่วยงานรัฐสิงคโปร์ ผ่าน data.gov.sg ตามเงื่อนไข Singapore Open Data Licence
- ฟอนต์: Inter, Noto Sans Thai (Google Fonts)

---

Made by [@keng14](https://github.com/keng14)

## เครดิตภาพ / Photo credits

- The five Marina Bay illustrations are AI-generated 2D anime adaptations of images in the supplied guide.
- [MacRitchie Reservoir.jpg](https://commons.wikimedia.org/wiki/File:MacRitchie_Reservoir.jpg) by Calvin Teo, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- [MacRitchie Reservoir Broadwalk.jpg](https://commons.wikimedia.org/wiki/File:MacRitchie_Reservoir_Broadwalk.jpg) by Sengkang, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- [At East Coast Park, Singapore 2023 046.jpg](https://commons.wikimedia.org/wiki/File:At_East_Coast_Park,_Singapore_2023_046.jpg) by [Mike Peel](https://www.mikepeel.net/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- [Looking east from Bedok Jetty at East Coast Park and Singapore Strait](https://commons.wikimedia.org/wiki/File:Looking_east_from_Bedok_Jetty_at_East_Coast_Park_and_Singapore_Strait_030426.jpg) by Seloloving, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The four Commons photos were adapted into AI-generated 2D anime illustrations with runners or cyclists added. Each illustration and its preview are provided under the source license listed above.

