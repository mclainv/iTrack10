# What training a custom gaze model would take

Research for issue #4. Written 2026-12-10. Every claim has a source URL. Anything I could not confirm from a primary source is marked **(unverified)**. Effort and accuracy judgements that are mine, not a source's, are marked **(my estimate)** or **(my arithmetic)**.

## Answer

**Short version.** A custom model trained from scratch on public face images is not a credible route if the module may be sold. The best public datasets either forbid commercial use outright or are non-commercial under Creative Commons. A credible, finishable custom route exists, though: keep MediaPipe's landmarks as the front end, and train a small model of your own on top, using data you collect yourself. That middle route keeps most of the portfolio value, and I think it is better than either extreme.

**What a finishable custom route looks like for one developer (my estimate).**

- Front end: MediaPipe Face Landmarker (478 landmarks including iris, plus head pose from the landmarks) finds the face and crops the eyes. Not trained by you.
- Your model: a small CNN/MLP of roughly 100k to 300k parameters. Input is two normalised eye crops plus a short vector (eye-corner and iris landmarks, head pose). Output is a compact gaze embedding and a coarse gaze direction. The published tiny gaze models are the same size class: 170k parameters (Google smartphone eye tracker), 0.16M and 670 KB (BlazeGaze), 944k (EMC-Gaze). See the models section.
- Per-visitor step: freeze the model and fit a small closed-form head (ridge regression) on the calibration frames, mapping embedding to screen point. Then cut the point into the 3x3 grid, with hysteresis at the cell edges. This is the same split every published calibrated system uses.
- Data: a small collection page that records consenting volunteers (webcam frames or landmark/crop sequences plus the on-screen target) on laptops and phones. Roughly 30 to 100 people. You own this data, so there is no licence problem. You can pre-train on a research dataset for the portfolio write-up and retrain on your own data before selling.
- Export: ONNX or LiteRT, int8. Around 0.2 to 0.7 MB for the model (arithmetic below). The runtime and the MediaPipe bundle are far larger (see the pipeline section).

**Effort (my estimate, no source).** About 6 to 10 weeks of full-time work for the middle route to reach a measured, demo-able result: landmark baseline with a ridge fit and an evaluation harness (1 to 2 weeks); data collection tool and collecting volunteers, including phones (2 to 3 weeks, mostly recruiting and consent); training and ablations (2 to 3 weeks); browser export, worker, caching, performance (1 to 2 weeks). A from-scratch image model adds dataset access requests, preprocessing of terabyte-class data, and a licence workaround: add roughly 3 to 6 weeks and a legal question you cannot settle yourself.

**Riskiest parts, most severe first.**

1. **The 2-second calibration budget.** Every published calibration I found uses 9 to 13 fixed points and, where stated, about 30 seconds (see the models section). Two seconds of moving-target video gives about 60 frames at 30 fps, but they are highly correlated, and the eye lags a moving target. Whether this is enough to fit nine regions is not answered by any source I found. It is the main product risk, and it is the same risk for the landmarks-plus-fit route.
2. **Training data you are allowed to sell a model trained on.** See the licence paragraph.
3. **Phones.** The only large phone dataset is GazeCapture, which forbids commercial use of trained models. On a phone, a 3x3 grid has cells about 2 cm wide (my arithmetic), the same size as the best published errors, so the column split on phones may be near the noise floor.
4. **Head pose, glasses, lighting, camera differences.** These dominate error in the field studies (see below), more than the choice of model.
5. **Label noise.** The label is where the visitor was asked to look, not where they looked.

**Licence picture.** The two datasets with the most useful coverage, GazeCapture (iPhone and iPad) and Gaze360, are licensed for research only, and their licence text says the material "will not be used nor included in commercial applications in any form", including "models trained on dataset". That is a direct bar on shipping weights trained on them in a product you sell. MPIIGaze, MPIIFaceGaze, ETH-XGaze, EVE and RT-GENE are CC BY-NC-SA 4.0, and the Columbia set is "non-commercial use only"; whether trained weights count as a derivative of NC data is a legal question I could not settle from the sources, so treat those as non-commercial too. ETH-XGaze and EVE add "additional conditions and terms" in a separate licence PDF I could not read. EYEDIAP states no terms on its page. I did not find a large, real-face, gaze dataset with a licence that clearly allows commercial training. So a sellable module needs one of: your own collected data, synthetic data you render yourself, or a negotiated commercial licence from the dataset owners (whether any owner offers one is unverified). MediaPipe's code and the BlazeFace model card are Apache-2.0; I did not find the Face Mesh V2 model card text (unverified for that one model).

**Is the middle route better than either extreme?** Yes, in my judgement. The "landmarks plus a small fit" extreme gives little to show beyond integration work. The "train a model on images from scratch" extreme spends the most effort on the part that is licence-blocked and not clearly more accurate at nine-region resolution. The middle route puts your training effort where you can own the data and where the published systems also sit: WebEyeTrack uses MediaPipe upstream and feeds a small model; EMC-Gaze uses landmarks only. No source I found compares the routes head to head at nine regions, so my expectation that a custom model gains little over the landmark route at this resolution is reasoning, not a measurement.

**Proposed answer to the earlier note's open question (what goes in, what comes out).** In: two normalised eye crops (for example 32x64 greyscale each, cropped from MediaPipe landmarks and rotated to cancel head roll) plus a vector of about 20 to 30 numbers: eye-corner and iris landmark offsets, head yaw/pitch/roll, and a face-size term for distance. Out: a 32 to 64 dimensional gaze embedding, with a 2-value gaze direction as the training target. A per-visitor ridge head maps the embedding to a screen point; the 3x3 cell is then chosen from the point with hysteresis. I prefer a continuous point plus a grid cut over a direct 9-class output because the calibration then works for any grid and for finer regions later. That is my recommendation, not a sourced fact. See the last section for how this relates to the earlier note.

## Public datasets

| Dataset | Contents | Devices | Licence |
|---|---|---|---|
| MPIIGaze | 15 people, 213,659 images from everyday use over more than three months | Laptops | CC BY-NC-SA 4.0; "The data is only to be used for non-commercial scientific purposes." |
| MPIIFaceGaze | 15 people (p00 to p14), full-face images, 448x448 normalised | Laptops | CC BY-NC-SA 4.0; same sentence |
| GazeCapture | 1,474 subjects, 2,445,504 frames (1,490,959 with complete Apple face and eye detections) | iPhone (about 2.1M frames, 1,249 subjects) and iPad (about 360k frames, 225 subjects); no laptops | Research only; "models trained on dataset" barred from commercial applications |
| ETH-XGaze | 110 subjects, over 1 million images, 18 DSLR cameras, extreme head poses | Studio rig, not a laptop or phone | CC BY-NC-SA 4.0 "with additional conditions and terms" in a separate PDF (not read); access on request |
| Gaze360 | 238 subjects, indoor and outdoor, wide head pose range | Not a laptop or phone camera | Non-commercial research; "models trained on dataset" barred from commercial applications |
| EVE | Time-synchronised screen recordings, user-facing camera and gaze data | Desktop screen with webcam | CC BY-NC-SA 4.0 "with additional conditions"; full terms in a PDF not reproduced on the page |
| RT-GENE | 15 participants, 17 sessions, 47.7 GB | Kinect plus eye-tracking glasses | CC BY-NC-SA 4.0 |
| Columbia Gaze | 56 people, 5,880 high-resolution images, 5 head poses x 21 gaze directions | Studio camera (eye-contact data) | "made available for non-commercial use only" |
| EYEDIAP | 16 participants, 94 sessions, RGB-D plus HD camera | Desktop | Page states no terms; unverified |
| UnityEyes (synthetic) | Tool that renders synthetic eye images | n/a | Page gives no licence terms; unverified |

Sources:

- MPIIGaze: https://www.mpi-inf.mpg.de/departments/computer-vision-and-machine-learning/research/gaze-based-human-computer-interaction/appearance-based-gaze-estimation-in-the-wild
- MPIIFaceGaze: https://www.mpi-inf.mpg.de/departments/computer-vision-and-machine-learning/research/gaze-based-human-computer-interaction/its-written-all-over-your-face-full-face-appearance-based-gaze-estimation
- GazeCapture repository and README (1,474 subjects, frame counts, "research purposes only"): https://github.com/CSAILVision/GazeCapture
- GazeCapture licence text: https://raw.githubusercontent.com/CSAILVision/GazeCapture/master/LICENSE.md. Clause (Section 2, Scope), as extracted from the file: "The Licensed Material will only be used for research purposes and will not be used nor included in commercial applications in any form (such as original files, encrypted files, files containing extracted features, models trained on dataset, other derivative works, etc)." Quoted in fragments because my fetch tool limits quotes; check the file itself for the exact wording before relying on it.
- GazeCapture device split (about 2.1M frames from iPhones, about 360k from iPads): https://ar5iv.labs.arxiv.org/html/1606.05814 (the paper, "Eye Tracking for Everyone"). The project site https://gazecapture.csail.mit.edu/ refused connections from my tools, so I used the repository and the paper.
- ETH-XGaze: https://ait.ethz.ch/xgaze (licence file linked there as /assets/projects/ETH-XGaze/License.pdf, not read) and https://github.com/xucong-zhang/ETH-XGaze
- Gaze360 repository README ("The usage of the dataset and the code is for non-commercial research use only"): https://github.com/erkil1452/gaze360
- Gaze360 licence file, same "models trained on dataset" wording as GazeCapture: https://raw.githubusercontent.com/erkil1452/gaze360/master/LICENSE.md
- Gaze360 paper (238 subjects): https://arxiv.org/abs/1910.10088. The dataset home page https://gaze360.csail.mit.edu/ returned HTTP 403 to my tools.
- EVE: https://ait.ethz.ch/eve
- RT-GENE: https://zenodo.org/records/2529036
- Columbia Gaze: https://www.cs.columbia.edu/CAVE/databases/columbia_gaze/
- EYEDIAP: https://www.idiap.ch/en/scientific-research/data/eyediap
- UnityEyes: https://www.cl.cam.ac.uk/research/rainbow/projects/unityeyes/

I did not search exhaustively for 2024 to 2026 datasets. One broad search found no new large public laptop-and-phone gaze dataset. GazeFollower (2025) reports training its own base model on millions of images, but its dataset is not public: its README says data collection and fine-tuning code are available only on request, and its code is CC BY-NC-SA 4.0 (https://github.com/GanchengZhu/GazeFollower). The "3.2 million phone images" figure that appeared in one search summary I could not confirm from the paper (unverified).

## Published small gaze models

| Model | Architecture and size | Reported accuracy | Per-person calibration |
|---|---|---|---|
| iTracker (2016) | AlexNet-like; left eye, right eye and face crops at 224x224, plus a 25x25 face grid; outputs (x, y) in cm. Parameter count not stated in the paper. A smaller real-time variant uses 80x80 eye crops and runs about 0.05 s on an iPhone 6s | No calibration: 1.77 cm phone, 2.83 cm tablet; fine-tuned variant 1.71 and 2.53 cm. Calibrated: 1.34 cm phone, 2.12 cm tablet | 13 fixed dots, SVR on the fc1 features; 4 to 5 points can hurt slightly. Time not stated |
| Google smartphone eye tracker (Valliappan et al., Nat. Commun. 2020) | Two shared-weight 3-conv eye towers on 128x128 crops plus eye-corner landmarks, about 170K parameters (versus 8M for the baseline). Base model trained on GazeCapture | 1.92 cm before, 0.46 cm after personalisation, with the phone on a stand | About 30 s of data for the study; accuracy given at about 100 frames. Code not public; weights on request for academic use; ran offline, not on device |
| WebEyeTrack / BlazeGaze (arXiv 2508.19544, Aug 2025) | BlazeBlock CNN, about 0.16M parameters, 0.15 GFLOPs, "670KB"; input 128x512 eye region plus metric head pose from MediaPipe; TensorFlow.js | 2.32 cm on GazeCapture; 2.4 ms on an iPhone 14, 0.88 ms on an i7-11700F. Cross-dataset (Eye of the Typer), L1 point-of-gaze error was 7.24 cm initially and 8.72 cm at the end of the test | First-order MAML, up to k=9 calibration samples, 5 inner SGD steps. Code MIT; licence of released weights and their training data not stated |
| EMC-Gaze (arXiv 2603.12388, v2 3 Dec 2026) | Landmarks only; E(3)-equivariant landmark-graph encoder, about 944K parameters, about 12.6 ms per sample in the browser; ridge-regression head fitted per session | Beat Elastic Net after 9-point calibration over 33 sessions at 100 cm; on MPIIFaceGaze, better from 3-shot calibration onward. Authors call it a "calibration-friendly operating point rather than a universal state-of-the-art claim". No cm figure read | 3 to 9 points |
| EyeTheia (arXiv 2601.06279) | iTracker architecture on MediaPipe FaceMesh crops; pretrained on GazeCapture or trained on MPIIFaceGaze | Before calibration on MPIIFaceGaze, mean error about 24% of the screen diagonal, for both variants | 13 targets, one frame each, fine-tuning with Adam; no before/after numbers in the text I read |
| Chiasm (arXiv 2611.04946) | Webcam tracker; architecture not read (the PDF text would not decode) | 505 online participants: mean 2.39 cm (about 2.28 degrees at 60 cm). WebGazer in the same study: 4.51 cm | Calibration duration not read |

Sources:

- iTracker: https://ar5iv.labs.arxiv.org/html/1606.05814 and https://arxiv.org/abs/1606.05814
- Google smartphone eye tracker: https://pmc.ncbi.nlm.nih.gov/articles/PMC7486382 (the numbers above come from my fetch of that page, which summarised rather than quoted it; the Nature page itself needed a login redirect). Search listing: https://pubmed.ncbi.nlm.nih.gov/32917902/
- WebEyeTrack: https://arxiv.org/abs/2508.19544 and https://arxiv.org/html/2508.19544v1; code (MIT, npm and PyPI package `webeyetrack`): https://github.com/RedForestAI/WebEyeTrack
- EMC-Gaze: https://arxiv.org/abs/2603.12388 (abstract only; the PDF text would not decode, so architecture details beyond the abstract are unverified)
- EyeTheia: https://arxiv.org/html/2601.06279v1
- Chiasm: https://arxiv.org/abs/2611.04946

Notes on reading these numbers.

- The accuracy figures are in centimetres on the screen at different screen sizes and viewing distances, so they are not comparable across rows. The only like-for-like comparison I have is Chiasm versus WebGazer in one study.
- The 0.46 cm result is a controlled study (phone on a stand, about 26 core participants); the field-style studies sit at 2 to 4.5 cm.
- I did not find a published model that calibrates in under 2 seconds. Calibration time is only stated for the Google study (about 30 s).
- Training hardware and time were not stated in WebEyeTrack or the iTracker paper (the iTracker paper gives the schedule: 150,000 iterations at batch size 256, Caffe).

## Would a custom model beat "landmarks plus a small fit" at nine regions?

No published head-to-head exists that I could find at nine-region resolution. What the sources support:

- **Region size versus error (my arithmetic).** A 15-inch 16:9 laptop screen is roughly 34 cm by 19 cm, so a 3x3 cell is about 11 cm by 6 cm. Published field errors of 2.3 to 4.5 cm (Chiasm 2.39 cm, WebGazer 4.51 cm) are smaller than the cell, but not by much on the vertical axis: the half-height of a cell is about 3 cm. Expect most errors to be neighbour confusions near edges, which hysteresis and a majority vote over time reduce. A portrait phone about 7 cm by 15 cm gives cells about 2.3 cm by 5 cm; the best calibrated phone error (1.34 cm for iTracker, 0.46 cm in the controlled Google study) is near or below the half-width of 1.2 cm only in the best cases. Screen sizes here are my assumption for a typical device.
- **What sets accuracy.** In the 505-person Chiasm study, glasses, head movement over time and sex-related offset moved error by tenths of a centimetre; model-class differences are not what that study measures. In WebEyeTrack, cross-dataset error (7 to 9 cm) is three to four times the in-dataset error, so domain shift is the larger risk than architecture.
- **Landmark-only works.** EMC-Gaze uses landmarks only, a ridge head and 3 to 9 calibration shots, and reports gains over Elastic Net, with the authors stating it is not state of the art.
- **Appearance gains.** Eye-crop models (iTracker, Google, BlazeGaze) get under 2 cm in-dataset, but all of them also use a per-person fit on top. The gain from the personalised head was large in the Google study (1.92 to 0.46 cm), which suggests the per-visitor step matters more than the base model.

My expectation (my estimate, unverified by any source): at 3x3 resolution, a custom small model on eye crops would improve on landmarks-plus-ridge by a modest margin in good conditions and not at all under bad lighting, glasses or large head motion. I would not promise the owner that the custom model wins; I would promise a measured comparison, which is a strong portfolio artefact either way.

## Practical pipeline

**Training hardware and time (my estimate, no source).** A 100k to 300k parameter model on a few million small crops trains in hours on one consumer GPU or an Apple-silicon laptop; the cost is data preparation, not training. The earlier note reports a similar-sized model being fine-tuned in 20 to 30 seconds on an M3 Max, but that is its own anecdote read from a screenshot, not a source for gaze models.

**Data preparation.** Datasets are large: ETH-XGaze face patches at 224x224 are about 130 GB and the raw images about 7 TB (https://ait.ethz.ch/xgaze); RT-GENE is 47.7 GB (https://zenodo.org/records/2529036). the MPIIFaceGaze original download is about 940 MB (https://www.mpi-inf.mpg.de/departments/computer-vision-and-machine-learning/research/gaze-based-human-computer-interaction/its-written-all-over-your-face-full-face-appearance-based-gaze-estimation). Own-collected landmark and crop data would be small by comparison.

**Model file size (arithmetic).** 170k parameters is 0.68 MB in float32 and about 0.17 MB in int8; 250k is about 1 MB and 250 KB, as the earlier note says. BlazeGaze is reported at 670 KB.

**Runtime and front end (measured by me today).**

- MediaPipe Face Landmarker bundle `face_landmarker.task` (float16, v1 path): 3,758,596 bytes, from a HEAD request to https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
- MediaPipe tasks-vision WASM (`vision_wasm_internal.wasm`, latest tag at the time I checked): 14,936,533 bytes uncompressed, from a HEAD request to https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/wasm/vision_wasm_internal.wasm. Transfer size with compression was not measured.
- So the front end is about 19 MB uncompressed before your model, and your model of under 1 MB is a small part of the first-visit download. This agrees with the earlier note's guess that the runtime is where load time goes.
- The Face Landmarker outputs 478 3D landmarks and 52 blendshapes, input 256x256 (https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker). The blendshape names include eyeLookDownLeft/Right, eyeLookInLeft/Right, eyeLookOutLeft/Right, eyeLookUpLeft/Right (https://raw.githubusercontent.com/google-ai-edge/mediapipe/master/mediapipe/tasks/cc/vision/face_landmarker/face_blendshapes_graph.cc). These are a free coarse gaze signal and a good baseline; I did not measure how accurate they are for screen position (unverified).
- ONNX Runtime Web versus LiteRT.js, and WASM versus WebGPU for a tiny model: not re-verified here; see the earlier note and the verification being done elsewhere.

## How this relates to the earlier note on tiny in-browser models

The earlier note (https://github.com/mclainv/iTrack10/blob/claude/todo-browser-model-notes/TODO.md) describes a Mac app whose roughly 250k-parameter U-Net, trained with hand-corrected examples, is fine-tuned in 20 to 30 seconds. Its four ideas transfer to gaze to different degrees.

1. **A very small model (about 250k parameters, 1 MB, 250 KB at int8, a few milliseconds).** This transfers. Published gaze models are in the same size class: 170k (Google), 0.16M and 670 KB (BlazeGaze), 944k (EMC-Gaze). Model size is not the hard part. The difference is the data: the horse model learns from screens that can be captured without limit and labelled by drawing. A gaze model's labels come from people, and the large public people-datasets cannot be used in a product you sell.
2. **Choose the input so the hard, variable thing never reaches it.** This transfers partly. For gaze the variable things are lighting, face identity and appearance, camera, and head pose. Landmarks and normalised eye crops remove the first three; the cropping step is the equivalent of "excluding the horse from the capture". Head pose cannot be excluded the way the horse can, because gaze is the combination of eye-in-head direction and head direction. It has to go in as a separate input (WebEyeTrack feeds metric head pose beside the eye region) or be cancelled by normalisation. Also, the horse model's labels are exact; gaze labels are only where the target was.
3. **Fine-tune on 20 to 40 examples with a replay buffer, in 20 to 30 seconds.** This maps onto "fit to this visitor", but not directly. The note's fine-tune is a native run on a laptop GPU. In the browser, in under 2 seconds, on a phone, you would not fine-tune the whole network. Every published system adapts a small part: a ridge or SVR head on frozen features (iTracker, Google, EMC-Gaze), or a few MAML-prepared SGD steps (WebEyeTrack, 5 inner steps at k=9). The replay buffer has a close equivalent in a ridge penalty that pulls the per-visitor head towards a population-level default, which keeps the fit stable when 2 seconds of correlated frames give only a few distinct positions. The gap to be aware of: the note's 20 to 40 hand-corrected examples are independent; 2 seconds of video at 30 fps are about 60 frames from one smooth path, so they carry far less information than 60 independent examples.
4. **Open question: what goes in and what comes out.** Proposed answer: eye crops plus a short landmark and head-pose vector in; a gaze embedding out, then a per-visitor ridge head to a screen point, then a 3x3 cell with hysteresis. Details are in the Answer section. Landmarks alone as input is the cheaper alternative (EMC-Gaze), and the MediaPipe eyeLook blendshapes are a no-training baseline; a custom model has to beat those in a measured comparison to justify itself.

The note's runtime claims (ONNX Runtime Web, LiteRT.js, WASM versus WebGPU) are cited from the note and not re-checked here. One point the note flags as unmeasured is now partly measured: the MediaPipe front end alone is about 19 MB uncompressed, so for this module the first-visit load time is dominated by it, not by the gaze model.
