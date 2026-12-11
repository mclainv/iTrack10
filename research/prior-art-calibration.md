# Prior art: follow-the-target calibration and fast webcam gaze

Research for GitHub issue #2. Written 2026-12-10. Every claim carries a source link. Anything I could not confirm against a primary source is marked **(unverified)**. Where a number is my own arithmetic rather than a published figure, it is marked **(my arithmetic)**.

## Answer

**Is nine regions after under 2 seconds of calibration realistic?** Partly. Nine coarse regions is a modest accuracy target that webcam gaze already roughly meets, but nobody has shown that a webcam can reach it after under 2 seconds of calibration from scratch. I found no published webcam result that does this.

- **The accuracy half looks reachable.** WebGazer's authors report about 4.17 degrees of visual angle, or roughly 100 to 200 screen pixels, of mean error from a plain webcam. On a 1920 px wide screen a grid column is 640 px wide, so that error is about a third of a column **(my arithmetic; the paper did not control monitor size)**. That is enough to tell nine regions apart most of the time, with mistakes near cell borders.
- **The speed half is unproven for webcams.** The fastest calibration I found is a 2 second circular pursuit, and it was shown on a dedicated infrared tracker that had already been calibrated to someone else. That 2 second run only corrected a per-user offset and scale; it did not build a gaze model from nothing (Drewes et al. 2019). The authors still describe a trade-off between speed and accuracy.
- **Pursuit calibration itself is real and well supported.** The 2013 Pfeuffer paper confirms the idea, but its own runs needed at least 7 to 10 seconds on a research-grade tracker, and its 5 second run was clearly worse.

**Fastest existing baselines**

| Baseline | Calibration time | Accuracy | Hardware |
|---|---|---|---|
| Drewes et al. 2019, circular pursuit, regression correction | 2 s of used data (2.5 s shown, first 0.5 s discarded) | 0.96 deg mean (SD 0.77) at the large radius, 0.65 deg (SD 0.48) at the small radius | Tobii IS4 infrared laptop tracker, 60 Hz, already calibrated to a reference person |
| Pfeuffer et al. 2013, rectangular pursuit | about 7 to 10 s for under 1 deg; 5 s was much worse | under 1 deg from 10 s up | Tobii X300, 60 Hz |
| WebGazer.js (the webcam baseline) | "about three clicks" per its authors; the shipped demo asks for 9 clicks | 100 to 200 px (press release); 4.17 deg in the in-lab comparison | ordinary webcam |
| WebEyeTrack (2025) | "as few as nine" calibration samples; duration not stated **(unverified)** | 2.32 cm on GazeCapture | webcam, browser |
| Labvanced webcam system (Kaduk et al. 2023) | default 5 min, shortest option 1 min | 1.45 deg mean | webcam, 30 Hz |

**What this means for iTrack10.** Under 2 seconds is about 60 camera frames at 30 fps **(my arithmetic)**. That is likely enough to fit a small correction (offset and scale) on top of a pretrained gaze model. It is very unlikely to be enough to train a personal gaze model from scratch. The design question for later tickets is therefore: what supplies the base mapping from eye appearance to screen position, so the 2 seconds only has to adjust it?

## 1. Pursuit calibration research

### Pfeuffer et al., UIST 2013 (confirmed real)

Your recollection is correct. Ken Pfeuffer, Melodie Vidal, Jayson Turner, Andreas Bulling and Hans Gellersen, "Pursuit Calibration: Making Gaze Calibration Less Tedious and More Flexible", UIST '13, St. Andrews, UK, pp. 261-270, DOI 10.1145/2501988.2501998. Full text read from the author-hosted PDF: <https://www.unibw.de/usable-security-and-privacy/publikationen/pdf/pfeuffer2013uist.pdf/@@download/file/pfeuffer2013uist.pdf>. Bibliographic record: <https://dblp.org/rec/conf/uist/PfeufferVTBG13>.

**Method.** The user follows a moving target. The system correlates eye movement with the target path and only keeps calibration samples from moments when the eyes are provably following it. This also lets calibration pause and resume after an interruption.

**Accuracy study** (all from the paper's "Accuracy evaluation" section):

- Hardware: Tobii X300 remote eye tracker at 60 Hz, 15 paid participants.
- Stimulus: a target moving round the screen border in a rectangle, either at constant speed or accelerating along the straights and slowing at corners.
- Constant-speed runs lasted 5, 10, 15, 20, 25 and 30 s (23.3 to 3.9 deg/s). Accelerating runs lasted 5, 7.5, 10, 12.5, 15 and 17.5 s (23.3 to 6.6 deg/s average).
- Result: all constant-speed runs of 10 s or longer, and all accelerating runs of 10 s or longer, reached under 1 degree of error. The Tobii 5-point baseline (19 s) also stayed under 1 degree.
- The shortest runs were the worst. The 5 s constant run was 2.15 times worse than the 10 s run. In the accelerating family, the 5 s run had a 9.96 times larger error than the 7.5 s run. The exact degree values for these short runs are only in the paper's Figure 4, which I could not read as text **(unverified)**.
- Post-hoc analysis: accuracy could not be computed until at least 40 percent of the path was done, and the final accuracy was reached at about 66 percent. The authors conclude that the 10 s procedure could have stopped at about 7 s, and that the target only needs to cover the full range of both screen axes, not the whole screen.

**Application studies** (same paper, Table 1): an ATM-style circle target calibrated 20 of 20 users in 7.8 s with no interruption; a "shooting star" stargazing display calibrated 30 of 37 passers-by (81 percent) in a median 30.9 s; a waiting screen with floating words calibrated 13 of 14 users in 13.6 s on average without their awareness, but with lower accuracy because words are bigger than a dot.

**Limits the authors state.** The target should be as small as possible; a target that is too fast is hard to follow and one that is too slow defeats the correlation check; the path needs to cover both horizontal and vertical directions. They used only a high-end remote tracker and say the method "could work similarly" with off-the-shelf trackers, which is a claim, not a result.

### Vidal et al., UbiComp 2013 (confirmed real, related but different)

Melodie Vidal, Andreas Bulling and Hans Gellersen, "Pursuits: Spontaneous Interaction with Displays based on Smooth Pursuit Eye Movement and Moving Targets", UbiComp '13, pp. 439-448, DOI 10.1145/2493432.2493477 (bibliographic record: <https://www.mpi-inf.mpg.de/fileadmin/inf/bibtex/1935073.bib>; cited as ref. 25 in the Pfeuffer paper above). It is related but not a calibration paper. It selects a moving on-screen object by correlating eye motion with the object's motion rather than by estimating where the gaze lands, so it needs no calibration (the abstract as summarised in search listings of the authors' pages says this, and I could not open those pages directly; Drewes et al. 2018 below restate it from the full text). Calibration is what Pfeuffer later built on top of it. A short CHI 2013 extended abstract by Vidal, Pfeuffer, Bulling and Gellersen introduced it first (listed as ref. 26 in the Pfeuffer paper).

I could not open the full Vidal paper (the hosting sites returned errors), so I did not read its own speed, target-count and trajectory results **(unverified)**. The speed data below comes from a later paper that tested these questions directly.

### Drewes, Pfeuffer and Alt, ETRA 2019 (the fastest result found)

"Time- and Space-efficient Eye Tracker Calibration", ETRA '19, DOI 10.1145/3314111.3319818. Full text read from <https://www.medien.informatik.uni-muenchen.de/pubdb/publications/pub/drewes2019etra/drewes2019etra.pdf>.

- Method: the user follows a target circling once in 2 s (or 4 s). A linear regression on the pursuit data estimates a scale and offset to correct the gaze the tracker already reports.
- Hardware: Tobii IS4 Base laptop tracker, 60 Hz, 16 participants.
- Crucial assumption: the paper "assumes an eye tracker calibrated to a person but used by another person". The pursuit step corrects for the new user; it does not build the tracker's mapping from scratch.
- Time: each pursuit target was shown for 2.5 s (2 s speed) or 4.5 s (4 s speed), and the first 0.5 s was discarded. The nine-point comparison took 18 s (2 s per point).
- Accuracy (degrees, regression method, Table 2): 0.38 (4 s, small circle), 0.65 (2 s, small), 0.67 (4 s, large), 0.96 (2 s, large). The authors say "an accurate calibration has been established after 2 seconds", and also that the standard deviation is high, so "an accuracy of 1 to 2 degrees" is the safer planning figure. The nine-point baseline was better on accuracy and precision.
- A homography fit (a full projective correction) failed badly, with errors of about 1.7 to 7.5 degrees, so a correction with more parameters was worse than offset-plus-scale at this duration.

## 2. How fast, and along what path, can a target move

- **Speed range.** Drewes, Khamis and Alt (MUM 2018, DOI 10.1145/3282894.3282913, <https://www.medien.ifi.lmu.de/pubdb/publications/pub/drewes2018mum/drewes2018mum.pdf>), 15 participants on a Tobii IS4 laptop tracker, found correlation-based detection worked best at 6 to 16 degrees per second. It dropped for slower targets (below about 4 deg/s) because gaze noise swamps the motion, and for faster targets (above about 10 deg/s the detection is better if the target is compared with a delayed copy, because the eye lags by about 80 ms). They tested up to 25 deg/s. They cite older vision research giving a pursuit range of 5 to 20 deg/s.
- **Too fast turns into jumps.** The same paper quotes Esteves et al.: if a target is too slow "it becomes a fixation; if it is too fast it turns into repeated saccades".
- **Corners hurt.** Pfeuffer et al. report catch-up eye movements at the rectangle's corners that broke the correlation. Drewes et al. 2018 saw overshoot at the corners of square and diamond paths, with detection at 55 percent (8 deg/s) and 40 percent (16 deg/s) on a square, which is comparable to a circle at the lower speed and a little worse at the higher one. Circles avoid sharp direction changes, which is why Drewes 2019 and the Pfeuffer ATM study used them.
- **Short runs need speed, speed costs accuracy.** In the Pfeuffer study the 23.3 deg/s runs were the worst. In Drewes 2019 the slow, small circle was the most accurate of the 2 s and 4 s conditions.
- **Circle speeds in the 2019 study** are my arithmetic from the stated radii (4 and 9 degrees) and 2 s per turn: about 12.6 deg/s and 28 deg/s. The large one is above the range where Drewes 2018 found correlation detection reliable.

### Jumping target versus gliding target

I found no study that compares the two directly for calibration, so this is inference, not a finding.

- Standard fixed-point calibration is the jumping case. Drewes 2019 used 2 s per point; they drop the first 500 ms, and they cite work putting the initial target search and fixation at 362 ms (SD 119) on a simple screen. The WebGazer paper cites fixations averaging 200 to 500 ms. Nine jumps in under 2 s would leave about 220 ms per point **(my arithmetic)**, which is below those figures, so most of each dwell would be spent still travelling.
- A jump also cannot be verified. Pfeuffer's central benefit is that correlating with a smooth path shows the user really is attending. A jumping target has no path to correlate with, so a glance away goes undetected.
- A glide gives a continuous stream of samples that cover the screen, but needs the path to span both axes and avoid sharp corners.

## 3. Browser gaze libraries and their calibration

| Library | How it calibrates | How long | Reported accuracy | Status |
|---|---|---|---|---|
| WebGazer.js (Brown) | Self-calibrates from clicks and cursor movement; shipped demo has a 9-point click sequence | "about three clicks" for a reasonable calibration (Brown news); "click through 9 calibration points" in the site's example | 100-200 px (Brown news); 175 and 210 px for two regression models online, 4.17 deg vs a Tobii EyeX in-lab (IJCAI 2016) | Official maintenance ended 24 Feb 2026; "fully functional" but updates "no longer guaranteed" |
| WebEyeTrack (2025) | Few-shot on-device personalisation plus continuous click calibration | "as few as nine" samples; time **unverified** | 2.32 cm on GazeCapture; 7.24 cm after a 9-point test on the Eye of the Typer dataset, rising to 8.72 cm after 20 minutes | Open source, MIT |
| EMC-Gaze / EyeTrax (Dec 2026 preprint) | Per-session ridge fit on a 9-point grid; browser demo uses anchor points plus a straight-line pursuit | 9 targets; time **unverified** | 5.79 deg RMSE after 9-point calibration at about 100 cm, 33 sessions | Single-author preprint, not peer reviewed **(unverified status)** |
| EyeGestures | Calibration exists but the README gives no duration or points | not stated | none claimed | Open source, GPL-3.0 |
| Labvanced webcam eye tracking | Default 5 min fixation grid plus brief pursuit and head-movement tasks; 1 min and 8 min options | 1 to 8 min | 1.45 deg mean on a large grid task | Commercial, closed source |

Sources and notes:

- **WebGazer.js.** README: <https://github.com/brownhci/WebGazer>. Site and demo text: <https://webgazer.cs.brown.edu/>. Press release: <https://www.brown.edu/news/2016-06-01/eyetracker>. Paper: Papoutsaki et al., IJCAI 2016, <https://www.ijcai.org/proceedings/2016/540>. The paper's online study had 76 participants and its in-person study 4. The README says the current code "no longer corresponds" with the paper, and the site says MediaPipe Facemesh is now the default face model, so the paper's numbers describe an older WebGazer. The paper itself does not give a click count or time; the "three clicks" figure is the press release's. The README gives no accuracy numbers.
- **WebEyeTrack.** Davalos et al., arXiv 2508.19544, <https://arxiv.org/abs/2508.19544>; code <https://github.com/RedForestAI/WebEyeTrack>. The 2.32 cm figure is on GazeCapture, a phone and tablet dataset, so it is not comparable with a desktop screen **(my reading)**. The 7.24 to 8.72 cm and WebGazer's 7.79 to 11.62 cm are from the paper's cross-dataset test on Eye of the Typer, calibrated once with a 3x3 dot test. These are large errors in absolute terms; I did not find the screen size, so I cannot convert them to regions **(unverified)**.
- **EMC-Gaze.** Zhang, arXiv 2603.12388 v2 (3 Dec 2026), <https://arxiv.org/abs/2603.12388>. It uses pursuit mainly as training and evaluation data; the explicit 9-point grid is the calibration used for the headline number. Calibration time appears only as an axis in a figure I could not read **(unverified)**. The paper itself warns against comparing numbers across browser gaze papers because head-motion control and geometry differ.
- **EyeGestures.** <https://github.com/NativeSensors/EyeGestures>.
- **EyeTrax** (Python, 9-point default, also 5-point, Lissajous and dense-grid routines, no stated duration or accuracy): <https://github.com/ck-zhang/EyeTrax>.
- **Labvanced.** Kaduk et al., Behavior Research Methods 2023, <https://pmc.ncbi.nlm.nih.gov/articles/PMC11289017/>. Webcam at 30 Hz, 19 participants analysed; EyeLink 1000 gave 0.91 deg on the same task.
- **Peer-reviewed pursuit calibration for webcams (Saxena et al., ETRA 2022, DOI 10.1145/3517031.3529645).** The abstract says calibration with fixation plus smooth pursuit tasks pooled across three time points gave the best fixation accuracy, and a best overall accuracy of 2.58 (unit garbled in the page I could read, likely degrees) **(unverified)**. I could not open the full text, so I do not know how long its pursuit step took.

I did not find any browser library that advertises, let alone demonstrates, calibration under 2 seconds. I also did not exhaustively survey commercial products (GazeCloudAPI, RealEye and similar); the WebEyeTrack paper calls them closed-source with no transparent benchmarks **(unverified)**.

## 4. Correcting drift without asking for recalibration

- **Click and cursor self-calibration.** WebGazer assumes gaze is at the cursor when the user clicks, and updates its regression on each click and on cursor movement (IJCAI 2016 paper above). It still drifts. Davalos et al. report WebGazer's error rising 49 percent (7.79 to 11.62 cm) over a 20 minute session on typing and reading tasks, because clicks stop arriving, against a 20 percent rise (7.24 to 8.72 cm) for WebEyeTrack, which models head pose.
- **Online head updates.** WebEyeTrack includes "continuous clickstream calibration" (arXiv 2508.19544). EMC-Gaze describes updating its small ridge head with recursive least squares from click events while keeping the main model fixed (arXiv 2603.12388).
- **PACE** (Huang et al., CHI 2016, "Building a personalized, auto-calibrating eye tracker from user interactions") learns from interactions on a desktop. The WebGazer paper says it needs several hundred interactions to reach its accuracy. I did not read PACE itself **(unverified)**.
- **Pursuit as a cheap recalibration.** Drewes 2019 shows a 2 s circle can re-estimate offset and scale for a new user, which is the same operation that corrects drift. Khamis et al. (TextPursuits, UbiComp 2016, <https://www.medien.ifi.lmu.de/pubdb/publications/pub/khamis2016ubicomp/khamis2016ubicomp.pdf>) do this implicitly while the user reads gradually revealed text, correcting a tracker with an offset. Their text-based result was weaker: the best condition moved the gaze point closer to the target in 65 percent of cases, and the authors say its accuracy is lower than earlier pursuit calibration and explicit calibration.
- **Interruptions.** Pfeuffer et al. show calibration surviving a 3 s on-screen distraction (4.6 s of extra time) and an off-screen one (3 s extra), without restarting.
- **Saliency-based and saccade-based approaches** appear in the literature (Sugano and Bulling; SacCalib, arXiv 1903.04047), but I only saw them cited in search results and did not read them **(unverified)**.

## 5. Open questions this research does not settle

1. Can a pretrained in-browser gaze model plus a 2 second pursuit correction reach 3x3 region accuracy? No published test of that exact combination found.
2. How much accuracy is lost on a webcam at 30 fps, compared with the 60 Hz infrared trackers behind every fast result here?
3. Does a short glide (for example a circle or figure-eight) beat nine quick jumps for a webcam model? No comparison found.
4. What is the real calibration time in WebEyeTrack's and EMC-Gaze's browser demos? Not stated in text I could read.
5. Several of the strongest numbers (Pfeuffer's short runs, EMC-Gaze's calibration axis) live in figures that did not extract as text; they would need reading by eye from the PDFs.
