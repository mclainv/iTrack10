# TODO: explore a tiny in-browser model for iTrack10

Started 2026-12-10. This is a working note, not a plan. It collects everything from the
first conversation about small, fast, in-browser models. New findings get appended to the
log at the bottom.

## To do

- [ ] Decide what the model does: what goes in and what comes out. This sets the
      architecture and whether "small enough" is realistic. (Still open.)
- [ ] Pick a runtime: ONNX Runtime Web or LiteRT.js (details below).
- [ ] Benchmark WASM (CPU) against WebGPU for the actual model instead of assuming.
- [ ] Measure first-visit load time, split into runtime download and model download.
- [ ] Try int8 quantization and check what it costs in accuracy.
- [ ] Set up the "no snags" checklist: Web Worker, caching, warm-up pass, fixed input shapes.

## Where the idea came from

A post on X by max drake (@max__drake), 2026-12-09, 6:29 PM. At the time of the screenshot
it had 82K views, 88 replies, 140 reposts, 1.8K likes and 453 bookmarks.

### What the post describes

It is a joke with real engineering behind it. He built a Mac app that overlays a
first-person view of riding a horse on top of his screen (the horse's head and neck, and
the rider's hands on the reins), so it looks like he is working from horseback. The
"problem" is that the horse then blocks his text. He trained a tiny neural network to fix
that:

- **250k-parameter U-Net.** A very small image model, of the kind used to pick out regions
  in a picture.
- **"Readable areas."** The model looks at the screen around the cursor and finds the
  paragraph, line or image there.
- **Masks at about 0.8 kHz.** Roughly 800 times a second it outputs a mask, and the app
  cuts a hole in the horse over that region (the cyan-outlined blob in the video), so he
  can read whole chunks of text and images through the horse.
- **Input is raw screen pixels.** It does not read the text or the window layout from the
  operating system. It works from the pixels alone.

### The reply thread

- Kyle Sorensen (@kylensorensen) replied with a parody of a know-it-all machine learning
  critique: no Gaussian noise was added to the horse's movements, so the model has only
  learned this one sprite's limited motion and would break on a real horse. He closes by
  saying this is normal for a first horse-masking model.
- max drake answered deadpan: the horse is excluded from the screen capture, so the model
  only ever sees the screen behind the horse. The horse's motion does not matter to it.
- Kyle replied with a GIF of a glove slap, i.e. a duel challenge.

The useful point under the joke: the model's input was chosen so the hard, variable thing
(the horse) never reaches it. What you keep out of the input is as much a design decision
as the model itself.

### Details legible in the screenshot's terminal

The screenshot shows a coding-agent session in the background. The text is tiny, so treat
all of this as approximate.

- The app appears to be called HorsePOV, and it captures the screen without the horse.
- The parameter count is given as about 251K.
- One target mask size is shown as 96x160 for a (screen, cursor) pair.
- There appear to be two models: one that masks directly around the cursor, and one that
  scores whole-screen "readable" regions and the links between neighbouring pixels, so a
  flood fill stops at region boundaries.
- Fine-tuning: 20 to 40 hand-corrected screens, mixed with a replay buffer of the base
  dataset so the model does not forget general layouts, is described as enough to visibly
  change its behaviour after about 20 to 30 seconds of training on an M3 Max.
- Corrections are drawn by hand on a tldraw canvas over a captured frame, then rasterized
  into training masks. A hotkey saves the clean frame, cursor position and the current
  predicted mask for later correction.
- The session weighs supervised fine-tuning on drawn masks (dense, per-pixel signal)
  against preference-style tuning (thumbs up or down, choose A or B), which it describes
  as better for subjective feel than for fixing a wrong shape.
- The models are exported to Core ML, so this is a native Mac app and not a browser one.
- The rest of the visible session is about swappable horses, riders, tack and accessory
  slots. Not relevant here.

## Question: can a model this small run very fast in the browser, maybe through WebAssembly?

Yes.

### Size

- 250k parameters at 4 bytes each (float32) is about 1 MB.
- Quantized to 8-bit integers it is roughly 250 KB.
- So the model downloads like a small image. A model this size can run in a few
  milliseconds per pass. (That figure is an estimate, not a measurement.)

### Runtimes

**ONNX Runtime Web** (the established choice)

- CPU path: the native ONNX Runtime CPU engine compiled to WebAssembly with Emscripten.
  It runs any ONNX model, including quantized ones.
- GPU path: originally WebGL. WebGPU support launched officially in ONNX Runtime 1.17
  (announced February 2024).
- One config line asks for WebGPU first with WASM as the fallback:

  ```js
  const session = await ort.InferenceSession.create('/models/model.onnx', {
    executionProviders: ['webgpu', 'wasm'],
  });
  ```

- Transformers.js runs on top of it, so the same ONNX file can target either backend.
- WASM with SIMD works in every major browser of the last several years. WebGPU support
  is narrower.

**LiteRT.js** (Google, announced 2026-07-09)

- A JavaScript binding of LiteRT (formerly TensorFlow Lite). It runs `.tflite` models in
  the browser using the real native runtime compiled to WebAssembly, instead of
  JavaScript kernels as TensorFlow.js does.
- Backends: XNNPACK on CPU through WASM (the universal fallback), ML Drift on GPU through
  WebGPU, and WebNN for NPUs (experimental, not generally available in any browser yet).
- PyTorch models convert in one step with LiteRT Torch. Google publishes a quantization
  colab.
- Google's own benchmark, run on a 2024 M4 MacBook Pro, claims up to 3x the speed of
  other web runtimes on classic vision and audio models, on both CPU and GPU. This is a
  vendor number.
- Install with `npm install @litertjs/core`. The accelerator is chosen at load time
  (`'webnn'`, `'webgpu'` or `'wasm'`, or a list of them), and operations a backend does
  not support fall back to CPU.
- WebGPU browser support according to Google's docs: Chrome and Edge 113+, Safari 17.4+,
  Firefox 121+ (partial).

**Seen in the search results but not read**

- Hugging Face announced `@huggingface/kernels` on 2026-09-01: more than 200 WebGPU
  kernels for local AI.
- Chrome's "Accelerate AI on the web" docs cover WebAssembly, WebGPU and WebNN, including
  which ONNX Runtime Web WASM binaries to ship in production.
- An Arm blog post from 2026-07-15 lays out the Web AI stack: framework or runtime,
  browser compute APIs (WebAssembly, WebGPU, WebNN), execution engines, and hardware.

### WASM or WebGPU for a model this small?

My reasoning, not verified by a source or a benchmark: plain WASM on the CPU is often the
better pick for a tiny model. The GPU path adds shader compilation at startup and
overhead moving data on and off the GPU, and for a 250k-parameter model those costs can
be larger than the model's own compute. Benchmark both before deciding.

### Eliminating load time and process snags

- **Run it in a Web Worker** so inference never blocks the page.
- **Cache the model and the runtime files** with a service worker, so repeat visits load
  from disk.
- **Warm it up** with one dummy inference at startup. The first pass is always the
  slowest.
- **Quantize to int8** and use **fixed input shapes**: smaller and faster.
- **Watch the runtime size.** The runtime's WASM file will probably be bigger than the
  model, so that is where most first-visit load time goes. (Not yet measured.)
- One guide in the search results lists the same areas as its production patterns:
  feature-gated WebGPU with WASM fallback, pre- and post-processing, workers,
  quantization, IO binding, caching and fallbacks.

## Open question

What should the model do: what goes in, and what comes out?

## Sources

- ONNX Runtime Web launch post (2021): https://opensource.microsoft.com/blog/2021/09/02/onnx-runtime-web-running-your-machine-learning-model-in-browser/
- ONNX Runtime Web with WebGPU (2024): https://opensource.microsoft.com/blog/2024/02/29/onnx-runtime-web-unleashes-generative-ai-in-the-browser-using-webgpu/
- WebGPU vs WASM in Transformers.js: https://www.sitepoint.com/webgpu-vs-webasm-transformers-js/
- "8 WebGPU + ONNX Runtime Web Inference Guides" (Oct 2025): https://medium.com/@Modexa/8-webgpu-onnx-runtime-web-inference-guides-4220cff29ad8
- LiteRT.js announcement (2026-07-09): https://developers.googleblog.com/en/litertjs-googles-high-performance-web-ai-inference/
- LiteRT.js docs: https://developers.google.com/edge/litert/web
- LiteRT.js get started: https://developers.google.com/edge/litert/web/get_started
- LiteRT.js overview (Better Stack, July 2026): https://betterstack.com/community/guides/ai/litert-js-browser-ai/
- Chrome, "Accelerate AI on the web": https://developer.chrome.com/docs/ai/platform
- Arm, "Web AI: Bringing on-device intelligence to the browser" (2026-07-15): https://developer.arm.com/community/arm-community-blogs/b/ai-blog/posts/web-ai-bringing-on-device-intelligence-to-the-browser
- Hugging Face, `@huggingface/kernels` (2026-09-01): https://huggingface.co/blog/webgpu-kernels
- The X post itself was read from screenshots; no link was captured.

## Log

Append new findings here, newest last.

- 2026-12-10: Note created.
