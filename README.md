

# Cerebellar battery (track changes for final version)

# Verbal fluency — (29 Nov 2026)

## Transcription is now optional and auto-detected
- At the end of a run the task checks whether WhisperX can be imported on that computer. If it can, the recordings are transcribed as before. If it cannot, transcription is skipped and the log says where the `.wav` files were left. Startup, screens, audio recording and the results CSV are identical either way, so the same code runs on both computers with nothing to edit.
- Why: WhisperX needs torch >= 2.5.1, and PyTorch publishes no macOS Intel (x86_64) build after 2.2.2, so it cannot be installed on the Intel Mac. Recordings made there are transcribed afterwards on the Apple Silicon Mac, so every participant is transcribed with the same model and the same settings.
- `TRANSCRIBE_AFTER_TASK` in `utils/config.py` is still the manual switch: `True` = transcribe if WhisperX is available (the default), `False` = never transcribe.
- New `requirements-intel.txt`: numpy, pygame and sounddevice only (macOS x86_64 / Python 3.12 wheels verified). `requirements.txt` is unchanged and still installs WhisperX.
- Nothing changed in the task itself: startup, screens, audio recording, the results CSV and the WhisperX settings (`medium`, cpu, int8, silero VAD, category / letter prompts) are untouched.

## Transcribing recordings made on another computer
- `src/core/transcribe_all.py` (new) transcribes every participant folder under a results root that has no transcripts yet, loading the Whisper model once for the whole batch instead of once per participant. From `src/`: `python -m core.transcribe_all` (default root `results/`), with `--root PATH` and `--overwrite`.
- `TRANSCRIBE_FROM_INTEL/` (new) is a portable kit: step-by-step instructions (`READ_ME_FIRST.md`), a launcher, and a `recordings/` folder. Copy the participant folders from the Intel Mac into `recordings/`, bring the kit to the Apple Silicon Mac and run `python transcribe_here.py` inside it. The launcher only locates the task's `src/` and calls the engine there, so the transcripts are produced by the same code as the automatic ones.
- `set_results_root()` in `utils/paths.py` (new) is what lets the transcription read and write a results folder outside the project.
- Participant folders must keep their original names. A recording is matched to its folder by name, so a folder renamed to `_v02` whose `.wav` files lack that suffix yields no recordings; `transcribe_all` now reports this instead of skipping it silently.

**Files changed:** `src/core/transcription.py`, `src/core/experiment_flow.py`, `src/utils/config.py`, `src/utils/paths.py`, `README.md`. **New:** `src/core/transcribe_all.py`, `TRANSCRIBE_FROM_INTEL/`, `requirements-intel.txt`.

# Clamp — (18 Nov 2026)

## Transition between trials and search phase
- The blank screen between trials was removed: the next trial starts right after the feedback. Pauses, messages and instruction pages are unchanged. `RESET_DELAY` was replaced by `CLAMP_RELOCATE_DELAY = 300` (ms).
- Hand position: inside a block, each trial starts with the virtual hand where the previous trial ended. `CLAMP_RELOCATE_DELAY` ms after the trial starts, the hand is moved to a random point 1–2 start radii from the start circle (only if the trial is still in the search phase). The first trial, the first trial after any screen (instructions, messages, 60 s pause, understanding question) and a restarted trial begin with the hand already next to the start.
- Cursor: hidden at the start of each trial. It becomes visible the first time the hand is within `vis_radius` (0.5 × D) and stays visible for the rest of the trial. The hold phase starts only when the cursor is visible and the hand is within `search_tol`.
- Help text: `SEARCH_HINT_TEXT` is shown 3 s (`SEARCH_HINT_DELAY`) after the last entry to the search phase. It no longer makes the cursor visible.

## Saved data (search)
- `search_time`: from the last entry to the search phase (trial start, or the last return from hold to search) to target onset. It includes the hold.
- New columns after `search_time`: `search_time_total` (trial start → target onset) and `search_hint` (1 if the help text appeared in the trial, 0 if not).
- Trajectory file: `time_ms` still counts from the trial start; movement onset is at `time_ms = search_time_total + reaction_time`.
- `search_time` has a different definition from earlier clamp files, so it is not comparable with them.

**Files changed:** `core/clamp.py`, `utils/config.py`, `utils/saves.py`.

## Hand angle (reverted to the crossing angle)
- `hand_angle` is again the hand direction at the first frame whose distance from the start exceeds D (the same angle used for the veridical endpoint cursor). `error` and `too_far` are computed from it.
- The circular mean over the move-phase frames within `[HAND_ANGLE_R_MIN_FRAC × D, HAND_ANGLE_R_MAX_FRAC × D]` is kept as a new extra column, `hand_angle_mean`, placed right after `hand_angle`.


# Clamp — (26 Oct 2026)

## Hand angle and error
- `hand_angle` is no longer the angle at one frame. It is the circular mean of the hand direction over the move-phase frames (reach and feedback; search, hold and target are excluded) whose distance from the start is inside `[HAND_ANGLE_R_MIN_FRAC × D, HAND_ANGLE_R_MAX_FRAC × D]` (`D` = start-target distance). Both values are in `utils/config.py` (0.75 and 1.25, provisional). A circular mean is used so that angles around 0° (e.g. 359° and 1°) average correctly.
- If no frame falls inside the window, the angle at the moment the hand reaches distance D is used and a warning is logged.
- The angle is 0–360°, 0° = +x axis, counter-clockwise positive (unchanged).
- `error` = `hand_angle` − `target_angle`, wrapped to [-180, 180) (+ = counter-clockwise, - = clockwise). Examples: target 0°, hand 120° → 120°; hand 240° → -120°.
- `hand_angle`, `error` and `too_far` are computed when the trial ends (the feedback frames are needed). `too_slow`, the knock sound and the endpoint cursor are still triggered at the moment the hand reaches distance D.
- The veridical endpoint cursor is drawn at the hand's angle at that moment (not at the averaged angle), so it is not delayed.
- Veridical feedback cursor (feedback_baseline): it is always at the real hand position (search, hold, reach); only the 50 ms endpoint is projected onto the target ring.

## Saved data (`utils/saves.py`)
**1. Results file**
- Removed all pre-processing: `hand`, `hand_flip`, `hand_m_avg`, `hand_res`, `hand_out_rm`, `baseline`, `adaptation`, together with `finalize_hand_variables()`, `HAND_MA_WINDOW` and `HAND_OUTLIER_SD`.
- Column order is now `… movement_time, hand_angle, error, hand_x_end, hand_y_end, start_time, end_time`.
- `hand_x_end`, `hand_y_end`: raw hand position (relative to the start, px, y positive = up) when the hand first reaches the target ring.

**2. Trajectory file**
- `hand_x`, `hand_y` renamed to `hand_end_x`, `hand_end_y` (real position of the mouse-controlled hand).
- New column `hand_angle`: instantaneous hand direction of each frame (0–360°); empty only if the hand is exactly at the start.
- Column order: `… trial_state, hand_angle, hand_end_x, hand_end_y, cursor_x, cursor_y`.
- `cursor_x`, `cursor_y`: cursor actually drawn in each frame (all trial states, including search and hold); empty when no cursor is drawn.

## Knock sound
- The synthesized knock was replaced by the sound of the original MATLAB task: `knock_short_quiet.mat` was converted to `resources/sounds/knock_short_quiet.wav` (stereo, 22500 Hz, 58 ms). The mixer is opened at `KNOCK_SAMPLE_RATE = 22500`.
- Trigger unchanged: movement time ≤ 500 ms, when the hand reaches distance D. If the file or the audio device is missing, the task runs silently and logs a warning.

## Unchanged
- `no_feedback_baseline` is kept in the code with 0 cycles (disabled). Final design: feedback_baseline (10 cycles) – clamp_demo (4 trials) – clamp (30 cycles) – after_effect, no feedback (5 cycles).

**Files changed:** `utils/config.py`, `utils/paths.py`, `utils/saves.py`, `core/clamp.py`. **New:** `resources/sounds/knock_short_quiet.wav`.

# ET — (20 Oct 2026)

## Scale
- Drawn at the screen center. All sizes are relative to the screen height, so the scale keeps the same proportions on any screen.
- Half bar length = 0.4 × screen height (`SLIDER_HALF_LENGTH` in `utils/config.py`). Changing this one value resizes the bar and the mouse range together.
- Bar: 20 px thick, opacity 0.3. After 10 s without mouse movement it flashes.
- Marks (20 px wide, 0.04 × height tall) at both ends and the center; labels above the bar (font size 0.04 × height, two-word labels on two lines).
- Tracker dot: diameter 0.025 × height, 2 px border.
- The video is centered exactly on the screen.

## Trackpad movement
- The mouse range is the length of the bar. The cursor stops at the ends of the bar and the dot follows it 1:1 (`core/mouseCordDot.py`; `clamp` limit is 1.0).
- Before, the mouse was measured over the full screen width, so participants had to move much further to reach the ends. Data from before this change is not comparable.

## Monitor
- The window opens on the main display (`DISPLAY_INDEX = 0` in `utils/config.py`). Set the external monitor as the main display on each computer.
- The first time the task runs, it saves the monitor measures in `config/monitor_reference.json` and shows them on screen (SPACE continues).
- On every later run the measures are compared with that file. If they differ, a screen shows both and asks: ESC to exit, SPACE to continue anyway, R to save the new measures as the reference (use R after changing the monitor).
- The refresh rate is empty because pygame 2.6.1 does not expose it.
- Each session writes its own log file, `logs/ET_<date>_<time>_<PID>.log`, with the system, displays, window size and pygame/SDL versions. The x/y of every video frame are also logged there at DEBUG level, so the console does not show them.
- Before the participant ID is asked, the task checks that every video and preview image listed in `resources/stimuli/stimPaths_Context_A.csv` exists. If any is missing, a full-screen message lists them and ESC exits.

## Saved data
Two files are saved in `results/` for each participant.

**1. Main file: `<PID>_ET_results_<date>.csv`** (a `_v02` suffix is added if the same ID is used again on the same day). One row per video; the columns marked "list" hold one value per video frame.
- `x_pos` (list): position on the scale, from -1 (left end) to 1 (right end); 0 is the center.
- `y_pos` (list): vertical cursor position, from -1 to 1 (not shown on screen).
- `frame_from_time` (list): video frame number estimated from the elapsed time (formerly `time`). It can repeat or skip numbers, so do not use it as a sample index.
- `time_ms` (list): real milliseconds since the video started, for each sample.
- `screen_w`, `screen_h`: real screen size in pixels when the row was saved.
- `refresh_hz`, `display_index`, `n_displays`: monitor refresh rate, display where the window opened, number of connected displays.
- `os`, `os_version`, `pygame_version`, `sdl_version`: computer and software used.
- `video_fps`: frames per second of the video.
- `n_samples`, `video_frames_expected`: video frames actually read and frames the video has.
- `duration_expected_s`, `duration_actual_s`: how long the video should last and how long it really took.
- `playback_ratio`: `duration_actual_s / duration_expected_s`. A warning is written in the log if it is outside 0.95–1.05 (video played too slow or too fast).

**2. Second file: `<PID>_ET_wide_<date>.csv`** (same `_vNN` suffix as the main file). One column pair per video, practice and test.
- `video_frame`: video frame number of each row, starting at 0 (position of the sample, in reading order).
- `<video>_arousal` (`y_pos`) and `<video>_valence` (`x_pos`), where `<video>` is the video file name without `.mp4`.
- Shorter videos are filled with empty cells.

## Calibration
`tools/calibration.py` measures how many pixels the cursor moves over a known physical distance. The task never runs it.
- Run it by hand when you change computer, monitor or pointing device, to check that the cursor travel is equivalent on every setup.
- Put two pieces of tape on the pad a known distance apart. From the `emotional_tracking` folder run: `python tools/calibration.py`
- Enter the computer name and the distance in cm. Then do 3 repetitions of each test; SPACE starts and ends each one: `lento` (about 3 s), `rapido` (about 0.5 s) and `borde` (push against the end of the bar for 3 s).
- Results go to `results/calibration/calibration_<computer>_<date>.csv`, plus one file with the x positions of each `borde` repetition. A summary is shown on screen at the end.

**Files changed:** `utils/config.py`, `utils/paths.py`, `core/stimulus.py`, `core/mouseCordDot.py`, `core/saves.py`, `core/practice.py`, `core/test.py`, `core/experiment_flow.py`, `ui/pygame_render.py`. **New:** `ui/monitor_check.py`, `tools/calibration.py`.



# ET — (12 Oct 2026)

- Instruction screens (`place_stim_img` in `core/stimulus.py`): base image now uses `contain` instead of `cover`, so text is no longer cropped on fullscreen.

# Template — (23 June 2026)

**macOS joystick lifecycle fix (`core/experiment_flow.py`):** Added a forced joystick subsystem reset at startup to prevent a macOS + SDL2 bug where the joystick appears detected (`get_count() == 1`, name readable) but `get_axis()` silently returns 0 and no axis events fire. The bug occurs when `pygame.init()` runs before macOS has finished releasing the IOHIDManager HID device handle from the previous session. Added `import time` and inserted the following block in `run()` immediately after `pygame.font.init()`:

```python
pygame.joystick.quit()   # release IOHIDManager handle
time.sleep(0.3)          # wait for macOS HID cleanup
pygame.joystick.init()   # fresh re-enumeration
pygame.event.clear()
_joy_deadline = pygame.time.get_ticks() + 2000
_joy_count = 0
while pygame.time.get_ticks() < _joy_deadline:
    for _ev in pygame.event.get():
        if _ev.type == pygame.JOYDEVICEADDED:
            _joy_count += 1
    if _joy_count > 0:
        break
    pygame.time.delay(20)
logger.info(f"Joystick subsystem ready, JOYDEVICEADDED events: {_joy_count}")
```

All new tasks built from the template will inherit this fix automatically. For existing tasks, apply the same change to their `src/core/experiment_flow.py`.

# SOC — (9 June 2026)

- Added `group_det` column next to `group` in `soc/src/core/saves.py`, and updated `group` to store abbreviated labels (`Pilot`, `Ctrl`, `Pat`, `NA`) derived from `cfg.GROUP`. The new `group_det` stores detailed labels (`Pilot`, `Control`, `CD`, `Stroke`, `Tumor`, `Other`, `NA`) via `_group_label()` / `_group_det_label()`.
- Updated SOC difficulty labels to match the CSV: `goal -> hard` and `miss -> easy`.
- Cleaned SOC stimulus pool by removing all videos/rows where `player_success` was different from `T` (i.e., `F` or `?`) from both `resources/stimuli/videos/` and `resources/stimuli/SOC_stimuli_info.csv`.
- Fixation display at 500 ms.
- Updated SOC trial timing so there is no extra ISI: videos now play fully, then freeze on the final frame only if no response was emitted, and the trial ends immediately once a response is made.


# Groups — (27 March 2026)

**`group` and `group_det` columns — all tasks (`saves.py`, 26 May 2026):**

Added a `group_det` column (next to `group`) across all 9 task saves.py files: `2d`, `3d`, `ccc`, `ccs`, `gss`, `ied`, `nBack`, `sd`, `template`.

The `group` column now stores an **abbreviated** label derived from `cfg.GROUP` (the numeric value entered in task start):

| `cfg.GROUP` | `group`  | `group_det` |
|-------------|----------|-------------|
| 1           | Pilot    | Pilot       |
| 2           | Ctrl     | Control     |
| 3           | Pat      | CD          |
| 4           | Pat      | Stroke      |
| 5           | Pat      | Tumor       |
| 6           | Pat      | Other       |
| (other/NA)  | NA       | NA          |

- **`group`**: coarse label — `"Pilot"`, `"Ctrl"`, or `"Pat"`.
- **`group_det`**: detailed label — distinguishes patient subgroups (`CD`, `Stroke`, `Tumor`, `Other`).
- Both values are computed by `_group_label()` / `_group_det_label()` 

# 3D — (26 March 2026)

**Constrained sequence generator + fixed test ID pools (`utils/stimuli.py`):**
- Replaced the previous sequence construction with pure rejection sampling over full-block permutations.
- Exact per-cell balance is preserved (angle x answer), and each candidate order must satisfy all of the following constraints:
    - max 3 consecutive trials with the same correct answer (`normal`/`mirrored`)
    - max 2 consecutive trials with the same rotation angle
    - max 2 consecutive trials with the same baseline figure (`item_id`)
    - first trial angle cannot be `150°`
- Added retry-based generation with `MAX_SEQUENCE_ATTEMPTS = 5000` per block.
- Final value justification: stress test with 1000 simulated participants (3000 blocks total) produced `fallback = 0.13%` and `extreme fallback = 0.00%`.
- Fallback policy:
    - after 5000 failed strict attempts, only the first-trial rule is relaxed
    - the other 3 constraints remain strict
    - if still unsuccessful after the relaxed pass, the code returns an unconstrained shuffle as an operational safeguard and logs an error
- Fallback logging is now detailed and includes:
    - `participant_id`
    - affected block (`practice`, `test1(A/B)`, `test2(A/B)`)
    - relaxed constraint (`R4_first_trial_not_150`)
    - attempts consumed

**3D stimulus ID assignment update (`utils/stimuli.py`):**
- Practice now uses IDs `13` and `14` (16 trials total).
- Test now uses a fixed 12-ID pool split into two 6-ID sets:
    - Set A: `1, 19, 23, 29, 39, 48`
    - Set B: `8, 21, 25, 30, 31, 43`
- Existing PID remainder counterbalancing is preserved:
    - remainder `1/2`: `test1 -> Set A`, `test2 -> Set B`
    - remainder `0/3`: `test1 -> Set B`, `test2 -> Set A`



# GSS — (28 April 2026)

**PID format fix (`experiment_flow.py`):** Block sequence assignment now extracts trailing digits from the PID using `re.search(r'\d+$', ...)`, so both `aa01` and `aa_01` correctly map to sequence index 1. Previously only PIDs with a `_` or `-` separator worked.

**Block sequence counterbalancing fix:**
- Corrected PID-to-sequence assignment from `% 16` to `% 12` in `experiment_flow.py`.
- There are 12 predefined block sequences; the correct cycle length is 12. The previous `% 16` produced wrong sequence assignments for participants with PID suffix ≥ 17 (e.g., PID 17 would get sequence 1 instead of sequence 5), breaking the counterbalancing design.

**New CSV columns for DDM analysis (`saves.py`, `test.py`, `goal_practice.py`):**

Added 8 columns to support a Drift Diffusion Model (DDM/HSSM) analysis 

| Column | Values | Purpose |
|---|---|---|
| `goal` | `speed` / `accuracy` | Goal type for the current interval |
| `block_type` | `fixed` / `varying` | Whether the block has a single goal or alternates |
| `congruency` | `congruent` / `incongruent` | Whether word and ink color match |
| `interval_index` | integer (1-based) | Interval number within the block |
| `interval_duration_ms` | integer (ms) | Total window length for the current interval |
| `time_in_interval_ms` | float (ms) | Time from interval onset to stimulus onset — DDM threshold predictor |
| `joy_word_dir` | direction string | Joystick direction for the color *word* (prepotent/Stroop response) |
| `error_type` | `correct` / `stroop_error` / `random_error` / `NA` | Trial outcome classification |

`error_type` is computed automatically by the new `_classify_error()` helper in `saves.py`:
- `correct` — response matches ink color direction
- `stroop_error` — incorrect response that matches the *word* direction (prepotent error; keep for DDM)
- `random_error` — incorrect response that matches neither (exclude from DDM)
- `NA` — no response recorded

**DDM filtering recipe:**
```python
df_ddm = df[
    (df['trial_type'] == 'test') &
    (df['error_type'].isin(['correct', 'stroop_error']))
]
```

**Bug fix in `test.py`:** `varying_test_1` and `varying_test_2` previously used `pairs.index((goal, duration))` to get the interval index, which would return the wrong index when duplicate durations exist in the pairs list. Fixed by switching to `enumerate(pairs, 1)`.

**RT precision fix (`test.py`, `goal_practice.py`):** `stim_t0 = pygame.time.get_ticks()` was previously captured *after* `_flush_input()` (which includes a deliberate `delay(1)`). Moved it to immediately after `pygame.display.flip()` so RT and `time_in_interval_ms` are anchored to the actual moment the stimulus appeared on screen, not 1-2ms later. The explicit `cfg.joy_response = None` still follows the flush, so no stale responses can leak in. Change applied to all 12 stimulus-display sites across both files (initial stim, fullscreen-toggle redraw, and after-response next-stim).

**Fullscreen resolution fix (`ui/pygame_render.py`):** `init_display` and `toggle_full_screen` now call `pygame.display.Info()` to read the monitor's native resolution before entering fullscreen, updating `cfg.SCREEN_W/H` accordingly.

**Caption fix:** Window title corrected from `"CCS"` to `"GSS"`.

**Files changed:** `utils/saves.py`, `core/test.py`, `core/goal_practice.py`, `ui/pygame_render.py`.

# Template — (28 April 2026)

**Native-resolution fullscreen fix (`ui/pygame_render.py`):** `init_display` and `toggle_full_screen` now call `pygame.display.Info()` to read the monitor's native resolution before entering fullscreen, updating `cfg.SCREEN_W/H` accordingly. Previously they used the fixed config values, which could produce a wrong-sized window on monitors with a different resolution, causing inconsistent stimulus scaling across machines. All new tasks built from the template will inherit this behavior automatically.

**Standardized fixation cross added to template:**
- `Fixation_Cross.png` has been added to `template/resources/stimuli/` and wired into `test.py` and `practice.py`.
- The cross is displayed using `fit_mode="contain"` so it always renders at a small, centered size regardless of screen resolution — no more full-screen cross.
- All new tasks built from the template will inherit this behavior automatically. If you're updating an existing task, copy `Fixation_Cross.png` from `template/resources/stimuli/` into your task's `resources/` folder and replace the `screen.fill(BLACK)` fixation line with `place_image(screen, FIXATION_CROSS_IMAGE, fit_mode="contain")`.

# 2D — (23 April 2026)

**2D task — Mapping hint overlay fix:**
- Removed `_draw_response_hint()` from `2d/src/core/test.py` and its two call sites in the trial render loop and fullscreen toggle redraw.
- The function drew black text ("D / normal", "K / mirrored") at screen center that was overlapping and smearing the white arrows already embedded in the new `1.png` / `2.png` mapping images, causing a dark smudge.

**Trial structure (`stimuli_conditions.py`):**
- 10 practice trials followed by three experimental blocks of 48 trials each (144 total).
- Each block contains 24 Normal + 24 Mirrored trials, 12 per letter, 20 positive + 20 negative + 8 zero-degree rotation angles.
- **Block A:** canonical random assignment — for each (letter, magnitude) pair, one sign (+ or −) is assigned randomly; both Normal and Mirrored conditions receive that same sign. 8 zero-degree trials (4 letters × 2 conditions).
- **Block B:** mirror of Block A — each (letter, magnitude, condition) gets the opposite sign from Block A. Its 80 non-zero trials are fully disjoint from Block A's 80. Zero-degree trials repeat (by design).
- **Block C:** condition-flip of Block A's rotated trials — same letter and signed angle as Block A, but Normal ↔ Mirrored swapped. Adds a 3rd repetition of the 8 zero-degree cells (new objects, not references to A/B). Block C's 40 rotated `(letter, angle, condition)` tuples are disjoint from Block B's; they are the complement of Block A's (same angles, opposite conditions).
- Constrained shuffle applied independently to each block: max run of 2 identical conditions and max run of 3 identical letters; first and last trial must not be 0°.
- Blocks are generated once per session and cached; PID parity determines the response-key version (even → Normal=k, odd → Normal=d).

**New CSV output columns (`saves.py`, `test.py`):**
- Added `letter`, `rotation_angle` (signed, e.g. −45), `rotation` (absolute value), and `stimuli_path` columns, inserted before `condition`.
- Renamed language value `'Espanol'` → `'Spanish'`.


# GSS — (27 March 2026)

-Stroop trials are generated with an equal probability (50/50) of being congruent or incongruent.
-Neither the color word nor the ink color can be repeated in two consecutive trials.

# How to ensure the results/ folder always exists in new tasks

# CCC — Full overhaul (9–10 March 2026)

# How to ensure the results/ folder always exists in new tasks

To avoid errors when saving CSV files if the `results/` folder doesn't exist, add the following line at the beginning of the `create_save()` function in the `saves.py` file of each task:
```python
RESULTS_DIR.mkdir(exist_ok=True)
```

This automatically creates the folder if it doesn't exist before saving the file, without affecting normal functionality or the naming/versioning logic of the results.

Place this command **before** any attempt to save the CSV file.

**Presentation time:**
- Single-task trials: 4000 ms
- Multi-task trials: 5000 ms

**Too Late! feedback:** Practice blocks now show "Too Late!" (instead of "Timeout!") when no response is given within the time window.

**New CSV columns (8 added after `condition`):** `list`, `color`, `class`, `case`, `congruency`, `switching`, `stim_repetition`, `stimuli`. For single-task trials these are computed from the stimulus filename at runtime; for multi-task trials they come directly from the pre-defined trial lists (sourced from the Excel spreadsheets).

**`condition` and `block` columns:** `condition` now stores `"single"` or `"multi"`. `block` stores positional labels (p1/b1/p2/b2/p3/b3/b4) that reflect the participant's actual task order as determined by their mapping.

**Mapping system expanded from 4 to 8 (2×2×2 counterbalancing):**

The mapping is derived automatically from the last digit of the participant ID (`digit % 8`, with 0 → 8).

| Mapping | Single-task order | Key side (left=…) | Multi-task block order |
|---------|-------------------|-------------------|------------------------|
| 1 | Phonetic → Orthographic | vowel / lower | List 1 → List 2 |
| 2 | Phonetic → Orthographic | consonant / upper | List 1 → List 2 |
| 3 | Orthographic → Phonetic | vowel / lower | List 1 → List 2 |
| 4 | Orthographic → Phonetic | consonant / upper | List 1 → List 2 |
| 5 | Phonetic → Orthographic | vowel / lower | List 2 → List 1 |
| 6 | Phonetic → Orthographic | consonant / upper | List 2 → List 1 |
| 7 | Orthographic → Phonetic | vowel / lower | List 2 → List 1 |
| 8 | Orthographic → Phonetic | consonant / upper | List 2 → List 1 |

Mappings 5–8 reuse the same instruction image folders as 1–4 (the multi-task instructions never reference block 1 or 2 by name). The block order swap happens at the trial-series level in `experiment_flow.py`. The `block` column in the CSV always records the presentation position (b3 = first multi-task experimental block shown, b4 = second), while the `list` column records which stimulus list (list1/list2) was actually used.

**Files changed:** `config.py`, `paths.py`, `pygame_render.py`, `single_tasks.py`, `multi_tasks.py`, `experiment_flow.py`, `saves.py`, `construct_trials.py`.

# ADMINISTRATOR SCREENS - language, group and session  (8 March, 2026)

Applied to all 6 tasks: **bmr, ccc, ccs, ied, nBack, sd**.

After the participant enters their ID in Admin_1, three new sequential screens are shown before proceeding to the hand preference question:
1. **Language** — Admin_Lan.png, press 1 (Spanish) or 2 (English), confirmation screen + ENTER
2. **Group** — Admin_Grp.png, press 1–6 (pilot/control/cd/stroke/tumor/other), confirmation screen + ENTER
3. **Session** — Admin_Session.png, press 1–9 (s1–s9), confirmation screen, ENTER

Files modified per task:
- `src/utils/paths.py` — added 20 new admin image path constants (`ADMIN_LAN`, `ADMIN_LAN_SPANISH`, `ADMIN_LAN_ENGLISH`, `ADMIN_GRP`, `ADMIN_GRP_1–6`, `ADMIN_SESSION`, `ADMIN_SESSION_1–9`)
- `src/utils/config.py` — added 3 runtime state variables: `LANGUAGE`, `GROUP`, `SESSION`
- `src/utils/saves.py` (or `src/core/saves.py` for SD) — added `"language"`, `"group"`, `"session"` columns to `COLUMNS` list and to the record dict, inserted after `"participant_id"`
- `src/ui/pygame_render.py` (or `pygame_renderer.py` for IED) — added `_await_one_of_keys()` helper and `record_language_group_session()` function; wired the call inside `get_participant_id()` after `cfg.PID` is set


# GENERAL CHANGES, PLEASE IMPLEMENT IN ALL TASKS (6 March, 2026)

**A. Reaction Time Measurement Correction:**
- **Problem:** The RT timer was started BEFORE the stimulus became visible on screen. In the original code, `phase_start_tick` was captured before the first `_draw_base()` and `pygame.display.flip()` cycle, causing a systematic error in all RT measurements.

- **Original timing sequence:**
  ```
  phase_start_tick = get_ticks()  (Timer starts here)
  Loop begins:
    poll() events                  
    _draw_base()                   
    pygame.display.flip()          (~8-16ms delay with vsync)
    Stimulus visible for first time (8-16ms after timer started)
  ```
  All RTs were inflated (sum of first poll + draw + flip cycle)

- **Corrected timing sequence:**
  ```
  _draw_base("stimulus")           (Display stimulus)
  pygame.display.flip()            (Vsync waits, stimulus visible)
  phase_start_tick = get_ticks()   (Timer starts here)
  phase_end_tick = start + duration
  Loop begins:
    poll() events                  (Response detection starts immediately)
    now_tick = get_ticks()
    RT = now_tick - phase_start_tick  (Accurate RT from stimulus visibility)
  ```
  - **Remeber to keep Vsync=1** It Synchronizes `pygame.display.flip()` with the monitor's refresh cycle (60Hz = 16.67ms intervals). This ensures the flip() command WAITS until the next screen refresh before returning, preventing "tearing" artifacts and guaranteeing the stimulus is displayed at a known time boundary.

- **Code change:**
  ```python
  # BEFORE (incorrect):
  phase_start_tick = pygame.time.get_ticks()
  while pygame.time.get_ticks() < phase_end_tick:
      poll()
      _draw_base()
      flip()  # Stimulus visible here, but timer started earlier
  
  # AFTER (correct):
  _draw_base("stimulus")
  pygame.display.flip()  # Vsync waits here, stimulus visible
  phase_start_tick = pygame.time.get_ticks()  # Timer starts AFTER visibility
  while pygame.time.get_ticks() < phase_end_tick:
      poll()
      
  ```

**B. Trial-by-Trial Input Source Detection and Column Segregation:**
- **Problem:** Previously, all responses were recorded in joystick columns (`joy_correct`, `joy_response`, `stimulus_joy_response`, `isi_joy_response`) regardless of whether keyboard or joystick was used. Keyboard columns (`key_correct`, `key_response`, `stimulus_key_response`, `isi_key_response`) remained empty even when keyboard was used.

The solution was to implemented trial-by-trial input source detection that automatically populates the appropriate columns based on the actual input device used:
  - *Keyboard trials:* Records in `key_*` columns with values "d" or "k"
  - *Joystick trials:* Records in `joy_*` columns with values "left" or "right"
-
- **Code change:**

```python
# motor.py - _register_first_response() function
def _register_first_response(phase_name, now_tick, phase_start_tick, joy_resp):
    # RT firts
    phase_rt = now_tick - phase_start_tick
    trial_input_source = cfg._input_source  # Captured simultaneously with RT
    
    if phase_name == "stimulus":
        # Column assignment happens AFTER RT capture
        if trial_input_source == "key":
            stimulus_key_response = "d" if joy_resp == "left" else "k"
        else:  # joystick
            stimulus_joy_response = joy_resp
        
        # RT assignment uses already-captured value (no added latency)
        stimulus_reaction_time = phase_rt
        reaction_time = phase_rt
```

```python
# motor.py - partResult dictionary construction
# Correct answer columns also populate based on trial input source
if trial_input_source == "key":
    key_correct_out = "d" if key_correct == pygame.K_d else "k"
    joy_correct_out = None
else:
    key_correct_out = None
    joy_correct_out = "left" if key_correct == pygame.K_d else "right"

partResult = {
    "key_correct": key_correct_out,
    "joy_correct": joy_correct_out,
    "stimulus_key_response": stimulus_key_response,  # Populated only if keyboard used
    "isi_key_response": isi_key_response,
    "stimulus_joy_response": stimulus_joy_response,  # Populated only if joystick used
    "isi_joy_response": isi_joy_response,
    "input_source": trial_input_source,  # "key" or "joy"
    # ... other fields ...
}
```

**C. Joystick Intermittent Failure Fix (macOS IOHIDManager HID lifecycle bug ONLY IN CCS):**

On macOS, SDL2 uses the IOHIDManager API to receive joystick axis events. When `pygame.quit()` is called at the end of a participant run, macOS begins tearing down the IOHIDManager HID device handle. If the next `pygame.init()` (next participant) opens the joystick before macOS completes the HID device lifecycle cleanup, SDL records the device as "open" (`get_count() == 1`, name readable) but the IOHIDManager IOHID callback is never re-registered. The result: `get_axis()` always returns 0, `JOYAXISMOTION` events are never generated. The device appeared fully functional in all logging but was silently producing no input data.

The symptom was timing-dependent: after a keyboard-only participant (joystick idle, axes at 0.0 the entire session), the SDL internal axis cache held stale 0.0 values, making the ghost-open device completely invisible. After a joystick participant (axes last seen at non-zero), the stale cache at least showed residual movement, which is why the bug was harder to trigger in some orderings.

- **Code change:**

Changes in `experiment_flow.py`:
```python
import time  # added

def run() -> None:
    pygame.init()

    # Force a full joystick subsystem cycle so macOS has time to complete the
    # IOHIDManager HID device lifecycle from the previous process/run.
    pygame.joystick.quit()     # explicitly tear down IOHIDManager handle
    time.sleep(0.3)            # wait 300ms for macOS HID cleanup to finish
    pygame.joystick.init()     # fresh re-enumeration via IOHIDManager

    # Wait for JOYDEVICEADDED — SDL's confirmation that IOHIDManager callbacks
    # are fully active and the device will deliver JOYAXISMOTION events.
    reset_joystick_cache()
    _joy_deadline = pygame.time.get_ticks() + 2000
    _joy_count = 0
    while pygame.time.get_ticks() < _joy_deadline:
        for _ev in pygame.event.get():
            if _ev.type == pygame.JOYDEVICEADDED:
                _joy_count += 1
        if _joy_count > 0:
            break
        pygame.time.delay(20)
    if _joy_count == 0:
        _joy_count = pygame.joystick.get_count()
```

**D. Joystick Movement Restrictions (Horizontal-Only Validation):**
- Implemented two-layer filtering system to prevent accidental up/down movements when hand is resting on joystick:

```python
# event_handler.py - _process_joystick() method
def _process_joystick(self) -> None:
    x = self._joystick.get_axis(0)
    y = self._joystick.get_axis(1)
    
    # Layer 1: Standard deadzone (prevents micro-movements)
    if abs(x) < cfg.DZ_X and abs(y) < cfg.DZ_Y:  # DZ_X = DZ_Y = 0.60
        return
    
    # Layer 2: Directional strength filter (prevents accidental verticals)
    if abs(x) < abs(y) * 0.7:  # Horizontal must be ≥70% of vertical strength
        return
    
    # Process only strong horizontal movements
    angle = (math.degrees(math.atan2(x, -y)) + 360) % 360
    if 180 <= angle < 360:
        self._state.option_1 = True  # Left
        cfg.joy_response = "left"
    elif 0 <= angle < 180:
        self._state.option_2 = True  # Right
        cfg.joy_response = "right"
```


# CCS (5 March, 2026)

**Directory Creation Fix:**
- Added automatic `results/` directory creation if it doesn't exist to prevent "No such file or directory" errors when saving CSV files. `RESULTS_DIR.mkdir(exist_ok=True)` added to `create_save()` function in each task's `saves.py`.
- Applied to CCS, IED, nBack, and SD tasks for consistency.

**Condition Variable Format:**
- Removed "-actual" suffix from condition variable for regular trials (e.g., "motor" instead of "motor-actual").
- Catch trials still use "-catch" suffix (e.g., "motor-catch") for proper identification.
- Modified in `saves.py`: `condition = f"{condition_task}{'-catch' if is_catch else ''}"`

**Practice Structure Simplification (Motor & Sensorimotor):**

All practice phases have been simplified to single continuous sessions:

**Motor Practice 1 (Blue Circles):**
- **Changed:** Single continuous 12-trial session (10 regular blue trials + 2 catch/no-go trials).
- **Removed:** Accuracy threshold checking and repeat loops - practice runs once regardless of performance.
- **Removed:** Intermediate instruction screens (6.png and 7.png).

**Motor Practice 2 (Red Circles):**
- **Changed:** Single continuous 12-trial session (10 regular red trials + 2 catch/no-go trials).
- **Removed:** Accuracy threshold checking and repeat loops - practice runs once regardless of performance.
- **Removed:** Intermediate instruction screens (16.png and 17.png).

**Sensorimotor Practice (Mixed Colors):**
- **Changed:** Single continuous 24-trial session (10 red trials + 10 blue trials + 4 catch/no-go trials).
- **Removed:** Accuracy threshold checking and repeat loops - practice runs once regardless of performance.
- **Removed:** Intermediate instruction screens (6.png and 7.png).


# SD (24 Feb, 2026)

**General changes:**
- Added a 'list' column (A/B) to results for stimulus set tracking.
- Timeout trials now record correct=0 and show expected joystick direction or key, with NA for responses.
- Fixed mapping logic: Mapping 1 (d/left=meaningful, k/right=meaningless), Mapping 2 (d/left=meaningless, k/right=meaningful).
- Results columns for key/joystick responses and correct answers now always match the mapping version.
- The code automatically fills key_* or joy_* columns depending on the input device used.
- The order of sentences in each block is sampled randomly from the CSV, not fully shuffled (the result is the same since I have 45 sentences available per block).
- SCREEN_WIDTH = 1280
SCREEN_HEIGHT = 720

- **Font Path Fix:** 

Resolved cross-platform font loading issues by migrating FONT definition from config.py to paths.py using pathlib.Path. Ensure proper path resolution on Windows and macOS

**Font Path Resolution:**
```python
# Before (config.py):
FONT = "resources\\OpenSans.ttf"  # Windows-only backslashes

# After (paths.py):
FONT = RESOURCES_DIR / "OpenSans.ttf"  # pathlib.Path auto-resolves separators
```

- **SD Mapping Background Implementation:** 

Added SD mapping images as backgrounds for target words. SD_Mapping_1.png or SD_Mapping_2.png are displayed based on the mapping version (cfg.MAPPING) during target word presentation. I also updated the position of the mapping in the Figma templates. 

- **Joystick Movement Restrictions:** 

Implemented horizontal-only input validation to prevent accidental up/down movements when hand is resting on joystick. I applied 2 filters: deadzone validation (abs(x) < 0.60 && abs(y) < 0.60) and directional strength requirements (horizontal movement must be ≥70% stronger than vertical component) to prevent tahta very inaccurate diagonal movements are recognized as answers. 

```python
def _process_joystick(self) -> None:
    x = self._joystick.get_axis(0)
    y = self._joystick.get_axis(1)
    
    # Layer 1: Standard deadzone (prevents micro-movements)
    if abs(x) < cfg.dz_x and abs(y) < cfg.dz_y:
        return
    
    # Layer 2: Directional strength filter (prevents accidental verticals)
    if abs(x) < abs(y) * 0.7:  # Horizontal must be ≥70% of vertical strength
        return
    
    # Process only strong horizontal movements
    angle = (math.degrees(math.atan2(x, -y)) + 360) % 360
    if 180 <= angle < 360:
        self._state.option_1 = True  # Left
    elif 0 <= angle < 180:
        self._state.option_2 = True  # Right
```

# IED (Feb 18, 2026)

- **Stimulus Assignment Fix:** 

Corrected stimulus consistency across phases P3 (CDS), P4 (CDO), and P5 (CDR) to maintain proper rule sequence. P3-P4 now use the same correct stimulus, while P5 reverses back to P1's stimulus.

- **Phase Naming Update:**

Updated internal phase names to standard abbreviations: P3=CDS (Compound Discrimination Separated), P4=CDO (Compound Discrimination Overlapped), P5=CDR (Compound Discrimination Reversal), P6=IDS (Intra-Dimensional Shift), P7=IDR (Intra-Dimensional Reversal), P8=EDS (Extra-Dimensional Shift), P9=EDR (Extra-Dimensional Reversal).

- **Force Quit Improvement:**

Modified the 50-trial force quit mechanism to transition to the thank you screen instead of abruptly terminating the experiment.

- **Response Validation:**

Implemented validation to ignore responses to empty quadrants. Only responses to actual stimulus positions (correct or incorrect) are now recorded as valid trials.

- **Stimulus Feature Decomposition:**

Added 8 new columns to CSV output for attention modeling (Talwar et al., 2024 approach): `correct_shape`, `correct_line`, `incorrect_shape`, `incorrect_line`, `chosen_shape`, `chosen_line`, `unchosen_shape`, `unchosen_line`. This enables computational analysis of attention allocation during dimensional shifts.


## 1. General Changes - Implemented for all tasks (February 3, 2026)

- **Hand Preference Question:** 

Replaced the question regarding the less affected hand with "Which hand will the participant use to respond?". The answer to this question must be saved in the used_hand column of the output CSV.

- **Filename Formatting:** 

The output CSV filename now includes the date in YYYY_MM_DD format.

Example: For participant ctrl01, the generated results file will be: ctrl01_nBack_results_2026_02_03.csv.

- **Overwrite Protection (Versioning):**

 If the same participant ID is used more than once on the same date, the output CSV is not overwritten. Instead, a version suffix (_v02, _v03, etc.) is appended after the date for subsequent runs (same convention in all tasks). The participant_id column keeps the original ID.

-First run: ctrl01_nBack_results_2026_02_03.csv

--Second run: ctrl01_nBack_results_2026_02_03_v02.csv

Third run: ctrl01_nBack_results_2026_02_03_v03.csv

- **Task Column:**

 Added a new column named task at the beginning of the output CSV, containing the name of the specific task being executed.

- **End Screen:** 

The final screen ("Thank you for your participation") will now close the experiment upon pressing the spacebar or after 10 seconds have elapsed, whichever occurs first.

- **Vsync. Warning on RT accuracy:**

Due to the 60Hz monitor refresh rate, there is a potential ~16ms lag between the software command and the actual stimulus display. To correct this, I have enabled V-Sync (vsync=1). This ensures pygame.display.flip() waits for the screen refresh before starting the timer (trial_start), synchronizing the code with the visual output. Without V-Sync, our timing would start prematurely.

I did this in the init_display function. Let’s keep it this way for all tasks, please.

- **Task Duration Tracking:**

Added automatic calculation and logging of total task completion time. The system now displays the total duration in minutes and seconds in the console when the task ends. 

**Location in code:**
- File: `nBack/src/core/experiment_flow.py`
- Function: `run()` (at the end, just before `pygame.quit()`)
- Lines: Added after line 290

**How it works:**
1. At the start of the experiment (line 137), the system records the start time: `cfg.START_TIME = datetime.datetime.now().isoformat()`
2. At the end of the task, the code calculates elapsed time:
   - Converts `cfg.START_TIME` back to a datetime object
   - Subtracts it from the current end time
   - Converts the result to minutes (total_seconds / 60)
3. Logs two messages to the console:
   - `Task completed successfully!`
   - `Total task duration: X.XX minutes (Y seconds)`

**Code implementation:**
```python
# Calculate and display total task duration
end_time = datetime.datetime.now()
start_time_obj = datetime.datetime.fromisoformat(cfg.START_TIME)
total_duration = end_time - start_time_obj
total_minutes = total_duration.total_seconds() / 60

logger.info(f"Task completed successfully!")
logger.info(f"Total task duration: {total_minutes:.2f} minutes ({int(total_duration.total_seconds())} seconds)")
```

**To reproduce this in other tasks:**
1. Ensure `datetime` is imported at the top of the file: `import datetime`
2. The task must already record `cfg.START_TIME` at startup
3. Add the above code block at the very end of the `run()` function, just before `pygame.quit()`

Example console output: `Total task duration: 23.45 minutes (1407 seconds)`

## 2. N-Back Updates (February 3, 2026)

- **Fixation Cross:** 

Added a fixation cross during the Inter-Stimulus Interval (ISI).

- **Fixed Timing (Jaeggi et al., 2010):** 

The stimulus (500 ms) and the fixation cross (2500 ms) now remain on screen for their full duration, even if a response is registered. Pressing the spacebar does not interrupt the display of these elements.

- **Smart Feedback Timing:**

Immediate feedback: Triggered when the participant responds (any time within the 3000ms window).

Delayed feedback: Displayed when there is no response to targets (appears in the last 500ms of the 3000ms window).

Maximized response opportunity: Full 3000ms uninterrupted response time allowed for missed targets.

Standard feedback duration: Set to 500ms for optimal visibility.

**Joystick Input Handling:**
- Updated joystick input handling in CCS to align with SD task behavior.
- All responses, whether from the keyboard or joystick, are now recorded as joystick responses.
- Refactored `motor.py` trial loop to use a single `EventHandler` per trial and ensure consistent input handling.

**Key Code Changes for Joystick Handling:**

- **motor.py**:
```python
# Refactored trial loop to use a single EventHandler per trial
# Ensures consistent input handling for both keyboard and joystick

def run_trials(trials):
    for trial in trials:
        event_handler = EventHandler()
        while not trial.is_complete:
            event_handler.process_events()
            trial.update(event_handler)
```

- **sensorimotor.py**:
```python
# Directly uses the updated run_trials function from motor.py
from motor import run_trials

def execute_sensorimotor_trials():
    trials = generate_trials()
    run_trials(trials)
```

- **event_handler.py**:
```python
# Unified handling of keyboard and joystick inputs
# All responses are recorded as joystick responses

def process_events(self):
    for event in pygame.event.get():
        if event.type == pygame.KEYDOWN:
            self.joystick_response = map_key_to_joystick(event.key)
        elif event.type == pygame.JOYBUTTONDOWN:
            self.joystick_response = event.button
```

These changes ensure that all responses, regardless of input device, are treated as joystick responses and recorded consistently.
