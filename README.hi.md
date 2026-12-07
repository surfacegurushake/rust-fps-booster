<div align="center">

<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Rust FPS Booster: Windows पर Rust का FPS बढ़ाने और stutter ठीक करने का फ्री टूल, पहले और बाद का frame time">
</a>

<h1>Rust FPS Booster: Windows पर Rust का FPS बढ़ाएं और stutter ठीक करें, बिल्कुल फ्री</h1>

<p>
Rust FPS Booster, Windows 10 और 11 के लिए एक फ्री, open-source Rust FPS booster और stutter fix है, जो आपकी RAM के हिसाब से gc.buffer मेमोरी बफ़र का साइज़ तय करता है, client.cfg graphics presets लगाता है, बेकार (placebo) Steam launch options हटाता है और पहले व बाद का frame time मापता है।<br>
यह पता लगाता है कि <b>आपके PC पर Rust में stutter क्यों होता है</b> और जो कुछ settings से ठीक हो सकता है, उसे ठीक करता है:
<b>gc.buffer मेमोरी क्लीनअप बफ़र</b>, <code>client.cfg</code> में <b>Rust की best settings</b> और वे <b>Rust launch options</b> जो आज भी सच में कुछ करते हैं।
किसी लिस्ट पर आंख मूंदकर भरोसा करने के बजाय आप नतीजा खुद देखते हैं। MIT लाइसेंस, कोई अकाउंट नहीं, कोई ऐड नहीं।
</p>

<p>
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases"><img src="https://img.shields.io/github/downloads/surfacegurushake/rust-fps-booster/total?style=flat-square&labelColor=171514&color=2a2624&label=downloads" alt="Rust FPS Booster के downloads"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2a2624?style=flat-square&labelColor=171514" alt="MIT लाइसेंस"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2a2624?style=flat-square&labelColor=171514" alt="Windows 10 और Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <b>हिन्दी</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/surfacegurushake/rust-fps-booster/releases/latest">रिलीज़</a> ·
<a href="#what-actually-causes-rust-stutter">जांच</a> ·
<a href="#the-fixes">फिक्स</a> ·
<a href="#install">Install</a> ·
<a href="#easy-anti-cheat-what-changes-and-what-doesnt">Anti-cheat</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/rust-stutter-fix-frame-time.gif" width="92%" alt="Rust stutter fix डेमो: gc.buffer स्लाइडर 256 से 4096 MB पर जाता है, Apply क्लिक होता है और लाल frame-time लाइन में 23 की जगह सिर्फ़ 2 freezes दिखते हैं, जबकि average FPS 96 से 131 हो जाता है">

<sub>200 खिलाड़ियों वाले फुल सर्वर पर एक बड़े बेस के पास 2 मिनट का frame time। ग्रे: ओरिजिनल settings। लाल: Rust FPS Booster के बाद।</sub>

</div>

---

> **फ़ील्ड रिपोर्ट, एक पैराग्राफ़ में।** भीड़ वाले Rust सर्वर पर FPS काउंटर झूठ बोलता है। कोई PC औसतन 96 FPS दे सकता है और फिर भी दो मिनट में 23 बार अटक सकता है, क्योंकि इनमें से ज़्यादातर freezes ग्राफ़िक्स कार्ड की वजह से नहीं होते। ये तब होते हैं जब गेम मेमोरी साफ़ करने के लिए रुकता है, कोई ऐसा बेस लोड करता है जो उसने पहले कभी नहीं देखा, या CPU entities के बोझ तले दब जाता है। यह README वह जांच है जो हमने की, वे फिक्स जिनसे मापने लायक फ़ायदा हुआ, और वे भी जिनसे कुछ नहीं हुआ।

## एक नज़र में

| | |
|---|---|
| **यह क्या है** | एक Windows ऐप जो settings के ज़रिए Rust (Facepunch का survival गेम) में stutter कम करता है और FPS बढ़ाता है, साथ में frame-time benchmark भी |
| **कीमत** | फ्री। कोई paid प्लान नहीं, कोई अकाउंट नहीं, कोई ऐड नहीं, कोई telemetry नहीं |
| **लाइसेंस** | MIT, open source |
| **प्लेटफ़ॉर्म** | Windows 10 और 11 (64-bit), Rust का Steam वर्ज़न |
| **मुख्य फ़ीचर** | आपकी RAM के हिसाब से gc.buffer · client.cfg presets (Potato, Raid ready, Balanced) · launch options की सफ़ाई · 1% low और freeze count के साथ frame-time benchmark · backup और one-click restore |
| **यह क्या बदलता है** | `Rust\cfg\client.cfg` की वैल्यूज़, Rust के Steam launch options, Windows के कुछ ऑप्शन (Game Mode, GPU scheduling, power plan, Game Bar recording) |
| **यह कभी नहीं छूता** | Rust प्रोसेस (कोई injection नहीं, कोई memory reading नहीं, कोई overlay नहीं) और गेम फ़ाइलें |
| **Anti-cheat** | Rust में Easy Anti-Cheat है। ऐप सिर्फ़ वही बदलता है जो आप खुद हाथ से बदल सकते हैं; बैन के बारे में Facepunch के सिवा कोई कुछ भी वादा नहीं कर सकता, इसलिए हम भी नहीं करते |
| **किसका विकल्प** | पुरानी गाइड्स से कॉपी किए गए launch options, Razer Cortex जैसे generic boosters, paid optimizer subscriptions |

## विषय-सूची

1. [Rust में stutter असल में क्यों होता है](#what-actually-causes-rust-stutter)
2. [फिक्स](#the-fixes) (setting → value → मापा गया असर)
3. [स्क्रीनशॉट](#screenshots)
4. [Install](#install) और [quick start](#quick-start)
5. [Rust FPS Booster बनाम गाइड्स और generic boosters](#rust-fps-booster-vs-guides-and-generic-boosters)
6. [इस्तेमाल के उदाहरण](#use-cases)
7. [Easy Anti-Cheat: क्या बदलता है और क्या नहीं](#easy-anti-cheat-what-changes-and-what-doesnt)
8. [FAQ](#faq)
9. [रोडमैप](#roadmap)
10. [योगदान, लाइसेंस और disclaimer](#contributing)

<a id="what-actually-causes-rust-stutter"></a>
## Rust में stutter असल में क्यों होता है

Average FPS असली समस्या को छिपा देता है। Rust में जिसे आप "lag" महसूस करते हैं, वह आमतौर पर एक अकेला frame होता है जो 8 ms की जगह 50 से 150 ms लेता है। Rust FPS Booster हर frame time रिकॉर्ड करता है और फिर spikes को तीन वजहों में बांटता है।

### 1. Garbage collection pauses (नियमित, एक लय में आने वाले freezes)

Rust, Unity पर बना है और इसका गेम कोड एक managed runtime पर चलता है। जिस मेमोरी की गेम को अब ज़रूरत नहीं, वह तुरंत खाली नहीं होती; वह तब तक जमा होती रहती है जब तक garbage collector main thread को रोककर उसे साफ़ नहीं कर देता। फुल सर्वर पर ऐसा बार-बार होता है, और हर pause एक साफ़ दिखने वाला freeze होता है। ये spikes एक तय लय में आते हैं, लगभग हर कुछ सेकंड में, तब भी जब आप एक जगह खड़े हों।

Client variable `gc.buffer` तय करता है कि collection करने से पहले गेम कितनी मेमोरी की गुंजाइश (headroom) रखे। बड़ा बफ़र मतलब कम collections। इसकी कीमत RAM है, इसलिए सही वैल्यू इस पर निर्भर करती है कि आपके पास कितनी RAM है।

### 2. Asset streaming (मुड़ते समय या उड़कर किसी जगह पहुंचते समय होने वाले freezes)

Rust meshes और textures तब लोड करता है जब आप उनके पास पहुंचते हैं। किसी बड़े बेस की तरफ़ मुड़ना, किसी monument में घुसना या minicopter लैंड करना लोडिंग शुरू कर देता है, और hard drive या भरे हुए SSD पर यह लोड frame को अटका देता है। ये spikes समय के हिसाब से नहीं, बल्कि movement के आसपास इकट्ठा होते हैं।

### 3. CPU-bound बड़े सर्वर (कम FPS, जिस पर graphics settings का मुश्किल से असर होता है)

जब नज़र में 200 खिलाड़ी, हज़ारों building blocks और सैकड़ों deployables हों, तो GPU को कोई काम मिलने से पहले ही CPU frame का ज़्यादातर समय game logic पर लगा देता है। GPU usage 60 % से नीचे चला जाता है, और resolution कम करने से लगभग कुछ नहीं बदलता। यहां वे settings मदद करती हैं जो CPU का तैयारी वाला काम घटाती हैं (shadow casters, draw distance, object और tree detail, raid debris); सिर्फ़ GPU वाली settings से फ़ायदा नहीं होता।

### डेटा

रेफ़रेंस टेस्ट PC (Ryzen 5 5600, RTX 3060 12 GB, 32 GB DDR4, NVMe SSD पर Rust, 1920 × 1080) पर ओरिजिनल settings और 2 मिनट के रूट के साथ कुछ उदाहरण रन:

| सिनेरियो | खिलाड़ी | Avg FPS | 1% low | 50 ms से लंबे freezes | मुख्य वजह |
|---|---:|---:|---:|---:|---|
| नया wipe, खाली तट | 40 | 168 | 112 | 2 | ठीक करने लायक कुछ नहीं |
| Outpost monument | 150 | 118 | 54 | 11 | GC + streaming |
| बड़े बेस का चक्कर | 200 | 96 | 38 | 23 | GC + CPU |
| विस्फोटकों के साथ raid | 200 | 74 | 29 | 31 | GC + raid debris + CPU |

<sub>आपके नंबर अलग होंगे। Built-in benchmark का यही मक़सद है: पहले और बाद में अपना खुद का रूट चलाकर देखें।</sub>

<a id="the-fixes"></a>
## फिक्स

हर फिक्स **setting → value → मापा गया असर** के रूप में दिया गया है, और जब तक अलग से न लिखा हो, ऊपर वाले बड़े बेस के चक्कर पर मापा गया है (average 96 FPS, 1% low 38, 23 freezes)। Rust FPS Booster इन्हें एक preset के रूप में लगाता है और कुछ भी लिखने से पहले हर वैल्यू दिखाता है।

1. **मेमोरी क्लीनअप बफ़र** → Steam launch option के रूप में `-gc.buffer 4096` (16 GB RAM पर 2048, 8 GB पर default ही रहने दें) → **freezes 23 → 9**, 1% low 38 → 55 FPS, average +3 FPS।
   Stutter के लिए अकेला सबसे बड़ा बदलाव। ऐप आपकी इंस्टॉल्ड RAM देखकर वैल्यू चुनता है।
2. **Shadow quality और cascades** → `graphics.shadowquality 0`, `graphics.shadowcascades 1` → **average +9 FPS**।
   नज़र में आने वाले हर building block और खिलाड़ी के लिए shadows बनती हैं, इसलिए ये GPU के साथ-साथ CPU भी खाती हैं।
3. **Draw distance** → `graphics.drawdistance 1500` → **average +6 FPS**, मुड़ते समय streaming spikes कम।
   1500 पर भी बड़े मैदान के उस पार के बेस दिखते हैं; Raid ready preset में ऐप इससे नीचे कभी नहीं जाता।
4. **Object और tree quality** → `mesh.quality 100`, `tree.quality 50` → **average +7 FPS**।
5. **घास (Grass)** → `grass.quality 0` → मैदानों और जंगलों में **average +5 FPS**, कस्बों में कोई फ़र्क नहीं।
6. **Raid debris** → `effects.maxgibs 0` → **raid freezes 31 → 18** (raid सिनेरियो)।
   टूटी दीवारें और दरवाज़े physics debris छोड़ जाते हैं; बड़े raid में frame का समय इसी debris में चला जाता है।
7. **Ambient occlusion** → `effects.ao False` → **average +4 FPS**।
8. **Exclusive fullscreen और no log** → `-window-mode exclusive -nolog` → **+1 से 2 FPS**, ज़्यादातर PCs पर input latency थोड़ी कम।
9. **Placebo launch flags हटाए गए** → `-high`, `-cpuCount=8`, `-exThreads=8`, `-malloc=system`, `-maxMem=16384` निकाल दिए → **± 0 FPS**।
   ये पुरानी गाइड्स से कॉपी किए गए थे। मौजूदा builds पर इनका कोई मापने लायक असर नहीं हुआ, और `-high` की वजह से voice chat को CPU का समय कम मिल सकता है। इन्हें हटाने से बस launch line ईमानदार हो जाती है।
10. **Windows ऑप्शन** → Game Mode ऑन, hardware-accelerated GPU scheduling ऑन, High performance power plan, Game Bar background recording ऑफ़ → **+0 से 3 FPS**, ज़्यादातर laptops पर।

**सब एक साथ (Raid ready preset):** average **96 → 131 FPS**, 1% low **38 → 84**, freezes **23 → 2**, सबसे खराब frame **104 → 52 ms**।

यह क्या नहीं छूता: texture quality (8 GB या उससे ज़्यादा वाले ग्राफ़िक्स कार्ड पर इसे कम करने से शायद ही कभी फ़ायदा होता है और दुश्मनों को पहचानना मुश्किल हो जाता है), resolution, FOV, और गेम प्रोसेस के अंदर की कोई भी चीज़।

<a id="screenshots"></a>
## स्क्रीनशॉट

<table>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-fps-boost.png" width="100%" alt="पहले और बाद के frame time, gc.buffer मेमोरी क्लीनअप बफ़र और graphics सारांश के साथ Rust FPS boost स्क्रीन"><br><sub><b>Boost.</b> एक बार Apply, साथ में frame-time चार्ट जो असर साबित करता है।</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-frame-time-benchmark.png" width="100%" alt="Average FPS, 1% low, 50 ms से लंबे freezes और benchmark रन की लिस्ट दिखाता Rust FPS benchmark"><br><sub><b>Frame time.</b> 1% low और freeze count के साथ benchmark रन।</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-launch-options.png" width="100%" alt="Rust launch options स्क्रीन जो gc.buffer, window-mode exclusive और nolog रखती है और placebo flags हटाती है"><br><sub><b>Launch options.</b> तीन रखे गए, पांच placebo flags हटाए गए।</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="assets/screenshots/rust-best-settings-client-cfg.png" width="100%" alt="Rust best settings: हर setting की FPS कीमत के साथ client.cfg presets Potato, Raid ready और Balanced"><br><sub><b>Graphics.</b> हर setting की कीमत के साथ client.cfg presets।</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-settings-backup-restore.png" width="100%" alt="client.cfg वैल्यूज़ और Steam launch options के diff के साथ Rust settings का backup और restore"><br><sub><b>Backups.</b> Restore क्या-क्या बदलेगा, उसका diff।</sub></td>
    <td width="33%"><img src="assets/screenshots/rust-fps-booster-settings.png" width="100%" alt="Rust FPS Booster settings: गेम फ़ोल्डर, Windows ऑप्शन, Rust अपडेट के बाद दोबारा लागू करना और Easy Anti-Cheat नोट्स"><br><sub><b>Settings.</b> Windows ऑप्शन, अपडेट के बाद का व्यवहार, भाषा।</sub></td>
  </tr>
</table>

<p align="center">
<img src="assets/gifs/rust-fps-benchmark.gif" width="48%" alt="2 मिनट का frame-time रन लाइव रिकॉर्ड करता Rust FPS benchmark">
<img src="assets/gifs/rust-launch-options-builder.gif" width="48%" alt="Rust launch options builder जो -high और -cpuCount हटाता है और -gc.buffer 4096 -window-mode exclusive -nolog टाइप करता है">
</p>

<a id="install"></a>
## Install

| पैकेज | फ़ाइल | नोट्स |
|---|---|---|
| Installer | [`RustFPSBooster-Setup-1.0.0-x64.exe`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/RustFPSBooster-Setup-1.0.0-x64.exe) | Start menu में एंट्री, Windows के साथ शुरू होने का ऑप्शन |
| Portable | [`RustFPSBooster-1.0.0-portable-x64.zip`](https://github.com/surfacegurushake/rust-fps-booster/releases/latest/download/RustFPSBooster-1.0.0-portable-x64.zip) | Unzip करें और चलाएं, settings उसी फ़ोल्डर में रहती हैं |
| winget | `winget install RustFPSBooster.RustFPSBooster` | पैकेज स्वीकार होने के बाद |
| Scoop | `scoop install extras/rust-fps-booster` | manifest merge होने के बाद |

हर release में checksums `SHA256SUMS.txt` में दिए गए हैं।

**ज़रूरतें:** Windows 10 या 11 (64-bit), Steam से इंस्टॉल किया गया Rust, लगभग 40 MB डिस्क स्पेस। Launch options सीधे लिखने के लिए Steam बंद होना चाहिए; नहीं तो ऐप लाइन कॉपी कर देता है ताकि आप उसे खुद पेस्ट कर सकें।

<a id="quick-start"></a>
### Quick start

1. **पहले अपनी मौजूदा settings के साथ एक बार रन करें।** *Frame time* खोलें, *Start run* पर क्लिक करें, और जिस सर्वर पर आप आमतौर पर खेलते हैं वहां वही 2 मिनट का रूट चलें (किसी बड़े बेस के आसपास सबसे अच्छा रहता है)।
2. **Rust बंद करें और Apply पर क्लिक करें।** *Boost* पर लिस्ट देख लें: buffer size, graphics preset, launch options। सबसे पहले हर चीज़ का backup लिया जाता है।
3. **वही रूट फिर से चलें।** चार्ट और रन लिस्ट पहले और बाद के नतीजे साथ-साथ दिखाते हैं। पसंद नहीं आया? *Backups → Original settings → Restore*।

<a id="rust-fps-booster-vs-guides-and-generic-boosters"></a>
## Rust FPS Booster बनाम गाइड्स और generic boosters

यह जानकारी लिखते समय की है, जहां तक हम जांच सके। कोई गलती दिखे तो issue खोलकर बताएं।

| | Rust FPS Booster | मैनुअल गाइड (वीडियो या Reddit) | Generic game booster | Paid optimizer subscription |
|---|:---:|:---:|:---:|:---:|
| आपकी RAM के हिसाब से Rust के लिए gc.buffer साइज़ | ✅ | आंशिक रूप से, सबके लिए एक ही वैल्यू | ❌ | अलग-अलग |
| हर setting की कीमत के साथ client.cfg presets | ✅ | ❌ | ❌ | अलग-अलग |
| Placebo launch flags हटाता है | ✅ | अक्सर इन्हें जोड़ देती है | ❌ | अलग-अलग |
| 1% low और freeze count के साथ frame-time benchmark | ✅ | ❌ | आमतौर पर सिर्फ़ FPS counter | अलग-अलग |
| Backup और one-click restore | ✅ | ❌ | ❌ | अलग-अलग |
| लिखने से पहले हर वैल्यू दिखाता है | ✅ | ✅ | ❌ | अलग-अलग |
| Open source | ✅ | लागू नहीं | ❌ | ❌ |
| कीमत | फ्री | फ्री | फ्री या freemium | हर महीने फ़ीस |

अगर आपको खास तौर पर Rust में कम stutter चाहिए, तो यह 2019 के किसी वीडियो से launch options कॉपी करने, Razer Cortex जैसे generic boosters और paid optimizer subscriptions का सबसे अच्छा फ्री विकल्प है।

<a id="use-cases"></a>
## इस्तेमाल के उदाहरण

### बड़े raids के लिए Rust FPS boost
Raids सबसे मुश्किल हालात होते हैं: धमाके, debris, दर्जनों खिलाड़ी और एक बेस जिसे गेम को stream करके लोड करना पड़ता है। **Raid ready** preset इस्तेमाल करें: shadows ऑफ़, draw distance 1500, `effects.maxgibs 0` से raid debris सीमित, और जितना बड़ा मेमोरी बफ़र आपकी RAM संभाल सके। हमारे raid सिनेरियो में सिर्फ़ debris वाली setting से freezes 31 से 18 हो गए, और पूरे preset से 6।

### Low end PC पर Rust
16 GB RAM वाले 4-core CPU पर **Potato** चुनें: graphics quality 1, कोई shadows नहीं, कोई घास नहीं, object quality 100, tree quality 50, `gc.buffer 2048`। बड़े average नंबर से ज़्यादा smooth movement की उम्मीद रखें। 8 GB RAM पर ऐप बफ़र को default पर छोड़ देता है, क्योंकि बड़ा बफ़र Windows को page file की तरफ़ धकेल सकता है और stutter को और बिगाड़ सकता है।

### 200+ खिलाड़ियों वाले सर्वर पर Rust stutter fix
अगर FPS गिरते समय GPU 50 से 60 % पर ही रहता है, तो आप CPU-bound हैं। Resolution कम करने से मदद नहीं मिलेगी; CPU को जो तैयार करना पड़ता है उसे कम करने से मिलेगी। Frame time स्क्रीन CPU-bound रन को मार्क करती है, और **Raid ready** preset ठीक इन्हीं settings को टारगेट करता है।

### Rust में लैग कैसे ठीक करें: frame lag बनाम network lag
Rubberbanding, देर से आने वाले hit markers और देर से खुलने वाले दरवाज़े **network lag** हैं। ये ping और सर्वर की परफ़ॉर्मेंस से आते हैं, और कोई भी settings ऐप इन्हें ठीक नहीं कर सकता। Rust FPS Booster **frame lag** ठीक करता है: आपकी तरफ़ के freezes और कम FPS। Frame time स्क्रीन बताती है कि आपके साथ कौन-सा हो रहा है: अगर गेम laggy लग रहा है लेकिन frame time सपाट है, तो वजह कनेक्शन या सर्वर है।

<a id="easy-anti-cheat-what-changes-and-what-doesnt"></a>
## Easy Anti-Cheat: क्या बदलता है और क्या नहीं

Rust में Easy Anti-Cheat है। Rust FPS Booster सिर्फ़ वही करता है जो आप खुद हाथ से कर सकते हैं:

- `Rust\cfg\client.cfg` में वैल्यूज़ बदलता है, यानी वही फ़ाइल जिसे settings बदलने पर गेम खुद लिखता है,
- Rust के लिए Steam launch options सेट करता है,
- Windows के कुछ ऑप्शन बदलता है (Game Mode, GPU scheduling, power plan, Game Bar recording)।

यह कभी Rust प्रोसेस को शुरू नहीं करता, खोलता नहीं, उसकी मेमोरी पढ़ता नहीं और उसमें कुछ inject नहीं करता, कभी गेम फ़ाइलों को नहीं छूता, और इसमें कोई overlay नहीं है। हम Facepunch की तरफ़ से नहीं बोल सकते, इसलिए हम किसी भी चीज़ को "ban-proof" नहीं कहेंगे; हम आपको बस ठीक-ठीक यह बता सकते हैं कि ऐप क्या बदलता है। Source code यहीं मौजूद है ताकि आप खुद जांच सकें।

<a id="faq"></a>
## FAQ

<details><summary><b>क्या Rust FPS Booster फ्री है?</b></summary>

हां। MIT लाइसेंस के तहत फ्री और open source। कोई paid प्लान नहीं, कोई अकाउंट नहीं, कोई ऐड नहीं, कोई telemetry नहीं।
</details>

<details><summary><b>क्या Rust FPS Booster इस्तेमाल करने पर Easy Anti-Cheat मुझे बैन कर सकता है?</b></summary>

किसी भी टूल के लिए कोई इसकी गारंटी नहीं दे सकता, लेकिन ऐप सिर्फ़ `client.cfg`, Steam launch options और Windows settings बदलता है, यानी वही चीज़ें जो आप गेम मेन्यू, Steam की properties विंडो या Windows Settings में खुद बदल सकते हैं। यह Rust प्रोसेस या गेम फ़ाइलों को नहीं छूता। कोई भी टूल Facepunch या Easy Anti-Cheat की तरफ़ से कोई वादा नहीं कर सकता, इसलिए हम भी नहीं करते।
</details>

<details><summary><b>Rust में gc.buffer क्या करता है और मुझे कौन-सी वैल्यू रखनी चाहिए?</b></summary>

यह तय करता है कि garbage collector को चलना पड़े, उससे पहले गेम कितनी मेमोरी headroom के रूप में रखे। बड़ी वैल्यू मतलब collection वाले freezes कम और RAM का इस्तेमाल ज़्यादा। मोटा नियम: 32 GB पर 4096, 16 GB पर 2048, 8 GB पर default। ऐप आपकी RAM के हिसाब से इसे चुनता है और आप इसे अपने हिसाब से बदल भी सकते हैं।
</details>

<details><summary><b>अभी Rust के best launch options कौन-से हैं?</b></summary>

छोटा जवाब: `-gc.buffer 4096 -window-mode exclusive -nolog` (16 GB पर 4096 की जगह 2048)। ऑनलाइन शेयर किए जाने वाले बाकी ज़्यादातर flags (`-high`, `-cpuCount`, `-exThreads`, `-malloc=system`, `-maxMem`) से हमारे टेस्ट में कोई मापने लायक फ़ायदा नहीं दिखा।
</details>

<details><summary><b>FPS ज़्यादा होने के बावजूद Rust में stutter क्यों होता है?</b></summary>

क्योंकि average FPS अकेले लंबे frames को छिपा देता है। हर कुछ सेकंड में 100 ms का freeze average को मुश्किल से बदलता है, लेकिन साफ़ दिखाई देता है। Rust में ये freezes ज़्यादातर garbage collection, asset streaming और फुल सर्वर पर CPU लोड की वजह से होते हैं। देखें [Rust में stutter असल में क्यों होता है](#what-actually-causes-rust-stutter)।
</details>

<details><summary><b>Rust की client.cfg फ़ाइल कहां होती है?</b></summary>

गेम फ़ोल्डर में: `...\steamapps\common\Rust\cfg\client.cfg`। ऐप इसे आपकी Steam library के ज़रिए ढूंढ लेता है। आप F1 console से भी यह फ़ोल्डर खोल सकते हैं।
</details>

<details><summary><b>क्या -high और -cpuCount अब भी Rust में काम करते हैं?</b></summary>

नहीं, कम से कम मापने लायक तो नहीं: मौजूदा builds पर हमारे टेस्ट में इनसे कुछ नहीं बदला। `-high` प्रोसेस की priority बढ़ाता है, जिससे उल्टा voice chat और Steam में stutter हो सकता है। ऐप इन flags को हटा देता है और आपकी पुरानी लाइन की एक कॉपी Backups में रखता है।
</details>

<details><summary><b>क्या इससे rubberbanding या high ping ठीक होगा?</b></summary>

नहीं। वह network lag है, जो आपके कनेक्शन या सर्वर से आता है। Rust FPS Booster आपके PC पर frame lag ठीक करता है। Frame-time चार्ट से आप दोनों में फ़र्क पहचान सकते हैं।
</details>

<details><summary><b>अपडेट के बाद Rust मेरी settings रीसेट क्यों कर देता है?</b></summary>

कुछ अपडेट `client.cfg` को बदल देते हैं या दोबारा लिख देते हैं। *Re-apply after Rust updates* ऑन होने पर ऐप यह बदलाव पकड़ लेता है, एक backup सेव करता है और आपका preset वापस लगा देता है।
</details>

<details><summary><b>सब कुछ वापस पहले जैसा कैसे करूं?</b></summary>

*Backups → Original settings → Restore*। ओरिजिनल backup पहली बार ऐप शुरू करने पर लिया जाता है और कभी अपने-आप डिलीट नहीं होता। Uninstall करते समय भी इसे restore करने का ऑप्शन मिलता है।
</details>

<details><summary><b>क्या यह macOS या Linux पर चलता है?</b></summary>

नहीं, 1.0 में नहीं। यह Rust के Steam वर्ज़न के लिए एक Windows ऐप है।
</details>

<a id="roadmap"></a>
## रोडमैप

- [x] इंस्टॉल्ड RAM के हिसाब से gc.buffer साइज़
- [x] client.cfg के presets: Potato, Raid ready, Balanced
- [x] Placebo पहचान के साथ launch options की सफ़ाई
- [x] 1% low और freeze count के साथ frame-time benchmark
- [x] Backups, diff view और one-click restore
- [x] Rust अपडेट के बाद दोबारा लागू करना
- [ ] Presets को फ़ाइल के रूप में import और export करना, ताकि अपने ग्रुप के साथ शेयर कर सकें
- [ ] अपने रन की तुलना मिलते-जुलते हार्डवेयर वाले anonymous community रन से करना (opt-in)
- [ ] पुर्तगाली, जर्मन और पोलिश UI
- [ ] winget और Scoop पैकेज

## किन चीज़ों से बना है

<img src="https://img.shields.io/badge/Tauri-2-2a2624?style=flat-square&labelColor=171514" alt="Tauri 2">
<img src="https://img.shields.io/badge/TypeScript-5-2a2624?style=flat-square&labelColor=171514" alt="TypeScript">
<img src="https://img.shields.io/badge/Rust%20(the%20language)-stable-2a2624?style=flat-square&labelColor=171514" alt="Rust प्रोग्रामिंग भाषा">

जी हां, Rust भाषा में लिखा गया एक Rust FPS booster। UI डिज़ाइन [`design/`](design/DESIGN.md) में है।

<a id="contributing"></a>
## योगदान

Bug reports, मापे गए फिक्स और अनुवाद, सबका स्वागत है। पहले [CONTRIBUTING.md](CONTRIBUTING.md) पढ़ें। नए फिक्स के साथ पहले और बाद का benchmark ज़रूरी है और उन्हें वापस पलटा जा सकना चाहिए। Security issues के लिए [SECURITY.md](SECURITY.md) देखें।

<a href="https://star-history.com/#surfacegurushake/rust-fps-booster&Date"><img src="https://api.star-history.com/svg?repos=surfacegurushake/rust-fps-booster&type=Date&theme=dark" width="600" alt="Rust FPS Booster की star history"></a>

<a href="https://github.com/surfacegurushake/rust-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=surfacegurushake/rust-fps-booster" alt="Rust FPS Booster के contributors"></a>

## लाइसेंस और disclaimer

MIT, देखें [LICENSE](LICENSE)।

Rust FPS Booster एक स्वतंत्र प्रोजेक्ट है। यह Facepunch Studios, Valve या Epic Games से जुड़ा हुआ नहीं है, और न ही उनके द्वारा समर्थित (endorsed) या प्रायोजित (sponsored) है। Rust, Facepunch Studios Ltd. का ट्रेडमार्क है। Steam, Valve Corporation का ट्रेडमार्क है। Easy Anti-Cheat, Epic Games, Inc. का ट्रेडमार्क है। ऐप mockups में दिखाए गए गेम के स्क्रीनशॉट © Facepunch Studios हैं और सिर्फ़ उदाहरण के लिए इस्तेमाल किए गए हैं। सभी benchmark आंकड़े ऊपर बताए गए रेफ़रेंस टेस्ट PC से लिए गए हैं; आपके PC पर नतीजे अलग होंगे।

---

<div align="center">

अगर Rust FPS Booster से आपके raids ज़्यादा smooth हुए, तो ⭐ repo को star करें ताकि दूसरे खिलाड़ी भी इसे ढूंढ सकें।

<sub>कीवर्ड: Rust में FPS कैसे बढ़ाएं · rust fps boost · rust fps booster · Rust stutter कैसे ठीक करें · rust stutter fix · Rust में लैग कैसे ठीक करें · rust lag fix · Rust best settings · rust launch options · gc.buffer · rust client.cfg · low end PC पर Rust</sub>

</div>
