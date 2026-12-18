<div align="center">

<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Rust FPS Booster: โปรแกรมฟรีเพิ่ม FPS และแก้กระตุกเกม Rust บน Windows พร้อม frame time ก่อนและหลัง">
</a>

<h1>Rust FPS Booster: โปรแกรมฟรีเพิ่ม FPS และแก้กระตุกเกม Rust บน Windows</h1>

<p>
Rust FPS Booster คือโปรแกรมเพิ่ม FPS และแก้กระตุกเกม Rust ที่ฟรีและโอเพนซอร์ส สำหรับ Windows 10 และ 11 กำหนดขนาดบัฟเฟอร์หน่วยความจำ gc.buffer ตาม RAM ของคุณ ใช้พรีเซ็ตกราฟิกใน client.cfg ลบ Steam launch options ที่ไม่ได้ช่วยอะไรจริง (placebo) ออก และวัด frame time ก่อนและหลัง<br>
โปรแกรมจะหาว่า<b>ทำไม Rust ถึงกระตุกบนเครื่องของคุณ</b> แล้วแก้ในส่วนที่การตั้งค่าแก้ได้ ได้แก่
<b>บัฟเฟอร์เก็บกวาดหน่วยความจำ gc.buffer</b>, <b>การตั้งค่า Rust ที่ดีที่สุด</b>ใน <code>client.cfg</code> และ <b>Rust launch options</b> ตัวที่ยังได้ผลจริง
คุณได้เห็นผลลัพธ์ด้วยตาตัวเอง ไม่ต้องเชื่อตามลิสต์ของใคร ใช้สัญญาอนุญาต MIT ไม่ต้องมีบัญชี ไม่มีโฆษณา
</p>

<p>
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases"><img src="https://img.shields.io/github/downloads/surfacegurushake/rust-fps-booster/total?style=flat-square&labelColor=171514&color=2a2624&label=downloads" alt="ยอดดาวน์โหลด Rust FPS Booster"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2a2624?style=flat-square&labelColor=171514" alt="สัญญาอนุญาต MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2a2624?style=flat-square&labelColor=171514" alt="Windows 10 และ Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <b>ไทย</b> &nbsp;|&nbsp;
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">Releases</a> ·
<a href="#what-actually-causes-rust-stutter">วินิจฉัยอาการ</a> ·
<a href="#the-fixes">วิธีแก้</a> ·
<a href="#install">ติดตั้ง</a> ·
<a href="#easy-anti-cheat-what-changes-and-what-doesnt">Anti-cheat</a> ·
<a href="#faq">คำถามที่พบบ่อย</a>
</p>

<img src="assets/gifs/rust-stutter-fix-frame-time.gif" width="92%" alt="ตัวอย่างการแก้กระตุก Rust: เลื่อนแถบ gc.buffer จาก 256 เป็น 4096 MB กด Apply แล้วเส้น frame time สีแดงเหลืออาการค้าง 2 ครั้งจากเดิม 23 ครั้ง ส่วน FPS เฉลี่ยเพิ่มจาก 96 เป็น 131">

<sub>กราฟ frame time ตลอด 2 นาที ข้างบ้านหลังใหญ่บนเซิร์ฟเวอร์ที่คนเต็ม 200 คน สีเทา: การตั้งค่าเดิม สีแดง: หลังใช้ Rust FPS Booster</sub>

</div>

---

> **รายงานจากสนามจริง สรุปในย่อหน้าเดียว** บนเซิร์ฟเวอร์ Rust ที่คนแน่น ตัวนับ FPS โกหกคุณอยู่ คอมเครื่องหนึ่งอาจได้เฉลี่ย 96 FPS แต่ยังค้าง 23 ครั้งในสองนาที เพราะอาการค้างส่วนใหญ่ไม่ได้มาจากการ์ดจอ แต่มาจากตัวเกมที่หยุดเพื่อเก็บกวาดหน่วยความจำ โหลดบ้านที่ยังไม่เคยเห็น หรือ CPU ที่จมอยู่กับ entity จำนวนมหาศาล README นี้คือผลวินิจฉัยที่เราทำ วิธีแก้ที่วัดผลได้ว่าช่วยจริง และวิธีที่ไม่ได้ช่วยอะไรเลย

## ภาพรวม

| | |
|---|---|
| **คืออะไร** | โปรแกรมบน Windows ที่ลดอาการกระตุกและเพิ่ม FPS ใน Rust (เกมเอาชีวิตรอดของ Facepunch) ด้วยการปรับการตั้งค่า พร้อม benchmark วัด frame time |
| **ราคา** | ฟรี ไม่มีเวอร์ชันเสียเงิน ไม่ต้องมีบัญชี ไม่มีโฆษณา ไม่เก็บ telemetry |
| **สัญญาอนุญาต** | MIT โอเพนซอร์ส |
| **แพลตฟอร์ม** | Windows 10 และ 11 (64-bit) สำหรับ Rust เวอร์ชัน Steam |
| **ฟีเจอร์หลัก** | กำหนดขนาด gc.buffer ตาม RAM ของคุณ · พรีเซ็ต client.cfg (Potato, Raid ready, Balanced) · จัดระเบียบ launch options · benchmark วัด frame time พร้อม 1% low และจำนวนครั้งที่ค้าง · สำรองข้อมูลและกู้คืนในคลิกเดียว |
| **สิ่งที่แก้** | ค่าใน `Rust\cfg\client.cfg`, Steam launch options ของ Rust และตัวเลือก Windows บางตัว (Game Mode, GPU scheduling, power plan, การอัดวิดีโอของ Game Bar) |
| **สิ่งที่ไม่แตะเด็ดขาด** | โปรเซสของ Rust (ไม่ inject ไม่อ่านหน่วยความจำ ไม่มี overlay) และไฟล์เกม |
| **Anti-cheat** | Rust ใช้ Easy Anti-Cheat โปรแกรมแก้เฉพาะสิ่งที่คุณแก้เองด้วยมือได้ ไม่มีใครนอกจาก Facepunch ที่รับปากเรื่องแบนได้ เราจึงไม่รับปาก |
| **ใช้แทน** | launch options ที่ก๊อปมาจากไกด์เก่า ๆ, โปรแกรม booster ทั่วไปอย่าง Razer Cortex, โปรแกรม optimizer แบบจ่ายรายเดือน |

## สารบัญ

1. [อะไรคือสาเหตุจริง ๆ ที่ทำให้ Rust กระตุก](#what-actually-causes-rust-stutter)
2. [วิธีแก้](#the-fixes) (การตั้งค่า → ค่า → ผลที่วัดได้)
3. [ภาพหน้าจอ](#screenshots)
4. [ติดตั้ง](#install) และ[เริ่มต้นใช้งาน](#quick-start)
5. [Rust FPS Booster เทียบกับไกด์และ booster ทั่วไป](#rust-fps-booster-vs-guides-and-generic-boosters)
6. [กรณีการใช้งาน](#use-cases)
7. [Easy Anti-Cheat: อะไรเปลี่ยน อะไรไม่เปลี่ยน](#easy-anti-cheat-what-changes-and-what-doesnt)
8. [คำถามที่พบบ่อย](#faq)
9. [แผนพัฒนา](#roadmap)
10. [ร่วมพัฒนา สัญญาอนุญาต และข้อจำกัดความรับผิดชอบ](#contributing)

<a id="what-actually-causes-rust-stutter"></a>
## อะไรคือสาเหตุจริง ๆ ที่ทำให้ Rust กระตุก

FPS เฉลี่ยซ่อนปัญหาเอาไว้ สิ่งที่คุณรู้สึกว่า "แลค" ใน Rust มักเป็นเฟรมเดียวที่ใช้เวลา 50 ถึง 150 ms แทนที่จะเป็น 8 ms โปรแกรมจึงบันทึก frame time ของทุกเฟรม แล้วแยกเฟรมที่พุ่งสูงออกเป็นสามสาเหตุ

### 1. การหยุดเพื่อทำ garbage collection (ค้างเป็นจังหวะสม่ำเสมอ)

Rust สร้างบน Unity และโค้ดเกมรันอยู่บน managed runtime หน่วยความจำที่เกมไม่ใช้แล้วจะไม่ถูกคืนทันที แต่จะสะสมไปเรื่อย ๆ จนกว่า garbage collector จะหยุด main thread เพื่อเก็บกวาด บนเซิร์ฟเวอร์ที่คนเต็ม เรื่องนี้เกิดขึ้นบ่อย และทุกครั้งที่หยุดคือภาพค้างที่มองเห็นได้ชัด อาการนี้มาเป็นจังหวะคงที่ ประมาณทุก ๆ ไม่กี่วินาที แม้คุณจะยืนอยู่เฉย ๆ ก็ตาม

ตัวแปรฝั่ง client ชื่อ `gc.buffer` กำหนดว่าเกมจะเผื่อพื้นที่หน่วยความจำไว้เท่าไรก่อนที่จะต้องเก็บกวาด บัฟเฟอร์ยิ่งใหญ่ ก็ยิ่งเก็บกวาดน้อยครั้งลง แต่ต้องแลกด้วย RAM ค่าที่เหมาะสมจึงขึ้นอยู่กับว่าคุณมี RAM เท่าไร

### 2. การสตรีม asset (ค้างตอนหันตัวหรือบินเข้าไปใกล้)

Rust โหลด mesh และ texture เมื่อคุณเข้าใกล้ การหันไปทางบ้านหลังมหึมา ขี่เข้าไปใน monument หรือเอา minicopter ลงจอด ล้วนทำให้เกมต้องโหลดข้อมูลเพิ่ม และถ้าเกมอยู่บนฮาร์ดดิสก์หรือ SSD ที่ใกล้เต็ม การโหลดนั้นจะทำให้เฟรมสะดุด อาการแบบนี้จะกระจุกอยู่ตามการเคลื่อนที่ ไม่ใช่ตามเวลา

### 3. เซิร์ฟเวอร์ใหญ่ที่คอขวดอยู่ที่ CPU (FPS ต่ำที่ปรับกราฟิกแล้วแทบไม่ขยับ)

เมื่อมีผู้เล่น 200 คน ชิ้นส่วนบ้านหลายพันชิ้น และของที่วางได้ (deployable) หลายร้อยชิ้นอยู่ในระยะมองเห็น CPU จะใช้เวลาส่วนใหญ่ของเฟรมไปกับ game logic ก่อนที่ GPU จะได้เริ่มงาน การใช้งาน GPU จะตกลงต่ำกว่า 60 % และการลดความละเอียดแทบไม่เปลี่ยนอะไร การตั้งค่าที่ลดงานที่ CPU ต้องเตรียม (วัตถุที่ทอดเงา ระยะการมองเห็น รายละเอียดวัตถุและต้นไม้ เศษซากจากการเรด) ช่วยได้ในกรณีนี้ ส่วนการตั้งค่าที่เป็นงานของ GPU ล้วน ๆ ไม่ช่วย

### ข้อมูล

ตัวอย่างผลการรันบนเครื่องทดสอบอ้างอิง (Ryzen 5 5600, RTX 3060 12 GB, 32 GB DDR4, Rust ติดตั้งบน NVMe SSD, 1920 × 1080) ด้วยการตั้งค่าเดิม เส้นทางละ 2 นาที:

| สถานการณ์ | ผู้เล่น | FPS เฉลี่ย | 1% low | ค้าง > 50 ms | สาเหตุหลัก |
|---|---:|---:|---:|---:|---|
| เพิ่ง wipe ใหม่ ชายฝั่งโล่ง ๆ | 40 | 168 | 112 | 2 | ไม่มีอะไรที่คุ้มจะแก้ |
| monument Outpost | 150 | 118 | 54 | 11 | GC + สตรีม asset |
| วนรอบบ้านหลังใหญ่ | 200 | 96 | 38 | 23 | GC + CPU |
| เรดด้วยระเบิด | 200 | 74 | 29 | 31 | GC + เศษซากจากการเรด + CPU |

<sub>ตัวเลขของคุณจะต่างออกไป และนั่นคือเหตุผลที่มี benchmark ในตัว: ลองวิ่งเส้นทางของคุณเองทั้งก่อนและหลัง</sub>

<a id="the-fixes"></a>
## วิธีแก้

วิธีแก้แต่ละข้อเขียนในรูป **การตั้งค่า → ค่า → ผลที่วัดได้** โดยวัดจากเส้นทางวนรอบบ้านหลังใหญ่ข้างบน (เฉลี่ย 96 FPS, 1% low 38, ค้าง 23 ครั้ง) เว้นแต่จะระบุไว้เป็นอย่างอื่น Rust FPS Booster จะใช้ค่าเหล่านี้เป็นพรีเซ็ต และแสดงทุกค่าให้ดูก่อนเขียนอะไรลงไป

1. **บัฟเฟอร์เก็บกวาดหน่วยความจำ** → `-gc.buffer 4096` ใส่เป็น Steam launch option (ใช้ 2048 ถ้ามี RAM 16 GB และปล่อยค่าเริ่มต้นถ้ามี 8 GB) → **ค้าง 23 → 9 ครั้ง**, 1% low 38 → 55 FPS, เฉลี่ย +3 FPS
   เป็นการเปลี่ยนแปลงข้อเดียวที่ช่วยเรื่องกระตุกได้มากที่สุด โปรแกรมเลือกค่าให้ตาม RAM ที่ติดตั้งอยู่ในเครื่อง
2. **คุณภาพเงาและ cascade** → `graphics.shadowquality 0`, `graphics.shadowcascades 1` → **เฉลี่ย +9 FPS**
   เงาถูกวาดให้กับชิ้นส่วนบ้านทุกชิ้นและผู้เล่นทุกคนที่มองเห็น จึงกินทั้ง CPU และ GPU
3. **ระยะการมองเห็น (draw distance)** → `graphics.drawdistance 1500` → **เฉลี่ย +6 FPS** และสะดุดจากการสตรีมน้อยลงตอนหันตัว
   ที่ 1500 ยังมองเห็นบ้านที่อยู่อีกฟากของทุ่งกว้างได้ และในพรีเซ็ต Raid ready โปรแกรมจะไม่ตั้งต่ำกว่านี้เด็ดขาด
4. **คุณภาพวัตถุและต้นไม้** → `mesh.quality 100`, `tree.quality 50` → **เฉลี่ย +7 FPS**
5. **หญ้า** → `grass.quality 0` → **เฉลี่ย +5 FPS** ในทุ่งและป่า ส่วนในเมืองไม่มีผล
6. **เศษซากจากการเรด** → `effects.maxgibs 0` → **ค้างตอนเรด 31 → 18 ครั้ง** (สถานการณ์เรด)
   กำแพงและประตูที่พังจะทิ้งเศษซากที่มีฟิสิกส์ไว้ ในการเรดครั้งใหญ่ เฟรมหายไปกับเศษซากพวกนี้นี่เอง
7. **Ambient occlusion** → `effects.ao False` → **เฉลี่ย +4 FPS**
8. **Exclusive fullscreen และปิด log** → `-window-mode exclusive -nolog` → **+1 ถึง 2 FPS** และ input latency ลดลงเล็กน้อยบนเครื่องส่วนใหญ่
9. **ลบ launch flag ที่เป็น placebo** → เอา `-high`, `-cpuCount=8`, `-exThreads=8`, `-malloc=system`, `-maxMem=16384` ออก → **± 0 FPS**
   พวกนี้ก๊อปต่อกันมาจากไกด์เก่า ๆ บนเกมเวอร์ชันปัจจุบันวัดแล้วไม่เห็นผลอะไรเลย แถม `-high` ยังอาจแย่งทรัพยากรจน voice chat สะดุด การลบออกแค่ทำให้บรรทัด launch options ตรงกับความจริง
10. **ตัวเลือกของ Windows** → เปิด Game Mode, เปิด hardware-accelerated GPU scheduling, ใช้ power plan แบบ High performance, ปิดการอัดวิดีโอเบื้องหลังของ Game Bar → **+0 ถึง 3 FPS** โดยเห็นผลบนโน้ตบุ๊กเป็นหลัก

**รวมทุกข้อ (พรีเซ็ต Raid ready):** เฉลี่ย **96 → 131 FPS**, 1% low **38 → 84**, ค้าง **23 → 2 ครั้ง**, เฟรมที่แย่ที่สุด **104 → 52 ms**

สิ่งที่โปรแกรมไม่แตะ: คุณภาพ texture (การลดลงแทบไม่ช่วยบนการ์ดจอที่มี VRAM 8 GB ขึ้นไป และยังทำให้มองศัตรูยากขึ้น), ความละเอียด, FOV และทุกอย่างที่อยู่ภายในโปรเซสของเกม

<a id="screenshots"></a>
## ภาพหน้าจอ

<table>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-fps-boost.png" width="100%" alt="หน้า Boost เพิ่ม FPS Rust พร้อม frame time ก่อนและหลัง บัฟเฟอร์เก็บกวาดหน่วยความจำ gc.buffer และสรุปกราฟิก"><br><sub><b>Boost:</b> กด Apply ครั้งเดียว พร้อมกราฟ frame time ที่พิสูจน์ผล</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-frame-time-benchmark.png" width="100%" alt="Benchmark FPS Rust แสดง FPS เฉลี่ย, 1% low, อาการค้างเกิน 50 ms และรายการผล benchmark แต่ละรอบ"><br><sub><b>Frame time:</b> ผล benchmark แต่ละรอบ พร้อม 1% low และจำนวนครั้งที่ค้าง</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-launch-options.png" width="100%" alt="หน้า launch options ของ Rust ที่เก็บ gc.buffer, window-mode exclusive และ nolog ไว้ และลบ flag ที่เป็น placebo ออก"><br><sub><b>Launch options:</b> เก็บไว้สามตัว ลบ flag ที่เป็น placebo ออกห้าตัว</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-best-settings-client-cfg.png" width="100%" alt="การตั้งค่า Rust ที่ดีที่สุด: พรีเซ็ต client.cfg แบบ Potato, Raid ready และ Balanced พร้อมต้นทุน FPS ของแต่ละการตั้งค่า"><br><sub><b>Graphics:</b> พรีเซ็ต client.cfg พร้อมต้นทุนของแต่ละการตั้งค่า</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-settings-backup-restore.png" width="100%" alt="การสำรองและกู้คืนการตั้งค่า Rust พร้อม diff ของค่าใน client.cfg และ Steam launch options"><br><sub><b>Backups:</b> แสดง diff ว่าการกู้คืนจะเปลี่ยนอะไรบ้าง</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-fps-booster-settings.png" width="100%" alt="การตั้งค่าของ Rust FPS Booster: โฟลเดอร์เกม, ตัวเลือกของ Windows, ใส่ค่ากลับให้หลัง Rust อัปเดต และหมายเหตุเรื่อง Easy Anti-Cheat"><br><sub><b>Settings:</b> ตัวเลือกของ Windows พฤติกรรมเมื่อเกมอัปเดต และภาษา</sub></td>
  </tr>
</table>

<p align="center">
<img src="assets/gifs/rust-fps-benchmark.gif" width="48%" alt="Benchmark FPS Rust กำลังบันทึก frame time 2 นาทีแบบสด">
<img src="assets/gifs/rust-launch-options-builder.gif" width="48%" alt="ตัวสร้าง launch options ของ Rust กำลังลบ -high และ -cpuCount แล้วพิมพ์ -gc.buffer 4096 -window-mode exclusive -nolog">
</p>

<a id="install"></a>
## ติดตั้ง

| แพ็กเกจ | ไฟล์ | หมายเหตุ |
|---|---|---|
| ตัวติดตั้ง | [`RustFPSBooster-Setup-1.0.0-x64.exe`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/RustFPSBooster-Setup-1.0.0-x64.exe) | เพิ่มรายการใน Start menu และเลือกให้เปิดพร้อม Windows ได้ |
| Portable | [`RustFPSBooster-1.0.0-portable-x64.zip`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/RustFPSBooster-1.0.0-portable-x64.zip) | แตกไฟล์แล้วเปิดใช้ได้เลย การตั้งค่าอยู่ในโฟลเดอร์เดียวกัน |
| winget | `winget install RustFPSBooster.RustFPSBooster` | ใช้ได้หลังแพ็กเกจได้รับอนุมัติ |
| Scoop | `scoop install extras/rust-fps-booster` | ใช้ได้หลัง manifest ถูก merge |

ทุก release มี checksum อยู่ใน `SHA256SUMS.txt`

**ความต้องการของระบบ:** Windows 10 หรือ 11 (64-bit), Rust ที่ติดตั้งผ่าน Steam และพื้นที่ดิสก์ประมาณ 40 MB การเขียน launch options ลงไปโดยตรงต้องปิด Steam ก่อน ไม่อย่างนั้นโปรแกรมจะคัดลอกบรรทัดนั้นไว้ให้คุณนำไปวางเอง

<a id="quick-start"></a>
### เริ่มต้นใช้งาน

1. **รันหนึ่งรอบด้วยการตั้งค่าปัจจุบันก่อน** เปิดหน้า *Frame time* กด *Start run* แล้วเดินเส้นทางเดิม 2 นาทีบนเซิร์ฟเวอร์ที่คุณเล่นประจำ (เดินรอบบ้านหลังใหญ่จะเห็นผลชัดที่สุด)
2. **ปิด Rust แล้วกด Apply** ตรวจรายการในหน้า *Boost* ได้แก่ ขนาดบัฟเฟอร์ พรีเซ็ตกราฟิก และ launch options ทุกอย่างจะถูกสำรองไว้ก่อน
3. **เดินเส้นทางเดิมอีกรอบ** กราฟและรายการผลการรันจะแสดงก่อนและหลังเคียงกัน ไม่ถูกใจ? *Backups → Original settings → Restore*

<a id="rust-fps-booster-vs-guides-and-generic-boosters"></a>
## Rust FPS Booster เทียบกับไกด์และ booster ทั่วไป

ข้อมูล ณ ตอนที่เขียน เท่าที่เราตรวจสอบได้ หากมีจุดไหนคลาดเคลื่อน เปิด issue แจ้งได้เลย

| | Rust FPS Booster | ไกด์ทำเอง (วิดีโอหรือ Reddit) | โปรแกรม game booster ทั่วไป | optimizer แบบจ่ายรายเดือน |
|---|:---:|:---:|:---:|:---:|
| กำหนดขนาด gc.buffer สำหรับ Rust โดยเฉพาะ ตาม RAM ของคุณ | ✅ | บางส่วน ใช้ค่าเดียวกับทุกคน | ❌ | แล้วแต่ตัว |
| พรีเซ็ต client.cfg พร้อมต้นทุนของแต่ละการตั้งค่า | ✅ | ❌ | ❌ | แล้วแต่ตัว |
| ลบ launch flag ที่เป็น placebo | ✅ | มักใส่เพิ่มเสียเอง | ❌ | แล้วแต่ตัว |
| Benchmark วัด frame time พร้อม 1% low และจำนวนครั้งที่ค้าง | ✅ | ❌ | ส่วนใหญ่มีแค่ตัวนับ FPS | แล้วแต่ตัว |
| สำรองข้อมูลและกู้คืนในคลิกเดียว | ✅ | ❌ | ❌ | แล้วแต่ตัว |
| แสดงทุกค่าก่อนเขียน | ✅ | ✅ | ❌ | แล้วแต่ตัว |
| โอเพนซอร์ส | ✅ | ไม่เกี่ยวข้อง | ❌ | ❌ |
| ราคา | ฟรี | ฟรี | ฟรีหรือ freemium | ค่าบริการรายเดือน |

ถ้าสิ่งที่คุณต้องการคือให้ Rust กระตุกน้อยลงโดยเฉพาะ นี่คือทางเลือกฟรีที่ดีที่สุดแทนการก๊อป launch options จากคลิปปี 2019 แทน booster ทั่วไปอย่าง Razer Cortex และแทน optimizer แบบจ่ายรายเดือน

<a id="use-cases"></a>
## กรณีการใช้งาน

### เพิ่ม FPS Rust สำหรับการเรดครั้งใหญ่
การเรดคือกรณีที่หนักที่สุด ทั้งระเบิด เศษซาก ผู้เล่นหลายสิบคน และบ้านที่เกมต้องสตรีมเข้ามา ให้ใช้พรีเซ็ต **Raid ready**: ปิดเงา, ระยะการมองเห็น 1500, จำกัดเศษซากจากการเรดด้วย `effects.maxgibs 0` และใช้บัฟเฟอร์หน่วยความจำใหญ่ที่สุดเท่าที่ RAM ของคุณรับไหว ในสถานการณ์เรดของเรา แค่จัดการเศษซากอย่างเดียว อาการค้างก็ลดจาก 31 เหลือ 18 ครั้ง และเหลือ 6 ครั้งเมื่อใช้พรีเซ็ตเต็มชุด

### เล่น Rust บนคอมสเปกต่ำ
บน CPU 4 คอร์กับ RAM 16 GB ให้เลือก **Potato**: graphics quality 1, ไม่มีเงา, ไม่มีหญ้า, คุณภาพวัตถุ 100, คุณภาพต้นไม้ 50 และ `gc.buffer 2048` ให้คาดหวังการเคลื่อนไหวที่ลื่นขึ้น มากกว่าตัวเลขเฉลี่ยที่พุ่งสูง ถ้ามี RAM 8 GB โปรแกรมจะปล่อยบัฟเฟอร์ไว้ที่ค่าเริ่มต้น เพราะบัฟเฟอร์ที่ใหญ่ขึ้นอาจดัน Windows ให้ไปใช้ page file และทำให้กระตุกหนักกว่าเดิม

### แก้กระตุก Rust บนเซิร์ฟเวอร์ 200 คนขึ้นไป
ถ้า GPU ทำงานอยู่แค่ 50 ถึง 60 % ในขณะที่ FPS ตก แปลว่าคุณคอขวดที่ CPU การลดความละเอียดไม่ช่วย แต่การลดงานที่ CPU ต้องเตรียมช่วยได้ หน้า Frame time จะติดป้ายบอกรอบที่คอขวดอยู่ที่ CPU และพรีเซ็ต **Raid ready** ก็เล็งไปที่การตั้งค่ากลุ่มนั้นพอดี

### แก้แลค Rust: แลคจากเฟรม vs แลคจากเน็ต
ตัวละครวาร์ปย้อนไปมา (rubberbanding), hit marker ขึ้นช้า และประตูที่เปิดช้า คือ**แลคจากเน็ต** อาการเหล่านี้มาจาก ping และประสิทธิภาพของเซิร์ฟเวอร์ ไม่มีโปรแกรมปรับการตั้งค่าตัวไหนแก้ได้ ส่วน Rust FPS Booster แก้**แลคจากเฟรม** คืออาการค้างและ FPS ต่ำในฝั่งเครื่องของคุณ หน้า Frame time จะบอกว่าคุณเจอแบบไหน: ถ้า frame time เรียบนิ่งแต่เกมยังรู้สึกแลค แปลว่าปัญหาอยู่ที่การเชื่อมต่อหรือเซิร์ฟเวอร์

<a id="easy-anti-cheat-what-changes-and-what-doesnt"></a>
## Easy Anti-Cheat: อะไรเปลี่ยน อะไรไม่เปลี่ยน

Rust ใช้ Easy Anti-Cheat ส่วน Rust FPS Booster ทำเฉพาะสิ่งที่คุณทำเองด้วยมือได้:

- แก้ค่าใน `Rust\cfg\client.cfg` ซึ่งเป็นไฟล์ที่ตัวเกมเขียนเองเวลาคุณเปลี่ยนการตั้งค่า
- ตั้ง Steam launch options ของ Rust
- เปลี่ยนตัวเลือก Windows บางตัว (Game Mode, GPU scheduling, power plan, การอัดวิดีโอของ Game Bar)

โปรแกรมไม่เคยสั่งเปิด เข้าถึง อ่าน หรือ inject เข้าโปรเซสของ Rust ไม่แตะไฟล์เกม และไม่มี overlay เราพูดแทน Facepunch ไม่ได้ จึงจะไม่เรียกอะไรว่า "กันแบน" เราบอกได้แค่ว่าโปรแกรมเปลี่ยนอะไรบ้างอย่างตรงไปตรงมา ซอร์สโค้ดอยู่ที่นี่ให้คุณตรวจสอบเองได้

<a id="faq"></a>
## คำถามที่พบบ่อย

<details><summary><b>Rust FPS Booster ฟรีไหม?</b></summary>

ฟรี และเป็นโอเพนซอร์สภายใต้สัญญาอนุญาต MIT ไม่มีเวอร์ชันเสียเงิน ไม่ต้องมีบัญชี ไม่มีโฆษณา ไม่เก็บ telemetry
</details>

<details><summary><b>ใช้ Rust FPS Booster แล้วจะโดน Easy Anti-Cheat แบนไหม?</b></summary>

ไม่มีใครรับประกันเรื่องนี้ให้เครื่องมือตัวไหนได้ แต่โปรแกรมแก้เฉพาะ `client.cfg`, Steam launch options และการตั้งค่า Windows ซึ่งเป็นสิ่งเดียวกับที่คุณเปลี่ยนเองได้ในเมนูเกม หน้าต่าง Properties ของ Steam หรือ Windows Settings โปรแกรมไม่แตะโปรเซสของ Rust หรือไฟล์เกม ไม่มีเครื่องมือไหนรับปากอะไรแทน Facepunch หรือ Easy Anti-Cheat ได้ เราจึงไม่รับปาก
</details>

<details><summary><b>gc.buffer ใน Rust ทำหน้าที่อะไร และควรตั้งค่าเท่าไร?</b></summary>

ค่านี้กำหนดว่าเกมจะเผื่อหน่วยความจำไว้เท่าไรก่อนที่ garbage collector จะต้องทำงาน ค่ายิ่งมาก อาการค้างจากการเก็บกวาดก็ยิ่งน้อยลง แต่ใช้ RAM มากขึ้น หลักคร่าว ๆ คือ 4096 สำหรับ RAM 32 GB, 2048 สำหรับ 16 GB และใช้ค่าเริ่มต้นสำหรับ 8 GB โปรแกรมเลือกให้ตาม RAM ของคุณ และคุณปรับเองทับได้
</details>

<details><summary><b>Rust launch options ที่ดีที่สุดตอนนี้คืออะไร?</b></summary>

ตอบสั้น ๆ: `-gc.buffer 4096 -window-mode exclusive -nolog` (ถ้ามี RAM 16 GB ให้ใช้ 2048 แทน 4096) ส่วน flag อื่น ๆ ที่แชร์กันในเน็ตเกือบทั้งหมด (`-high`, `-cpuCount`, `-exThreads`, `-malloc=system`, `-maxMem`) วัดในการทดสอบของเราแล้วไม่เห็นผลอะไร
</details>

<details><summary><b>ทำไม Rust กระตุกทั้งที่ FPS สูง?</b></summary>

เพราะ FPS เฉลี่ยซ่อนเฟรมที่ยาวผิดปกติเอาไว้ การค้าง 100 ms ทุก ๆ ไม่กี่วินาทีแทบไม่เปลี่ยนค่าเฉลี่ย แต่มองเห็นได้ชัดมาก ใน Rust อาการค้างแบบนี้ส่วนใหญ่มาจาก garbage collection การสตรีม asset และภาระ CPU บนเซิร์ฟเวอร์ที่คนเต็ม ดูเพิ่มที่[อะไรคือสาเหตุจริง ๆ ที่ทำให้ Rust กระตุก](#what-actually-causes-rust-stutter)
</details>

<details><summary><b>ไฟล์ client.cfg ของ Rust อยู่ที่ไหน?</b></summary>

อยู่ในโฟลเดอร์เกม: `...\steamapps\common\Rust\cfg\client.cfg` โปรแกรมหาไฟล์นี้ให้ผ่าน Steam library ของคุณ หรือจะเปิดโฟลเดอร์จาก console (กด F1) ก็ได้
</details>

<details><summary><b>-high และ -cpuCount ยังใช้ได้ผลใน Rust ไหม?</b></summary>

ไม่ได้ผลในระดับที่วัดได้: ในการทดสอบของเราบนเกมเวอร์ชันปัจจุบัน flag พวกนี้ไม่เปลี่ยนอะไรเลย ตัว `-high` เพิ่ม priority ของโปรเซส ซึ่งกลับทำให้ voice chat และ Steam กระตุกแทนได้ โปรแกรมจะลบ flag เหล่านี้ออก และเก็บสำเนาบรรทัดเดิมของคุณไว้ใน Backups
</details>

<details><summary><b>โปรแกรมนี้แก้อาการวาร์ป (rubberbanding) หรือ ping สูงได้ไหม?</b></summary>

ไม่ได้ นั่นคือแลคจากเน็ต ซึ่งมาจากการเชื่อมต่อของคุณหรือจากเซิร์ฟเวอร์ ส่วน Rust FPS Booster แก้แลคจากเฟรมบนเครื่องของคุณ กราฟ frame time จะช่วยให้คุณแยกสองอย่างนี้ออกจากกันได้
</details>

<details><summary><b>ทำไม Rust รีเซ็ตการตั้งค่าของฉันหลังอัปเดต?</b></summary>

อัปเดตบางตัวจะแทนที่หรือเขียน `client.cfg` ใหม่ ถ้าเปิด *Re-apply after Rust updates* ไว้ โปรแกรมจะตรวจพบการเปลี่ยนแปลง สำรองข้อมูล แล้วใส่พรีเซ็ตของคุณกลับให้
</details>

<details><summary><b>จะย้อนกลับทุกอย่างได้อย่างไร?</b></summary>

*Backups → Original settings → Restore* แบ็กอัปชุดดั้งเดิมจะถูกเก็บตอนเปิดโปรแกรมครั้งแรก และไม่ถูกลบอัตโนมัติเด็ดขาด ตอนถอนการติดตั้งก็มีตัวเลือกให้กู้คืนด้วย
</details>

<details><summary><b>ใช้บน macOS หรือ Linux ได้ไหม?</b></summary>

ไม่ได้ในเวอร์ชัน 1.0 โปรแกรมนี้เป็นโปรแกรมบน Windows สำหรับ Rust เวอร์ชัน Steam
</details>

<a id="roadmap"></a>
## แผนพัฒนา

- [x] กำหนดขนาด gc.buffer ตาม RAM ที่ติดตั้ง
- [x] พรีเซ็ต client.cfg: Potato, Raid ready, Balanced
- [x] จัดระเบียบ launch options พร้อมตรวจจับ flag ที่เป็น placebo
- [x] Benchmark วัด frame time พร้อม 1% low และจำนวนครั้งที่ค้าง
- [x] สำรองข้อมูล มุมมอง diff และกู้คืนในคลิกเดียว
- [x] ใส่ค่ากลับให้หลัง Rust อัปเดต
- [ ] นำเข้าและส่งออกพรีเซ็ตเป็นไฟล์ เพื่อแชร์กับทีมของคุณ
- [ ] เทียบผลการรันของคุณกับผลแบบไม่ระบุตัวตนจากคอมมูนิตี้บนฮาร์ดแวร์ใกล้เคียงกัน (ต้องเลือกเปิดเอง)
- [ ] UI ภาษาโปรตุเกส เยอรมัน และโปแลนด์
- [ ] แพ็กเกจ winget และ Scoop

## พัฒนาด้วย

<img src="https://img.shields.io/badge/Tauri-2-2a2624?style=flat-square&labelColor=171514" alt="Tauri 2">
<img src="https://img.shields.io/badge/TypeScript-5-2a2624?style=flat-square&labelColor=171514" alt="TypeScript">
<img src="https://img.shields.io/badge/Rust%20(the%20language)-stable-2a2624?style=flat-square&labelColor=171514" alt="ภาษาโปรแกรม Rust">

ใช่แล้ว โปรแกรมเพิ่ม FPS เกม Rust ที่เขียนด้วยภาษา Rust งานออกแบบ UI อยู่ใน [`design/`](design/DESIGN.md)

<a id="contributing"></a>
## ร่วมพัฒนา

ยินดีรับรายงานบั๊ก วิธีแก้ที่มีผลวัดจริง และงานแปลภาษา อ่าน [CONTRIBUTING.md](CONTRIBUTING.md) ก่อน วิธีแก้ใหม่ต้องมีผล benchmark ก่อนและหลัง และต้องย้อนกลับได้ ปัญหาด้านความปลอดภัย: ดูที่ [SECURITY.md](SECURITY.md)

<a href="https://star-history.com/#surfacegurushake/rust-fps-booster&Date"><img src="https://api.star-history.com/svg?repos=surfacegurushake/rust-fps-booster&type=Date&theme=dark" width="600" alt="ประวัติจำนวนดาวของ Rust FPS Booster"></a>

<a href="https://github.com/surfacegurushake/rust-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=surfacegurushake/rust-fps-booster" alt="ผู้ร่วมพัฒนา Rust FPS Booster"></a>

## สัญญาอนุญาตและข้อจำกัดความรับผิดชอบ

MIT ดูรายละเอียดที่ [LICENSE](LICENSE)

Rust FPS Booster เป็นโปรเจกต์อิสระ ไม่มีส่วนเกี่ยวข้องกับ Facepunch Studios, Valve หรือ Epic Games และไม่ได้รับการรับรองหรือสนับสนุนจากบริษัทเหล่านี้ ชื่อ Rust เป็นเครื่องหมายการค้าของ Facepunch Studios Ltd ส่วน Steam เป็นเครื่องหมายการค้าของ Valve Corporation และ Easy Anti-Cheat เป็นเครื่องหมายการค้าของ Epic Games, Inc. ภาพหน้าจอเกมใน mockup ของโปรแกรมเป็นลิขสิทธิ์ © Facepunch Studios และใช้เพื่อประกอบคำอธิบายเท่านั้น ตัวเลข benchmark ทั้งหมดมาจากเครื่องทดสอบอ้างอิงที่ระบุไว้ข้างต้น ผลลัพธ์บนเครื่องของคุณจะต่างออกไป

---

<div align="center">

ถ้า Rust FPS Booster ช่วยให้การเรดของคุณลื่นขึ้น ฝากกด ⭐ ให้ repo นี้ด้วย ผู้เล่นคนอื่นจะได้หาเจอ

<sub>คีย์เวิร์ด: เพิ่ม FPS Rust · โปรแกรมเพิ่ม FPS Rust · Rust กระตุก · แก้กระตุก Rust · แก้แลค Rust · Rust FPS ตก · ตั้งค่า Rust ให้ลื่น · Rust launch options · gc.buffer · Rust client.cfg · Rust คอมสเปกต่ำ · โปรแกรมฟรี · rust fps boost · rust fps booster · rust stutter fix · rust best settings</sub>

</div>
