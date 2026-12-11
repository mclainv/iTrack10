# In-browser face and iris landmark models and runtimes

Research for issue #3. Retrieved 2026-12-10. Every number below has a source link. Where a number is a vendor benchmark, a community report, or my own arithmetic on a downloaded file, it says so. Section "Not verified" lists what I could not confirm.

## Answer

### Comparison

Sizes are for the current npm release on 2026-12-10. "Raw" is the file as stored; "br" is Brotli-compressed, which is what a CDN or a well-configured server sends. I measured the files myself after `npm pack`; the "br" figures marked (CDN) are the `Content-Length` jsDelivr actually returned with `Accept-Encoding: br`.

| Candidate | What it gives you | Runtime download (WASM, br) | Model download | Licence | iOS Safari | Off main thread | Published per-frame latency |
|---|---|---|---|---|---|---|---|
| MediaPipe Face Landmarker (`@mediapipe/tasks-vision` 1.3.0) | 478 3D landmarks including 10 iris points, 52 blendshapes, 4x4 head pose matrix | 14.9 MB raw, 3.4 MB br (CDN), plus 337 KB JS and a 156 KB bundle | `face_landmarker.task`, 3.76 MB (does not compress further) | Apache-2.0 (package, model card) | Works for other MediaPipe tasks on iPhone Safari 26.5 (not tested for Face Landmarker by Google); WASM CPU path, WebGL GPU path | Yes, with caveats; module-worker bug was closed in 0.10.35 | None from Google for the web. Community: 8.2 ms CPU / 5.0 ms GPU on an M4 Max; 67.5 ms CPU / 133.6 ms GPU (p50, whole pipeline) on a Redmi Note 11S |
| LiteRT.js (`@litertjs/core` 2.6.0) running the three `.tflite` files from the bundle | Same model outputs, but you write the pipeline (crop, decode landmarks) yourself | 11.1 MB raw, 2.5 MB br (CDN) for the default build; 10.9 MB "compat" build is what loads on browsers without relaxed SIMD, which includes all iOS Safari today | Detector 0.23 MB + landmarks 2.55 MB (+ blendshapes 0.96 MB, optional) | Apache-2.0 | WASM only in practice (see Safari WebGPU note); compat build, speed unknown | A community project runs it in a worker | Google: "up to 3x" faster than other web runtimes on an M4 MacBook Pro (vendor, no absolute numbers). Community: a custom LiteRT pipeline hit 49.5 to 57 ms p50 on the Redmi Note 11S, against 67.5 ms for MediaPipe CPU |
| ONNX Runtime Web (`onnxruntime-web` 1.31.1) | Runs any ONNX model; no first-party face model | WASM-only entry: 14.8 MB raw, 2.4 MB br (my measurement); WebGPU entry: about 28.7 MB raw (asyncify) or 29.5 MB raw (default `jsep` build, 3.97 MB br) | You supply and convert one; none published by Microsoft | MIT | WASM works; WebGPU needs iOS 26 | `env.wasm.proxy` worker, but it "cannot work with WebGPU EP" | None for face models. Vendor: WebGPU 19x faster than WASM on a Segment Anything encoder (RTX 3060 laptop) |
| TF.js `face-landmarks-detection` | Same 478-point MediaPipe FaceMesh, via TF.js or the legacy MediaPipe solution | Needs TF.js backends; not measured | Not measured | Apache-2.0 | Not verified | Not verified | None found. Last npm release 2024-10-10 |
| `@vladmandic/human` | Face, iris, gaze, emotion and more, built on TF.js | 43.7 MB unpacked package; download not measured | Many models | MIT | Listed as "secondary platform: Firefox, Safari" | Yes, documented | None found. Last npm release 2025-08-26 |
| WebGazer.js | Ready-made webcam gaze to screen mapping | Not measured | Not measured | GPL-3.0; LGPL option only for companies valued under $1M | Safari listed as supported | Not verified | None found |

Not worth a spike: Jeeliz Glance Tracker (Apache-2.0, 150 KB, but only says "looking at the screen or not", last push 2022) and ETH-XGaze (no licence in the repo).

### Recommendation

Use MediaPipe Face Landmarker for the throwaway spike.

- It is the only candidate that is published, maintained (a release on 2026-12-03, nightly builds daily), Apache-2.0 licensed, and gives eye and iris landmarks plus a head pose matrix with no model conversion. Everything the later issues need (iris position, eye corners, head pose) is in its output.
- Set `outputFaceBlendshapes: false`, keep `numFaces: 1`, use `runningMode: "VIDEO"` with `requestAnimationFrame`.
- Try `delegate: "CPU"` first on phones. The one real phone measurement I found shows GPU about twice as slow as CPU (133.6 vs 67.5 ms p50). On an M4 Max the GPU was faster back to back but no faster at camera speed. Measure both on the target devices.
- Self-host the WASM and the `.task` file from the Next.js `public/` folder under a versioned path with a long cache lifetime (see "Next.js").
- Expect a first visit of about 7 MB (3.4 MB WASM + 3.76 MB model, plus JS). That cannot meet "under 2 seconds" on a slow connection. The 2-second target is only reachable on repeat visits from cache, or by overlapping the download with the page showing something else. Note that the real cost is the download, not the model compute.
- If download size becomes the blocker, the next step is LiteRT.js with the detector and landmark `.tflite` files extracted from the bundle: it drops the blendshape model (about 1 MB) and the WASM is smaller (2.5 MB vs 3.4 MB br). The price is writing the crop and decode pipeline. A community project reports doing this and getting faster frames on a mid-range phone.
- Do not use ONNX Runtime Web for the spike: no first-party face model, WASM runtime is the same size as MediaPipe's, and you would have to convert models first.
- Do not use WebGazer for a product: GPL-3.0 is a licensing problem for a module meant to be embedded in other sites.

## What the earlier note got right and wrong

From `TODO.md` on `claude/todo-browser-model-notes`. Each claim checked against a primary source.

| Claim in the note | Result |
|---|---|
| ORT Web CPU path is the native ORT CPU engine compiled to WebAssembly via Emscripten | Confirmed by the ORT Web build docs (https://onnxruntime.ai/docs/build/web.html) and the deploy docs (https://onnxruntime.ai/docs/tutorials/web/deploy.html) |
| WebGPU support launched officially in ORT 1.17, announced February 2024 | Confirmed: https://opensource.microsoft.com/blog/2024/02/29/onnx-runtime-web-unleashes-generative-ai-in-the-browser-using-webgpu/ |
| `executionProviders: ['webgpu', 'wasm']` | The syntax is right, but you must import the WebGPU build (`onnxruntime-web/webgpu`) for it to work (https://onnxruntime.ai/docs/tutorials/web/ep-webgpu.html). The note omits that |
| "WASM with SIMD works in every major browser" | Not re-checked for fixed-width SIMD. Relaxed SIMD, which LiteRT.js prefers, is not supported in any Safari or iOS Safari version (https://caniuse.com/wf-wasm-simd-relaxed) |
| LiteRT.js announced 2026-07-09 | Confirmed: https://developers.googleblog.com/en/litertjs-googles-high-performance-web-ai-inference/ |
| Google benchmark on a 2024 M4 MacBook Pro, up to 3x other web runtimes, vendor number | Confirmed, and it is thinner than the note suggests: the other runtimes are not named, the models are not named, and there are no absolute latencies (same blog post) |
| Backends: XNNPACK on CPU through WASM, ML Drift on GPU through WebGPU, WebNN experimental | XNNPACK and WebNN confirmed (https://developers.google.com/edge/litert/web, the blog post). "ML Drift" does not appear in the docs I read or in the npm package. Unverified |
| `npm install @litertjs/core`; accelerator can be `'webnn'`, `'webgpu'`, `'wasm'` or a list | Package and the three names confirmed (package README, https://www.npmjs.com/package/@litertjs/core). The README and type definitions show one accelerator string per call, not a list. The note's "list" is unverified. Unsupported ops fall back to CPU (https://developers.google.com/edge/litert/web) |
| WebGPU support: Chrome and Edge 113+, Safari 17.4+, Firefox 121+ partial | The LiteRT get-started page does say this (https://developers.google.com/edge/litert/web/get_started). It conflicts with web.dev, which says Safari on iOS ships WebGPU in iOS 26 and Firefox from 141 on Windows (https://web.dev/blog/webgpu-supported-major-browsers). Trust web.dev; the LiteRT table looks stale |
| Plain WASM is often better than WebGPU for a tiny model (marked as the author's own reasoning) | Supported in direction: ORT docs say "for lightweight models where binary size matters, the default WebAssembly EP is recommended" (https://onnxruntime.ai/docs/tutorials/web/ep-webgpu.html), and the only phone measurement found has GPU about 2x slower than CPU for this exact model (see Latency) |
| The runtime WASM file is probably bigger than the model | Confirmed with real files: 14.9 MB raw WASM against a 3.76 MB model (MediaPipe); after Brotli the two are close (3.4 MB vs 3.76 MB) |
| Run in a Web Worker | ORT Web has a proxy worker flag but not with WebGPU; LiteRT docs do not mention workers; MediaPipe's docs do not mention workers (see Workers) |
| Service worker caching, warm-up pass, fixed input shapes, int8 | Advice, not checked against sources. Not covered by this ticket |
| Hugging Face `@huggingface/kernels`, Arm blog post | Not read. Not relevant to face landmarks |

The note's 250k-parameter U-Net sizing (about 1 MB float32, about 250 KB int8) is plain arithmetic and holds. It describes a different model from anything in this ticket.

## Models

### MediaPipe Face Landmarker bundle

- One file, `face_landmarker.task`, 3,758,596 bytes, float16. I downloaded it from Google's storage bucket and the byte count matches the Hugging Face model card. https://huggingface.co/litert-community/MediaPipe-FaceLandmarker and https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
- It is a zip of three networks plus metadata (sizes from the model card, which match what I unzipped): `face_detector.tflite` 229,746 B (BlazeFace short range, input 128x128), `face_landmarks_detector.tflite` 2,553,590 B (FaceMesh V2, input 256x256), `face_blendshapes.tflite` 955,312 B (input 1x146x2), and `geometry_pipeline_metadata_landmarks.binarypb` 19,376 B. https://huggingface.co/litert-community/MediaPipe-FaceLandmarker and https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker
- Outputs: 478 3D landmarks (the model card says these include 10 iris landmarks), 52 blendshape scores, optional 4x4 facial transformation matrix. https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker/web_js and the model card above.
- The bundle does not compress: gzip gives 3.33 MB and Brotli 3.15 MB (my measurement), so plan for about 3.8 MB on the wire.
- Licence: Apache-2.0, stated in the Hugging Face card and in Google's Face Mesh V2 model card PDF. Apache-2.0 allows commercial use. https://huggingface.co/litert-community/MediaPipe-FaceLandmarker
- Limits from Google's Face Mesh V2 model card: designed for front-facing phone "selfie" video; not suitable for faces turned away more than 80 degrees, tilted more than 8 degrees from vertical, less than 50% visible, or too far from the camera; degrades with poor light, noise and motion. Its stated main use is AR entertainment. The card's stated accuracy (2.62% mean error, normalised by the distance between the eyes, on selfie images) is for landmark position, not gaze. The Hugging Face card also lists "any form of surveillance or identity recognition" as out of scope. https://huggingface.co/litert-community/MediaPipe-FaceLandmarker (card PDF: https://huggingface.co/litert-community/MediaPipe-FaceLandmarker/resolve/main/Model%20Card%20MediaPipe%20Face%20Mesh%20V2.pdf)
- The model gives landmarks, not gaze. Gaze regions need a mapping from iris and head features to screen position, which is the calibration step.

### Other models and libraries

- **TF.js `face-landmarks-detection`**: wraps the same MediaPipe FaceMesh, 478 keypoints, with either a `tfjs` or a legacy `mediapipe` runtime. Apache-2.0. Last npm release 2024-10-10. https://github.com/tensorflow/tfjs-models/tree/master/face-landmarks-detection and https://www.npmjs.com/package/@tensorflow-models/face-landmarks-detection
- **`@mediapipe/face_mesh`** (legacy solution package): npm shows version 0.4.1633559619 with an October 2026 modified date, Apache-2.0, 17 MB unpacked. It is the older API. No reason to choose it over Tasks. https://www.npmjs.com/package/@mediapipe/face_mesh
- **`@vladmandic/human`**: MIT, built on TF.js, lists iris analysis and gaze tracking, WebGPU/WebGL/WASM backends, worker support. 43.7 MB unpacked. Last npm release 2025-08-26. https://github.com/vladmandic/human
- **WebGazer.js**: complete gaze-to-screen system that trains its mapping from user interaction. README says "Licensed under GPLv3. Companies have the option to license WebGazer.js under LGPLv3 while their valuation is under $1,000,000." https://github.com/brownhci/WebGazer
- **Jeeliz Glance Tracker**: Apache-2.0, "only 150KB gzipped", detects only whether the user looks at the screen. Last push 2022-09-09. Too coarse for nine regions. https://github.com/jeeliz/jeelizGlanceTracker
- **L2CS-Net** (a gaze-direction research model): MIT, PyTorch, last push 2024-02-02, no browser build found. https://github.com/Ahmednull/L2CS-Net
- **ETH-XGaze** (research code): GitHub reports no licence file. Treat as unusable until the dataset and weights terms are read. https://github.com/xucong-zhang/ETH-XGaze

## Runtimes

### MediaPipe Tasks for web (`@mediapipe/tasks-vision` 1.3.0)

- Version 1.3.0 is the `latest` tag, published 2026-12-03; nightly pre-releases publish daily. The version scheme moved from 0.10.x to 1.x during 2026. Apache-2.0. https://www.npmjs.com/package/@mediapipe/tasks-vision
- npm package contents (my `npm pack`): `vision_bundle.mjs` 155,808 B; `wasm/vision_wasm_internal.js` 336,957 B; `wasm/vision_wasm_internal.wasm` 14,936,533 B. There is a second pair, `vision_wasm_module_internal.*`, of nearly the same size. https://www.npmjs.com/package/@mediapipe/tasks-vision
- Compressed: jsDelivr served the 1.3.0 `.wasm` at 3,403,398 B with `Content-Encoding: br` (my request). My own Brotli level 11 gives 2.92 MB and gzip -9 gives 4.25 MB. For comparison, jsDelivr served 0.10.21's WASM at 2,037,207 B in Brotli, so the runtime has grown. https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@1.3.0/wasm/vision_wasm_internal.wasm
- Setup in Google's docs: `FilesetResolver.forVisionTasks("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@latest/wasm")`, then `FaceLandmarker.createFromOptions(vision, { baseOptions: { modelAssetPath, delegate: "GPU" }, runningMode, numFaces, outputFaceBlendshapes })`. https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker/web_js
- The type definitions say `delegate?: "CPU" | "GPU"`, so a CPU delegate exists even though the web guide's examples only show GPU. https://www.npmjs.com/package/@mediapipe/tasks-vision (`vision.d.ts`)
- Web tasks run synchronously; Google recommends `VIDEO` mode with `requestAnimationFrame`. Temporal smoothing applies only with `numFaces` of 1. https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker/web_js
- A reporter saw the console print "Created TensorFlow Lite XNNPACK delegate for CPU" even when `delegate: "GPU"` was requested, so check which delegate actually ran before comparing numbers. https://github.com/google/mediapipe/issues/4711 (I read this only as a search-result summary; unverified in detail.)
- Start-up: a 2023 issue (version 0.10.3) reported `createFromOptions` taking 18 to 30 seconds on Firefox/Windows against under 1 second on Chrome. The issue is closed; I did not check whether it still happens. https://github.com/google-ai-edge/mediapipe/issues/4679
- iOS Safari: Google's web docs give no browser list. A maintainer re-tested an ImageSegmenter on an iPhone 12 with Safari 26.5 and `@mediapipe/tasks-vision@1.2.3`, GPU delegate, and it worked correctly; an older release (0.10.22-rc) returned wrong category indices on the same device. https://github.com/google-ai-edge/mediapipe/issues/6142 This is a different task from Face Landmarker, so it is evidence the web runtime and GPU delegate run on iOS, not proof for this model.

### LiteRT.js (`@litertjs/core` 2.6.0)

- npm: 2.6.0, 2026-10-22, Apache-2.0. Announced 2026-07-09. https://www.npmjs.com/package/@litertjs/core and https://developers.googleblog.com/en/litertjs-googles-high-performance-web-ai-inference/
- Files in the package (my `npm pack`): four WASM builds. `litert_wasm_internal.wasm` 11,131,135 B (default), `litert_wasm_compat_internal.wasm` 10,948,854 B, `litert_wasm_threaded_internal.wasm` 11,160,133 B, `litert_wasm_jspi_internal.wasm` 12,561,552 B, each with a 270 to 320 KB JS loader. The JS bundle `dist/index.js` is 100,117 B.
- Compressed: jsDelivr served the default WASM at 2,465,099 B with `Content-Encoding: br` (my request). https://cdn.jsdelivr.net/npm/@litertjs/core@2.6.0/wasm/litert_wasm_internal.wasm
- Which build loads, from `dist/index.js` in the package: if relaxed SIMD is supported, the default build, or the threaded build when `{threads: true}`, or the JSPI build when `{jspi: true}`; otherwise the "compat" build. The `threads` option throws if relaxed SIMD is missing, and `threads` and `jspi` cannot be combined. Relaxed SIMD is supported by Chrome 114+ and Firefox 146+ and by no Safari or iOS Safari version. https://caniuse.com/wf-wasm-simd-relaxed So on iPhones the compat build runs. I found no published timing for that build. The threaded feature check posts a `SharedArrayBuffer` through a `MessageChannel`, which needs cross-origin isolation (code inspection, not a documented statement).
- The README says the WASM files must be served statically from your server or loaded from `https://cdn.jsdelivr.net/npm/@litertjs/core/wasm/`. https://www.npmjs.com/package/@litertjs/core
- Backends: XNNPACK on WASM for CPU, WebGPU, and WebNN. WebNN is "experimental in Chrome and Edge" and "has not yet been made generally available by any browser". JSPI is required for WebNN and for splitting a model between WebGPU and WASM; without JSPI, a model with any WebGPU-unsupported op falls back to WASM entirely. https://developers.google.com/edge/litert/web/get_started and the README above.
- Models must be `.tflite`; the docs describe converting PyTorch with a LiteRT converter. https://developers.google.com/edge/litert/web
- Vendor benchmark, from Google's blog: a 2024 M4 MacBook Pro, "up to 3x" faster than other web runtimes on CPU and GPU for classic vision and audio models, and 5 to 60x GPU or NPU over its own CPU path. The post names neither the competing runtimes nor the models, and gives no absolute latency or fps. https://developers.googleblog.com/en/litertjs-googles-high-performance-web-ai-inference/
- Workers and cross-origin isolation are not mentioned in Google's LiteRT.js docs. A community project does run LiteRT.js in a worker, single-threaded (see Latency).

### ONNX Runtime Web (`onnxruntime-web` 1.31.1)

- npm: 1.31.1, 2026-11-12, MIT. https://www.npmjs.com/package/onnxruntime-web
- Which file each entry point loads (read from the built files in the package): `onnxruntime-web/wasm` loads `ort-wasm-simd-threaded.wasm` (14,848,852 B raw; 2.39 MB with my Brotli level 11, 3.80 MB gzip); the default `onnxruntime-web` import loads the `jsep` build (29,520,971 B raw, 3.97 MB Brotli); `onnxruntime-web/webgpu` loads the asyncify build (28,747,738 B raw); `onnxruntime-web/jspi` loads a 17,920,659 B JSPI build. The `.mjs` loaders are 25 to 53 KB.
- The deploy docs list which `.wasm` goes with which backend and say to serve only the files you need: https://onnxruntime.ai/docs/tutorials/web/deploy.html. They give no sizes.
- A custom minimal build is the only route to a much smaller runtime. ORT Web supports `--minimal_build` with models converted to ORT format, "smaller artifacts". The docs give no size figures and the custom-build page's web section says "coming soon". https://onnxruntime.ai/docs/build/web.html and https://onnxruntime.ai/docs/build/custom.html. I could not find a size figure for a face-model-only build.
- WebGPU: official from 1.17 (February 2024). The WebGPU page's browser notes are stale (Safari "Technology Preview" only); web.dev says Safari on iOS has it from iOS 26. https://onnxruntime.ai/docs/tutorials/web/ep-webgpu.html and https://web.dev/blog/webgpu-supported-major-browsers
- Threads: multi-threaded WASM only runs when the page is cross-origin isolated; default thread count is half of `hardwareConcurrency` or 4, whichever is smaller; set `env.wasm.numThreads = 1` to force single-threaded. https://onnxruntime.ai/docs/tutorials/web/env-flags-and-session-options.html
- Vendor benchmark: WebGPU speeds a Segment Anything encoder 19x and decoder 3.8x over WASM on a laptop with an RTX 3060 and Core i9. This is a large model; the post says nothing about face landmarks. https://opensource.microsoft.com/blog/2024/02/29/onnx-runtime-web-unleashes-generative-ai-in-the-browser-using-webgpu/
- There is no first-party ONNX build of the MediaPipe face models that I could confirm, so using ORT Web means converting the `.tflite` files yourself. Unverified how well that converts.

### Browser support for the compute backends

- WebGPU: Chrome and Edge 113+ on desktop; Chrome 121+ on Android 12+ with Qualcomm or ARM GPUs; Firefox 141+ on Windows and 145+ on ARM Macs on macOS 26; Safari on iOS 26 and iPadOS 26. Linux, Android Firefox and Intel Macs were still "in progress" on 2025-11-25. https://web.dev/blog/webgpu-supported-major-browsers
- WebAssembly relaxed SIMD: Chrome 114+, Firefox 146+, no Safari or iOS Safari release. https://caniuse.com/wf-wasm-simd-relaxed
- OffscreenCanvas is available in Web Workers and widely available since March 2023, "with varying levels of support" for some parts. https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas MediaPipe's own type definitions require a task using the GPU delegate in a worker to be created with an `OffscreenCanvas` that has WebGL2. https://www.npmjs.com/package/@mediapipe/tasks-vision (`vision.d.ts`)

## Latency

No vendor publishes a per-frame figure for a face landmarker running in a browser. Everything below is either a different component, a different device class, or a third-party report. Treat it as a rough range, not a spec.

| Source | Device and browser | What was timed | Result | Who measured |
|---|---|---|---|---|
| Hugging Face card citing Google's Face Detector docs | Pixel 6, native | BlazeFace short-range detector only | 2.94 ms CPU, 7.41 ms GPU | Google, quoted second-hand (https://huggingface.co/litert-community/MediaPipe-FaceLandmarker); the card itself says Google's Face Landmarker docs publish no latency table |
| Flutter plugin PR, one-page web benchmark, `tasks-vision` 1.0.1 | Apple M4 Max, browser not stated | FaceLandmarker | Back to back: GPU 5.0 ms, CPU 8.2 ms. At camera cadence: GPU 9.8 to 12 ms, CPU 9.3 to 12 ms | Community, self-reported (https://github.com/hugocornellier/mediapipe_flutter/pull/13) |
| Issue #83 in `open-ar-filter/ouaf`, dated 2026-11-21 | Redmi Note 11S (Helio G96, Mali-G57), Chrome 157, 720x1280 front camera, by hand | Whole pipeline, p50 / p95 | MediaPipe GPU 133.6 / 157.7 ms (7.1 Hz); MediaPipe CPU 67.5 / 80.1 ms (11.5 Hz) | Community, one developer (https://github.com/open-ar-filter/ouaf/issues/83) |
| Same issue | Same phone | Custom LiteRT.js pipeline in a worker | WASM x4 threads, canvas crop: 85 to 93 ms; WebGPU: 142.7 / 249.9 ms with 67% of frames dropped; x4 with crop on GPU: 57.4 / 66.5 ms; x1 thread, GPU crop, no blendshapes: 49.5 / 66.9 ms | Same |
| Same issue | Same phone, the author's later note | Decision | "Both GPU paths are 2x slower than CPU on this phone"; the canvas crop was about half the pipeline cost; threads were lost in the worker on both phones, "so cross-origin isolation is not needed"; run-to-run variance was large | Same |

Takeaways. On a recent laptop the model itself costs about 5 to 12 ms per frame, which is no problem for a 30 fps camera. On a mid-range phone the whole pipeline is 50 to 135 ms depending on delegate, which is 7 to 20 fps. The WebGPU or WebGL delegate was not a win on that phone. I found no iPhone browser numbers for any candidate. The same issue defers iPhone testing to its #95, so it has none either.

Nothing I found measures start-up (download, WASM compile, model load, first frame) in a form that could be compared across runtimes. The only start-up figure is the 2023 Firefox complaint above. The spike should measure it.

## Running off the main thread

- MediaPipe: Google's web guide does not mention workers, and says web tasks "run synchronously" (https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker/web_js). A GitHub issue titled "Problem when using mediapipes from inside a worker loaded as a module" (#5257) is closed (2026-04-27) with a maintainer comment that "You should be able to use 0.10.35 without any polyfills or hacks now" (https://github.com/google-ai-edge/mediapipe/issues/5257). I have not run it. Passing frames needs `ImageBitmap` or `OffscreenCanvas`; the type definitions say a task that handles `ImageBitmap` must be created with an `OffscreenCanvas`.
- ONNX Runtime Web: `env.wasm.proxy = true` moves computation to a worker, off by default; "cannot work with WebGPU EP" and cannot work under a restrictive Content Security Policy. You can also run the whole session inside your own worker. https://onnxruntime.ai/docs/tutorials/web/env-flags-and-session-options.html
- LiteRT.js: not documented by Google; used in a worker by the community project above.
- Human: documents worker execution and a multithread demo. https://github.com/vladmandic/human

## Next.js 16 constraints

- **Client-only loading.** `next/dynamic` with `ssr: false` works only inside a Client Component (`'use client'`); in a Server Component it is an error. For libraries that touch `window`, either do that or call `import()` from an effect or event handler. https://nextjs.org/docs/app/guides/lazy-loading (page last updated 2026-12-04). I did not test whether importing `@mediapipe/tasks-vision` at module top level breaks server rendering; its bundle starts with `"undefined"!=typeof self?self:{}`, which suggests it tolerates a server environment, but that is unverified. Use dynamic `import()` inside an effect to be safe. Do the camera access in the browser too.
- **Where the WASM and model are served from.** Two choices. (a) Google's documented CDN URL on jsDelivr: zero hosting, versioned URLs are served with `Cache-Control: public, max-age=31536000, immutable` (my request), and the host site then depends on a third party and sends visitors' IPs to it. (b) Self-host in `public/`. Files in `public/` are served from the site root; Next sets `Cache-Control: public, max-age=0` on them by default, so a 15 MB WASM file would be revalidated on every load unless you override it. https://nextjs.org/docs/app/api-reference/file-conventions/public-folder `headers()` in `next.config` applies before the filesystem, "which includes pages and `/public` files", so you can set a long `Cache-Control` for a versioned path like `/vendor/mediapipe-1.3.0/*`. https://nextjs.org/docs/app/api-reference/config/next-config-js/headers The immutable-cache override restriction applies only to hashed build assets, not to `public/`.
- **Workers under Turbopack.** Next 16 docs say Turbopack treats `new URL('./file', import.meta.url)` as a project file and, for `new Worker(new URL(...))`, bundles the worker script. A `turbopackIgnore` comment leaves the expression alone. https://nextjs.org/docs/app/guides/lazy-loading This matters because MediaPipe and ORT load their own WASM loader scripts by URL; point those at the `public/` copies rather than letting the bundler rewrite them. How ORT's `.mjs` worker files behave under Turbopack: not tested here.
- **Cross-origin isolation.** Only needed for multi-threaded WASM in ORT Web and for LiteRT.js's `threads` option. It requires COOP and COEP response headers, which `headers()` can set. Those headers can break third-party embeds on the same page, and the host site's existing embeds are unknown to me. The recommended MediaPipe path does not need it as far as I can tell (not documented either way; the loader JS mentions `SharedArrayBuffer` five times, which I did not trace).
- **MIME type.** Streaming WASM compilation expects `application/wasm`. I did not test what Next serves for `.wasm` files in `public/`. Check in the spike.
- **Version pinning.** ORT says the JS bundle and the WASM must come from the same build (https://onnxruntime.ai/docs/tutorials/web/env-flags-and-session-options.html). The same logic applies to MediaPipe and LiteRT.js, so copy the WASM from the exact installed package version rather than `@latest`.

## Not verified

- Face Landmarker timing on any iPhone or iPad browser, and on any recent mid-range or flagship Android phone other than one reporter's Redmi.
- Whether the MediaPipe `delegate: "CPU"` path in the browser is a supported, documented option (it is in the type definitions, not in the web guide's examples).
- Whether MediaPipe FaceLandmarker runs correctly in a module worker with 1.3.0 specifically. The fix is reported for 0.10.35.
- Whether the MediaPipe bundle's blendshape model can be dropped to save about 1 MB. The Tasks API has no documented option for it; I did not try repackaging.
- How slow LiteRT.js's "compat" WASM build is compared with the default build, which matters for iOS.
- Whether the three `.tflite` files convert to ONNX cleanly.
- The "ML Drift" name in the earlier note; the claim that LiteRT.js accepts a list of accelerators.
- Cold-start time (download, compile, model load, first frame) for any candidate on a phone.
- Safari support and worker support for TF.js `face-landmarks-detection`, and download sizes for TF.js, Human and WebGazer.
- Fixed-width WASM SIMD in Safari 16.4 (a search summary said so; I did not open a primary source).
- Whether the WebGPU version numbers on the LiteRT get-started page (Safari 17.4, Firefox 121) are wrong or describe something narrower than general support.
- The model card's iris accuracy; the card gives overall landmark error only, not iris or gaze error.
- How iOS Safari's memory limits affect a 15 MB WASM module and a model together.
- Whether Next.js serves `.wasm` with the right type from `public/`.

## Sources

Primary:
- MediaPipe Face Landmarker overview: https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker
- MediaPipe Face Landmarker web guide: https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker/web_js
- Model card and bundle: https://huggingface.co/litert-community/MediaPipe-FaceLandmarker
- Bundle file: https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
- `@mediapipe/tasks-vision`: https://www.npmjs.com/package/@mediapipe/tasks-vision
- `@litertjs/core`: https://www.npmjs.com/package/@litertjs/core
- `onnxruntime-web`: https://www.npmjs.com/package/onnxruntime-web
- LiteRT.js docs: https://developers.google.com/edge/litert/web and https://developers.google.com/edge/litert/web/get_started
- LiteRT.js announcement (2026-07-09): https://developers.googleblog.com/en/litertjs-googles-high-performance-web-ai-inference/
- ONNX Runtime Web docs: https://onnxruntime.ai/docs/tutorials/web/ , https://onnxruntime.ai/docs/tutorials/web/deploy.html , https://onnxruntime.ai/docs/tutorials/web/env-flags-and-session-options.html , https://onnxruntime.ai/docs/tutorials/web/ep-webgpu.html , https://onnxruntime.ai/docs/build/web.html , https://onnxruntime.ai/docs/build/custom.html
- ONNX Runtime Web WebGPU launch post (2024-02-29): https://opensource.microsoft.com/blog/2024/02/29/onnx-runtime-web-unleashes-generative-ai-in-the-browser-using-webgpu/
- WebGPU browser support (web.dev, 2025-11-25): https://web.dev/blog/webgpu-supported-major-browsers
- Relaxed SIMD support: https://caniuse.com/wf-wasm-simd-relaxed
- OffscreenCanvas: https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas
- Next.js lazy loading, headers, public folder: https://nextjs.org/docs/app/guides/lazy-loading , https://nextjs.org/docs/app/api-reference/config/next-config-js/headers , https://nextjs.org/docs/app/api-reference/file-conventions/public-folder
- Other libraries: https://github.com/tensorflow/tfjs-models/tree/master/face-landmarks-detection , https://github.com/vladmandic/human , https://github.com/brownhci/WebGazer , https://github.com/jeeliz/jeelizGlanceTracker , https://github.com/Ahmednull/L2CS-Net , https://github.com/xucong-zhang/ETH-XGaze

Community reports (third-party, not vendor-published):
- https://github.com/open-ar-filter/ouaf/issues/83
- https://github.com/hugocornellier/mediapipe_flutter/pull/13
- https://github.com/google-ai-edge/mediapipe/issues/5257 , https://github.com/google-ai-edge/mediapipe/issues/6142 , https://github.com/google-ai-edge/mediapipe/issues/4679 , https://github.com/google/mediapipe/issues/4711

Earlier note: `TODO.md` on branch `claude/todo-browser-model-notes`.
