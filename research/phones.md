# Gaze regions on phones: what differs from laptops

Research for issue #5. Written 2026-12-10. Every claim has a source URL. Anything I could not confirm from a primary source is marked **(unverified)**. Judgements and arithmetic that are mine, not a source's, are marked **(my arithmetic)** or **(my estimate)**. Terms follow `GLOSSARY.md` on the main branch (visitor, host page, gaze region, calibration target).

## Answer

**Verdict: likely to need its own approach.** The calibration idea (a calibration target that moves and the visitor's eyes follow it) does carry over to phones: Apple ships exactly that on iPhone. The browser platform is also workable. What does not carry over is the grid. On a phone held at a normal distance, neighbouring gaze regions are about 3.4 degrees apart across the narrow side of the screen, against about 6.2 degrees across the narrow side of a 14-inch laptop at 60 cm (my arithmetic, below). The best phone accuracy published without per-person calibration is roughly 2.7 degrees (my conversion of 1.71 cm), which is bigger than the half-width of a phone gaze region (1.7 degrees). Accuracy only gets comfortably inside a region (0.6 to 1 degree) in a lab study after about 30 seconds of per-person calibration data, with a fixed phone and a near-frontal head. So the same pipeline and the same 3 by 3 grid will probably get the rows right and the columns wrong in portrait (and the reverse in landscape). A phone version needs its own decisions: orientation-aware regions, a distance prompt, and probably a coarser grid on the narrow axis. It is not "not worth doing": 0.46 cm is published, and a coarser phone grid looks reachable.

**The three findings that drive this.**

1. Geometry (section 1): phone gaze regions are 0.55 times as far apart as the tightest spacing on a laptop, and 0.36 times as far apart along the laptop's wide axis. In portrait, the narrow axis is the columns.
2. Accuracy (section 2): uncalibrated phone gaze is about 2 to 3 cm (about 2.7 degrees) in the sources I could open; per-person calibration reaches 0.46 cm (0.6 to 1 degree) but with about 100 frames (under 30 seconds of data) in lab conditions.
3. Calibration time (section 4): this is a laptop problem too, but worth repeating. The only moving-target calibration study I could read found 5 seconds was already too fast on a desktop display, and needed 10 seconds or more for under 1 degree. Nothing I found supports 2 seconds on any device.

## 1. The geometry

### Assumed sizes and distances

| Item | Value | Source |
|---|---|---|
| Phone | iPhone 15: 2556 x 1179 pixels, 460 ppi, 147.6 x 71.6 mm body | https://support.apple.com/en-us/111831 |
| Phone screen area | 2556/460 = 5.557 in = 141.1 mm long; 1179/460 = 2.563 in = 65.1 mm wide (my arithmetic; ignores rounded corners) | derived from the line above |
| Phone viewing distance | 36.2 cm when reading text messages, 32.2 cm for web pages (range 17.5 to 58 cm); Google's phone eye tracker assumed 25 to 40 cm; Apple tells visitors to put the phone about 45 cm away for Eye Tracking | https://pubmed.ncbi.nlm.nih.gov/21499163/ , https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382 , https://support.apple.com/en-ie/guide/iphone/iph66057d0f6/ios |
| Laptop | 14-inch MacBook Pro: 3024 x 1964 pixels, 254 ppi | https://support.apple.com/en-us/111340 |
| Laptop screen area | 3024/254 = 11.906 in = 302.4 mm wide; 1964/254 = 7.732 in = 196.4 mm high (my arithmetic) | derived |
| Laptop viewing distance | OSHA recommends 50 to 100 cm from eye to screen; I use 60 cm as the typical value (my choice) | https://www.osha.gov/etools/computer-workstations/components/monitors |

A mid-range Android phone is similar in size; Google's phone study used a 6-inch Pixel 2 XL whose screen it describes as 12 x 9 degrees median viewing angle (https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382). I did not look up Android specs separately, so the Android sizes are **(unverified)**.

### Method

Assume the visitor's eye sits on the perpendicular through the centre of the screen (best case; a real eye is off-axis). The 3 by 3 grid splits the screen into equal cells, so a cell is W/3 by H/3. The angle at the eye between the centres of two neighbouring cells is atan((W/3)/d) horizontally and atan((H/3)/d) vertically, where d is the eye-to-screen distance. The half-width of a cell is half of that spacing; a gaze estimate more than a half-cell off lands in the wrong region.

### Worked numbers (my arithmetic)

Phone, portrait (W = 65.1 mm, H = 141.1 mm; cell 21.7 x 47.0 mm; half-cell 10.9 mm wide, 23.5 mm tall):

| Distance | Column spacing: atan(21.7/d) | Row spacing: atan(47.0/d) | Whole screen |
|---|---|---|---|
| 25 cm | 4.96 deg | 10.66 deg | 14.8 x 31.5 deg |
| 36.2 cm | 3.43 deg | 7.40 deg | 10.3 x 22.1 deg |
| 40 cm | 3.11 deg | 6.71 deg | 9.3 x 20.0 deg |
| 45 cm | 2.76 deg | 5.97 deg | not computed |

Phone, landscape: swap the two columns. Row spacing is the narrow one (3.43 deg at 36.2 cm), column spacing is the wide one (7.40 deg).

Worked line, portrait at 36.2 cm: 65.1 / 3 = 21.7 mm; atan(21.7 / 362) = atan(0.0599) = 3.43 degrees. Rows: 141.1 / 3 = 47.0 mm; atan(47.0 / 362) = atan(0.1298) = 7.40 degrees.

Laptop, 14-inch (W = 302.4 mm, H = 196.4 mm; cell 100.8 x 65.5 mm; half-cell 50.4 mm wide, 32.7 mm tall):

| Distance | Column spacing: atan(100.8/d) | Row spacing: atan(65.5/d) | Whole screen |
|---|---|---|---|
| 50 cm | 11.40 deg | 7.46 deg | 33.7 x 22.2 deg |
| 60 cm | 9.54 deg | 6.23 deg | 28.3 x 18.6 deg |
| 70 cm | 8.19 deg | 5.34 deg | 24.4 x 16.0 deg |
| 100 cm | 5.76 deg | 3.75 deg | 17.2 x 11.2 deg |

Worked line, laptop at 60 cm: 302.4 / 3 = 100.8 mm; atan(100.8 / 600) = 9.54 degrees. Rows: 196.4 / 3 = 65.5 mm; atan(65.5 / 600) = 6.23 degrees.

### Comparison

- Tightest spacing, phone (3.4 deg at 36.2 cm) against tightest spacing, laptop (6.2 deg at 60 cm): ratio 0.55.
- Wide-axis spacing, phone (7.4 deg) against wide-axis spacing, laptop (9.5 deg): ratio 0.78. Narrow axis of the phone against wide axis of the laptop: 3.4 / 9.5 = 0.36.
- The phone's whole screen spans 10.3 x 22.1 degrees; the laptop's spans 28.3 x 18.6 degrees. The visitor's eyes rotate over about one third of the angle horizontally in portrait.
- Moving the phone away helps only slowly: at 45 cm (Apple's recommended Eye Tracking distance) the narrow spacing is still only 2.76 degrees.

### Against published accuracy

Published errors are in centimetres on the screen. To compare, convert at an assumed distance. GazeCapture does not state one in the abstract I read, so I use 36.2 cm for all phone conversions below, which is **(unverified)** as the distance those studies used. Google's phone paper states its own conversion (0.6 to 1 degree for 0.46 cm at 25 to 40 cm). The conversion is sensitive to the distance: Brousseau et al. convert 1.34 cm to 3.8 degrees (an implied distance of about 20 cm), where I get 2.1 degrees at 36.2 cm.

| Published error | Source | As an angle at 36.2 cm (my arithmetic) | Against half of the narrow-axis spacing (1.7 deg phone, 3.1 deg laptop) |
|---|---|---|---|
| iTracker, phones, no calibration: 1.71 cm | https://arxiv.org/abs/1606.05814 | 2.7 deg | larger than the phone half-cell: expect many wrong columns |
| iTracker, phones, with calibration: 1.34 cm | https://arxiv.org/abs/1606.05814 | 2.1 deg | still larger |
| Google 2020, base model, no personalisation: 1.92 cm | https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382 | 3.4 deg at 32.5 cm (my midpoint of 25 to 40) | larger |
| Google 2020, personalised, about 100 frames: 0.46 cm | https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382 | 0.6 to 1 deg (the paper's own figure) | inside the half-cell |
| WebEyeTrack (browser), GazeCapture, 9 calibration samples: 2.32 cm | https://arxiv.org/abs/2508.19544 | 3.7 deg | larger |
| MobileEYE, no calibration, own study: 1.776 cm | https://arxiv.org/html/2506.11932v3 | 2.8 deg | larger |

Laptop webcam, for scale: Chiasm, a commercial webcam tracker, scored 2.39 cm, or 2.28 degrees at 60 cm, over 505 online participants on diverse devices (the abstract does not say laptops only); the open-source WebGazer scored 4.51 cm in the same comparison (https://arxiv.org/abs/2611.04946). WebGazer's own 2016 paper reports an average visual angle of 4.17 degrees (https://jeffhuang.com/papers/WebGazer_IJCAI16.pdf). Against the laptop's tightest half-cell of 3.1 degrees, a 2.3 degree error is workable but close; against the phone's 1.7 degree half-cell, the same 2.3 degrees would not be.

Reading of this table (my estimate): in cm, phone errors look smaller than laptop errors, but they are measured against smaller gaze regions. In portrait, the rows have a half-cell of 23.5 mm (3.7 degrees at 36.2 cm), so a 1.7 to 2.7 degree error still gets the rows mostly right; the columns, with a half-cell of 10.9 mm, are where uncalibrated accuracy fails. The reverse holds in landscape.

## 2. Prior work on phone gaze estimation

| Work | What it did | Accuracy | Per-person calibration | Source |
|---|---|---|---|---|
| iTracker / GazeCapture (Krafka et al., CVPR 2016) | Dataset of over 1,450 people and almost 2.5 million frames from phones and tablets, plus a CNN that runs in real time on a modern mobile device | Phones 1.71 cm uncalibrated, 1.34 cm calibrated; tablets 2.53 cm and 2.12 cm | Gain from calibration is 0.37 cm on phones; how many calibration points were used is not in the abstract (unverified) | https://arxiv.org/abs/1606.05814 |
| Google smartphone eye tracking (Valliappan et al., Nature Communications 2020) | Small ConvNet on 128 x 128 eye crops, 170 K parameters against 8 M for the baseline; Pixel 2 XL; 26 participants in the accuracy study | 1.92 cm base model; 0.46 cm after personalising with about 100 frames (under 30 s of data); 0.42 cm on a device stand and 0.50 cm hand-held, against 0.55 and 0.59 cm for Tobii Pro 2 glasses | Dot calibration: 41 dots over 1 minute; zig-zag calibration: a dot moving slowly across the screen for 60 s | https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382 |
| Google few-shot personalisation (He et al., ICCV 2019 Gaze workshop) | Personalisation that runs entirely on a phone in real time | 24% better than the best calibration-free model with only 3 calibration points; absolute error not in the abstract (unverified) | 3 points | https://research.google/pubs/on-device-few-shot-personalization-for-real-time-gaze-estimation/ |
| WebEyeTrack (2025) | Browser system; BlazeGaze, a 670 KB CNN with 0.16 M parameters; few-shot personalisation with as few as 9 samples; TensorFlow.js | 2.32 cm on GazeCapture, 4.56 cm on MPIIFaceGaze, 7.53 cm on EYEDIAP; 2.4 ms on an iPhone 14 (as reported in the abstract) | 9 samples | https://arxiv.org/abs/2508.19544 , https://arxiv.org/html/2508.19544v1 |
| MobileEYE (Gunawardena et al., 2025) | MobileNet-V3 plus LSTM on 128 x 128 face crops; 50 retained participants | 17.76 mm mean error (iPhone 14: 16.92 mm; Samsung S22: 18.66 mm); older participants much worse (31.06 mm at ages 59 to 68); glasses worse; 12% of recordings had no face found | None | https://arxiv.org/html/2506.11932v3 |
| GazeSwipe (CHI 2025) | Phone and tablet gaze plus swipe, with automatic calibration from the visitor's own interactions | Its estimator scores 2.9 cm on the phone and 3.5 cm on the tablet before calibration; error on tablets stays about 0.5 cm higher than phones after calibration; one participant stayed around 4 cm with no calibration over time | Explicit 9-point calibration is described as "cumbersome"; automatic calibration reduced error. The calibrated absolute figure for phones is **(unverified)**, I did not extract it | https://arxiv.org/pdf/2503.21094 |
| Apple Eye Tracking (iOS 18, native, not web) | Uses the front camera; all processing on device | Not published in the page I read (unverified) | Calibration is a dot that moves around the screen for the visitor to follow, on every turn-on; recalibrates if the face or phone moves | https://support.apple.com/en-ie/guide/iphone/iph66057d0f6/ios |
| Infrared model-based phone gaze (Brousseau et al., 2018) | Prototype infrared phone, chin rest at 30 cm | About 1 degree; the paper's table puts a deep-learning appearance method at about 3.8 degrees (converted from 1.34 cm) | 5 targets, 5 s each | https://pmc.ncbi.nlm.nih.gov/articles/PMC6835552 |
| COMETIC (CHI 2025) | Implicit calibration from cursor use on phones | 446.7 px, 2.57 cm, 3.68 degrees, as reported in a search-result summary; I could not open the 10 MB PDF, so this is **(unverified)** | Implicit | https://pi.cs.tsinghua.edu.cn/wp-content/uploads/2025/06/3706598.3713936.pdf |

What the Google 2020 paper says limits it (same source): extreme head pose, looking down so the eyes look partly closed, holding the phone far away so the eye is small, poor lighting, glasses, 30 Hz frame rate, lab setting with a fixed device stand, and offline (not on-device) processing in that study. Those limits are close to the conditions a host page will meet.

Take-away for this ticket (my estimate): the numbers that would make nine regions comfortable on a phone (0.5 cm, 0.6 to 1 degree) exist only for a purpose-trained model plus per-person calibration of 100 frames or more. Calibration-free and few-shot numbers sit at 1.7 to 2.3 cm, which is the width of a phone gaze region. Issue #4 already notes that GazeCapture's licence bars use of models trained on it in commercial applications; that applies to any phone-specific model, since GazeCapture is the large phone dataset.

## 3. Browser constraints on phones

### Camera access

- `getUserMedia` is available only in secure contexts (HTTPS, localhost, `file:`). In an insecure context `navigator.mediaDevices` is undefined. The visitor must grant permission at least the first time. Iframes need a Permissions Policy `camera` grant (`allow="camera"`), otherwise the call fails with `NotAllowedError` and the visitor is never asked. A prompt that is ignored may leave the promise unresolved. https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia
- User gesture: MDN's getUserMedia page, the W3C Media Capture spec text I read, and WebKit's WebRTC post state no user-gesture requirement for the call itself. I read only the first half of the W3C spec (206,000 characters, 100,000 read), so a gesture rule in the rest is **(unverified)**. Practical rule (my estimate): ask for the camera on a tap anyway, because the permission prompt needs the visitor's attention. https://w3c.github.io/mediacapture-main/ , https://webkit.org/blog/7763/a-closer-look-into-webrtc/
- Front camera: `facingMode: "user"`. When switching cameras, stop the old track first on some browsers. Resolution and frame rate can be requested but only as preferences unless `min`/`exact` is used. https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia
- Camera tracks mute when the page is hidden: if the page is not in view the browser should mute the track and may end it if re-acquisition fails; a muted video track delivers black frames. https://w3c.github.io/mediacapture-main/
- Front-camera frame rate: Google's phone study captured at 30 Hz. https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382 . Frame rates and resolutions that a given mid-range phone's browser actually delivers are **(unverified)**.

### iOS Safari specifics

- WebKit allows one tab to capture at a time; other tabs get their tracks silenced. The visitor can pause capture from the indicator, and WebKit then sends black video frames. The first `getUserMedia` call prompts; later calls for the same device type in the same session do not; visitors can set always allow or deny per site. Page must be HTTPS. https://webkit.org/blog/7763/a-closer-look-into-webrtc/
- Whether the permission persists across page loads on iOS, and exactly what a visitor sees on reload, is **(unverified)**; WebKit's post does not say.
- A `<video>` that shows the camera needs `playsinline` on iPhone, otherwise iPhone may force full screen; muted video may start without a gesture. Apple's policy page says videos without `playsinline` require fullscreen on iPhone and that muted `play()` works without a gesture. https://webkit.org/blog/6784/new-video-policies-for-ios/ , https://developer.apple.com/documentation/webkit/delivering-video-content-for-safari . A WebKit bug about iOS 11 needing `playsinline` for WebRTC video was closed as WONTFIX (as summarised by the search result for https://bugs.webkit.org/show_bug.cgi?id=176843 ; I did not open the bug page, so this line is **(unverified)**).
- Web views inside apps: `getUserMedia` works in `WKWebView` since iOS 14.3 when the embedding app can capture, with its own permission prompt. https://webkit.org/blog/11353/mediarecorder-api/ . Behaviour in in-app browsers of specific apps, and in home-screen web apps, is **(unverified)**.

### Orientation changes

- `screen.orientation` exposes `portrait-primary`, `portrait-secondary`, `landscape-primary`, `landscape-secondary` and is Baseline widely available; Safari has had it since 16.4. https://developer.mozilla.org/en-US/docs/Web/API/Screen/orientation , https://github.com/mdn/browser-compat-data/blob/main/api/ScreenOrientation.json
- `screen.orientation.lock()` works only on mobile and typically only in fullscreen, and Safari (so iOS) does not support it: the compat data records `version_added: false` for Safari. Chrome on Android has had it since version 38. https://developer.mozilla.org/en-US/docs/Web/API/ScreenOrientation/lock , https://github.com/mdn/browser-compat-data/blob/main/api/ScreenOrientation.json . So a host page cannot reliably force portrait on iOS; the module has to cope with the visitor rotating.
- When a device rotates, the spec says `getSettings()` must flip width and height to match the video actually delivered, while constraints are judged in the primary orientation. A module must therefore re-read the video size after every rotation, rebuild the grid (3 rows by 3 columns changes which axis is tight), and treat any earlier calibration as invalid. https://w3c.github.io/mediacapture-main/ . That a calibration cannot survive rotation is my inference, not a source statement.

### WebAssembly and WebGPU

- WebGPU: Chrome on Android from version 121, only on Android 12 or later with Qualcomm or ARM GPUs; Safari on iOS from iOS 26 (September 2025); Firefox on Android not yet. https://web.dev/blog/webgpu-supported-major-browsers , https://webkit.org/blog/17333/webkit-features-in-safari-26-0/ , https://github.com/mdn/browser-compat-data/blob/main/api/GPU.json . Phones on older iOS or on Android GPUs outside that list have no WebGPU, so a phone build needs a WebAssembly or WebGL fallback.
- WebAssembly SIMD: Chrome 91 and Safari 16.4 (compat data mirrors these to Android and iOS). WebAssembly threads: Chrome Android 88, Safari 15.2. Threads need `SharedArrayBuffer`, which requires a secure context and cross-origin isolation, which a host page must set up with response headers; that is a cost for a module that drops into someone else's page. https://github.com/mdn/browser-compat-data/blob/main/webassembly/fixed-width-SIMD.json , https://github.com/mdn/browser-compat-data/blob/main/webassembly/threads-and-atomics.json , https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer
- MediaPipe Face Landmarker runs on the web through `@mediapipe/tasks-vision` with a GPU delegate in its examples. Its bundle holds BlazeFace short-range (128 x 128 input), a 478-landmark model (256 x 256 input) and a 52-score blendshape model, all float16. The page gives no latency and no file sizes. https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker

### Realistic in-browser performance on mid-range phones

I did not find a primary source that measures in-browser gaze or face-landmark models on mid-range phones. What exists:

- WebEyeTrack's abstract reports 2.4 ms on an iPhone 14 (a recent high-end phone); its mid-range and Android numbers are in supplementary material I could not read, and the 0.88 ms in its table was measured on a desktop Intel CPU outside a browser. https://arxiv.org/abs/2508.19544 , https://arxiv.org/html/2508.19544v1
- MobileEYE converted to TensorFlow Lite averaged 426 ms per frame on a Samsung S22; the paper cites this number from the authors' earlier work, and it is native TFLite, not a browser. https://arxiv.org/html/2506.11932v3
- EMC-Gaze, a landmark-only model of 944 K parameters, ran at 12.6 ms per sample in Chromium 145 with ONNX Runtime Web on a desktop; it says nothing about phones. https://arxiv.org/abs/2603.12388

So the claim "a small model runs in real time in a phone browser" is supported at the top of the market and **(unverified)** for mid-range Android. This needs a spike on a real mid-range phone. Thermal throttling and battery drain over a session are also **(unverified)**.

## 4. Does following a moving calibration target work on a phone screen?

**Evidence that it works.**

- Apple's Eye Tracking on iPhone calibrates by having the visitor follow a dot that appears in different places around the screen, every time the feature is turned on, with the phone on a stable surface about 45 cm away. https://support.apple.com/en-ie/guide/iphone/iph66057d0f6/ios . That is native software with Apple's own pipeline; it shows the interaction is acceptable on a phone screen, not that a web page can reach the same accuracy.
- Google's phone study calibrated with a dot that moved slowly in a zig-zag for 60 s, and personalised with about 100 frames from across the screen, reaching 0.46 cm. https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382
- Pursuit calibration (Pfeuffer et al., UIST 2013) is the founding paper for calibrating on a moving target; it uses smooth pursuit and detects when the eyes follow the target by correlating the two paths. https://www.unibw.de/usable-security-and-privacy/publikationen/pdf/pfeuffer2013uist.pdf/@@download/file/pfeuffer2013uist.pdf

**What small eye rotation does.** The whole phone screen spans 10.3 x 22.1 degrees at 36.2 cm (section 1), so the eyes rotate through about 10 degrees horizontally in portrait. A small angle means a small iris shift in the camera image, so noise matters more. Evidence for this: Brousseau et al. state that calibration is less reliable on small screens because targets are closer together in angle. https://pmc.ncbi.nlm.nih.gov/articles/PMC6835552 . Google lists distant phones (small eye in the image) as a failure case. https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382 . I could not find a study that varies screen size and measures calibration accuracy directly, so how much worse it gets is **(unverified)**.

**Speed and time (the sharper problem).**

- Smooth pursuit is limited to about 30 degrees per second; faster targets force catch-up saccades, and very slow targets are hard to detect by correlation. Pfeuffer et al. state the 30 degrees per second limit (citing another source) and Drewes et al. report that targets below 4 degrees per second are hard to detect by correlation. https://www.unibw.de/usable-security-and-privacy/publikationen/pdf/pfeuffer2013uist.pdf/@@download/file/pfeuffer2013uist.pdf , https://www.medien.ifi.lmu.de/pubdb/publications/pub/drewes2018mum/drewes2018mum.pdf (Drewes et al., MUM 2018; I took the 4 degrees per second figure from the figure 1 caption in the PDF text, where the degree sign did not extract, so the unit is my reading of it). Pursuit starts after a latency of about 100 ms. https://pmc.ncbi.nlm.nih.gov/articles/PMC2277072
- In Pfeuffer's accuracy test (15 participants, Tobii X300 at 60 Hz, a target running round the screen border), calibrations of 10 seconds or more gave under 1 degree; the 5 second calibration, at 23.3 degrees per second, was "less feasible", with error 2.15 times larger than at 10 seconds. A border path gave the best results in their pilot, and accuracy could not be computed until about 40% of the path had been covered, because both screen axes must be sampled. Same source as above.
- On a phone (my arithmetic), the border of a portrait screen at 36.2 cm is about 2 x (10.3 + 22.1) = 65 degrees of path, against about 94 degrees for the 14-inch laptop at 60 cm. Keeping the target at Pfeuffer's workable 11.6 degrees per second would take about 5.6 seconds on the phone and about 8 seconds on the laptop; a 2 second sweep means about 32 degrees per second on the phone and about 47 on the laptop, both at or above the pursuit limit. So the small screen helps a little (shorter path), but a 2 second calibration time looks out of reach on both devices, and nothing I found shows a published calibration under 2 seconds on a phone. Issue #4 reached the same conclusion for laptops.
- Phones add one more problem: the visitor holds the device. Google found hand-held accuracy (0.50 cm) close to a stand (0.42 cm) in its lab study, so hand-held is not fatal, but head and phone motion between calibration and use is **drift**, and GazeSwipe found one participant's uncalibrated error stayed around 4 cm over a session. https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382 , https://arxiv.org/pdf/2503.21094

## What this means for the map (my estimate)

- Carries over: the calibration idea (a moving calibration target followed by the eyes), the camera flow, the pointer fallback, the debug overlay.
- Needs its own decisions: orientation-aware gaze regions (rebuild and recalibrate on rotation), a coarser grid on the narrow axis or fewer regions on phones, a distance prompt (the 25 to 45 cm range changes the geometry by a factor of nearly two), a per-visitor fit that accepts more than 2 seconds of calibration on phones, and a WebGPU-or-fallback runtime choice.
- Needs a spike before it is believed: in-browser latency on a mid-range Android phone, and the share of correct gaze regions on a phone after a short calibration. Both are **(unverified)** today.

## Not verified

- Android phone screen dimensions (used only a recent iPhone).
- Viewing distance used in the GazeCapture, MobileEYE and WebEyeTrack evaluations (I assumed 36.2 cm when converting centimetres to degrees).
- Absolute calibrated error in GazeSwipe; COMETIC's figures (summary only).
- Whether iOS Safari remembers the camera permission across page loads; behaviour in home-screen web apps and in-app browsers.
- Any user-gesture rule for `getUserMedia` beyond what MDN, the first half of the W3C spec and WebKit's WebRTC post state (none).
- In-browser model latency, thermal and battery behaviour on mid-range phones.
- How much worse calibration gets as screen size shrinks (no direct study found).
- Apple Eye Tracking accuracy (not published on the page I read), and which phones support it.

## Sources

- GazeCapture / iTracker (Krafka et al., 2016): https://arxiv.org/abs/1606.05814
- Google smartphone eye tracking (Valliappan et al., 2020): https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382
- Google on-device few-shot personalisation (2019): https://research.google/pubs/on-device-few-shot-personalization-for-real-time-gaze-estimation/
- WebEyeTrack (2025): https://arxiv.org/abs/2508.19544 and https://arxiv.org/html/2508.19544v1
- MobileEYE (2025): https://arxiv.org/html/2506.11932v3
- GazeSwipe (CHI 2025): https://arxiv.org/pdf/2503.21094
- COMETIC (CHI 2025): https://pi.cs.tsinghua.edu.cn/wp-content/uploads/2025/06/3706598.3713936.pdf
- Brousseau et al., model-based gaze on mobile devices (2018): https://pmc.ncbi.nlm.nih.gov/articles/PMC6835552
- Chiasm webcam validation (2026): https://arxiv.org/abs/2611.04946
- EMC-Gaze (2026): https://arxiv.org/abs/2603.12388
- WebGazer (2016): https://jeffhuang.com/papers/WebGazer_IJCAI16.pdf
- Pursuit calibration (Pfeuffer et al., 2013): https://www.unibw.de/usable-security-and-privacy/publikationen/pdf/pfeuffer2013uist.pdf/@@download/file/pfeuffer2013uist.pdf
- Smooth pursuit target speeds (Drewes et al., MUM 2018): https://www.medien.ifi.lmu.de/pubdb/publications/pub/drewes2018mum/drewes2018mum.pdf
- Pursuit latency (Orban de Xivry and Lefevre, 2007): https://pmc.ncbi.nlm.nih.gov/articles/PMC2277072
- Apple Eye Tracking on iPhone: https://support.apple.com/en-ie/guide/iphone/iph66057d0f6/ios
- Phone viewing distance (Bababekova et al., 2011): https://pubmed.ncbi.nlm.nih.gov/21499163/
- iPhone 15 specs: https://support.apple.com/en-us/111831
- MacBook Pro 14-inch specs: https://support.apple.com/en-us/111340
- OSHA monitor guidance: https://www.osha.gov/etools/computer-workstations/components/monitors
- getUserMedia (MDN): https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia
- W3C Media Capture and Streams: https://w3c.github.io/mediacapture-main/
- WebKit, a closer look into WebRTC: https://webkit.org/blog/7763/a-closer-look-into-webrtc/
- WebKit, new video policies for iOS: https://webkit.org/blog/6784/new-video-policies-for-ios/
- Apple, delivering video content for Safari: https://developer.apple.com/documentation/webkit/delivering-video-content-for-safari
- WebKit, MediaRecorder post (WKWebView getUserMedia): https://webkit.org/blog/11353/mediarecorder-api/
- screen.orientation and lock (MDN and compat data): https://developer.mozilla.org/en-US/docs/Web/API/Screen/orientation , https://developer.mozilla.org/en-US/docs/Web/API/ScreenOrientation/lock , https://github.com/mdn/browser-compat-data/blob/main/api/ScreenOrientation.json
- WebGPU support: https://web.dev/blog/webgpu-supported-major-browsers , https://webkit.org/blog/17333/webkit-features-in-safari-26-0/ , https://github.com/mdn/browser-compat-data/blob/main/api/GPU.json
- WebAssembly SIMD and threads (compat data): https://github.com/mdn/browser-compat-data/blob/main/webassembly/fixed-width-SIMD.json , https://github.com/mdn/browser-compat-data/blob/main/webassembly/threads-and-atomics.json
- SharedArrayBuffer requirements (MDN): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer
- MediaPipe Face Landmarker: https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker
