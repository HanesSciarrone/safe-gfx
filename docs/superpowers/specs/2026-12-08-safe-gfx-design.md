# safe-gfx — Design

Date: 2026-12-08
Status: Draft, pending approval

## Glossary

| Term | Meaning |
|---|---|
| **Library developer** | The team that writes safe-gfx and produces the certification kit. |
| **Integrator** | The engineering team at a company that builds safe-gfx into its product (e.g. a patient-monitor firmware team). Implements the porting interfaces, fills in the build configuration header, builds the screens, and certifies its device using the kit. |
| **End user** | The person using the finished device (nurse, doctor, pilot). Never interacts with the library directly. |

## 1. Intent

safe-gfx is a C++ embedded graphics library, built for safety-critical products.
 It is offered to **other teams** who build certified
aviation and medical devices. The library itself is not certified (certification
applies to a whole system); it is delivered as **certifiable**: source code plus a
**certification kit** (requirements, design, verification results, coverage,
traceability, safety analysis) that integrators fold into their own certification.

The certification kit is as much the product as the code.

Version 1 targets **patient monitors**.

## 2. Goals

- Run on any MCU/CPU: hardware is reached only through integrator-implemented interfaces.
- Run under any RTOS, or bare metal: the RTOS is reached only through a small interface.
- Thread-safe under an RTOS.
- Software rendering always available; an optional GPU backend implemented by the
  integrator through a defined interface.
- No dynamic memory after initialization.
- Deterministic rendering with a bounded, measured worst case.
- Every public and private function documented and traced to a requirement.
- Development process meeting **DO-178C / ED-12C DAL A** objectives; evidence mapped
  to **IEC 62304 Class C** for medical integrators.
- Small footprint: runs on a Cortex-M4 with 256 KB RAM.

## 3. Non-goals (v1)

- Runtime creation/destruction of widgets.
- Anti-aliasing, gradients, transparency beyond simple blending, rotation, scaling.
- Vector fonts or runtime font rasterization.
- Animations beyond alarm flashing and waveform sweep.
- Trend graphs, scrolling containers beyond the menu list, on-screen keyboard.
- Runtime screen rotation.
- Being "certified" as a standalone product.
- The PC simulator as certified code (development aid only).

## 4. Anti-goals (failure even if it works)

- The screen can show a value different from the one the application actually uses
  (hazardously misleading information).
- Any code path that allocates, recurses, or loops without a static bound after init.
- Code in the delivered build that does not trace to a requirement (dead or
  unreachable code).
- Software-renderer output that differs between platforms for the same inputs.
- A frozen or stale screen that goes undetected.
- Integration effort so large that the certification kit is unusable.

## 5. Constraints

### 5.1 Process
- DO-178C DAL A objectives: high-level requirements (HLR) → low-level requirements
  (LLR) → code → tests, with bidirectional traceability at each step.
- 100% statement, decision and MC/DC structural coverage of delivered code.
- Independent review of requirements, design, code and tests.
- Changes after baseline follow a controlled change process (problem report →
  impact analysis → requirement update → re-verification).

### 5.2 Language and coding standard
- C++17, restricted to **MISRA C++:2023**.
- No exceptions, no RTTI, no recursion, no `new`/`delete` after init, no standard
  library containers that allocate.
- Abstract classes (virtual functions) are allowed for the porting interfaces.
- Templates kept minimal (each instantiation must be covered by tests).
- All loops statically bounded.
- Errors are returned as status codes.

### 5.3 Hardware
- Minimum target: Cortex-M4, 256 KB RAM. RAM may be internal or external; the
  library does not distinguish (integrator supplies memory regions).
- Target may or may not have an FPU.
- Color format RGB565, RGB888 (24-bit packed) or ARGB8888, selected **at build
  time**; only the selected format is compiled in.
- Screen resolution is provided by the integrator at init. The integrator sets a
  maximum width/height in the build configuration header; it must not exceed the
  library ceiling (tentatively 4096 × 4096, fixed by the fixed-point format chosen
  in Phase 1), or the build fails. Init fails if the given resolution exceeds the
  configured maximum. All loops are bounded by the configured maximum.
- Rendering is pure software by default. If the MCU has graphics hardware and the
  integrator provides a draw-backend driver for it, the library uses it.

### 5.3a Performance
- Goal: up to **60 fps** (≤ 16.7 ms per frame) where the hardware allows. The library
  cannot promise a frame rate for every MCU/resolution; instead:
  - the kit reports measured worst-case frame times for each reference
    configuration;
  - the library exposes per-frame timing and reports **frame overrun** through the
    fault hook, so integrators can verify their own budget.
- The frame period is set by the integrator at init.

### 5.4 Footprint (targets, to be measured)
- Code: ≤ 64 KB for core + primitives + v1 widgets.
- Library RAM excluding integrator-supplied buffers: a few KB.
- Measured on a real Cortex-M4 build each release.

## 6. Approaches considered

| Approach | Summary | Trade-offs | Decision |
|---|---|---|---|
| **A. Widget tree, frozen after init** | Application builds screens from widget objects at init, allocated from static pools. Afterwards structure is locked; only values/visibility change. Library tracks dirty areas and redraws them. | Familiar widget-based model, efficient on M4, menus/focus natural. More internal state; determinism shown by bounding/measuring worst case (full-screen redraw). | **Chosen** |
| B. Immediate mode | Application issues draw calls every frame; no widget state. | Tiny, constant work per frame. Full redraw every frame is tight on M4; menus/focus/input move into every integrator's application, which they must certify. | Rejected |
| C. Constant data-table screens (ARINC 661 / SCADE style) | Layout defined as read-only data; only values change. | Zero RAM for structure, easy audit. Less flexible; a generator tool needs DO-330 qualification unless output is independently verified. | Rejected for v1; A's structure may later be expressible as const data |

The library developer chose A as recommended.

## 7. Architecture

### 7.1 Layers

```
+-------------------------------------------------------------+
| Application (integrator)                                    |
+-------------------------------------------------------------+
| Widgets: label, numeric, waveform, alarm banner, button,    |
|          icon, list/menu, value editor, confirm dialog,     |
|          screen manager                                     |
+-------------------------------------------------------------+
| Core: object pools, widget tree, dirty-area tracking,       |
|       focus/input dispatch, message queue, timing, integrity|
+-------------------------------------------------------------+
| Drawing primitives: fill rect, line, polyline, bitmap text, |
|       image blit, clipping, fixed-point math                |
+-------------------------------------------------------------+
| Draw backend: software (always present) | GPU (integrator)  |
+-------------------------------------------------------------+
| Porting interfaces: display, draw backend, RTOS, input      |
+-------------------------------------------------------------+
```

### 7.2 Memory
- Integrator passes memory regions at init: strip buffer(s), and a working-memory
  region carved into fixed pools (widgets, dirty areas, queue entries).
- Pool sizes come from a build-time configuration header.
- If regions are too small, **init fails** with a status code; never at runtime.
- After init returns, no allocation occurs anywhere in the library.

### 7.3 Rendering
- **Strip rendering** is the single code path: the screen is rendered in horizontal
  strips into an integrator-supplied buffer. A full-screen buffer is the case where
  strip height = screen height.
- Dirty-area tracking: changed widgets mark rectangles dirty; only dirty regions are
  rendered per frame. Dirty-area list is bounded; on overflow, the whole screen is
  marked dirty (which is the worst case already bounded).
- **All internal math is fixed-point** regardless of FPU presence, giving bit-exact
  output across platforms and one code path for coverage.
- The library contains no floating-point operations. The integrator may use the FPU
  in application code and pass values to the library as integers or fixed-point.
  The library must build and link under both soft-float and hard-float ABIs;
  reference configurations include a Cortex-M4F hard-float build. Floating-point
  support inside the library may be added in a later version as a separate build
  option with its own verification evidence, if a feature needs it (e.g. rotation
  or anti-aliased curves).
- Rendering is driven by the GUI task calling a `process()`-style function each frame
  period; the library takes time from the RTOS tick interface.

### 7.4 Determinism
- Worst-case render time = full-screen redraw of the most complex screen; measured on
  target and reported as part of the kit.
- All loops bounded by screen size, pool sizes, or build-time constants.
- Per-frame work bounded: queue drained up to a fixed maximum per frame.

### 7.5 Threading
- Exactly one **GUI task** owns the widget tree; all widget state is touched only
  from it.
- Other tasks (sensors, alarm logic) send value updates and input events through a
  **fixed-size, non-blocking queue**. A full queue returns an error to the sender
  (and is reported through the fault hook); it never blocks.
- Posting to the queue is allowed **from interrupt handlers**. The RTOS interface
  provides an ISR-safe post; the bare-metal reference uses a short, bounded
  interrupt-disable critical section.
- No locks guard the widget tree → no priority inversion or deadlock there. The
  mutex is only used inside the queue implementation if the RTOS queue is not
  directly used.

### 7.6 Data ownership
- **The library displays values; it never owns them.** The application holds the
  authoritative value (e.g. an alarm limit). Widgets render what the application
  sends. User edits are sent back to the application as **requests**; the
  displayed value changes only when the application sends the committed value back.

## 8. Porting interfaces (implemented by the integrator)

All are abstract C++ classes with minimal methods. Reference implementations ship
with the library.

| Interface | Responsibility | Reference implementation |
|---|---|---|
| Display | Send a rendered strip to the panel; read back a pixel region (from framebuffer or display controller) for render verification; optional backlight/contrast hook; report flush completion. | PC simulator (dev only), one Cortex-M4 board |
| Draw backend | Fill rectangle, copy image, blend. Each op may return "not supported" → software fallback. | Software renderer (always present, also the verification oracle for GPU output) |
| RTOS | Queue (task and ISR-safe post), mutex, tick count. | Bare-metal, plus one RTOS (builder's choice, e.g. FreeRTOS) |
| Input | Deliver touch points, key presses, rotary-encoder steps into the queue. | PC simulator, M4 board |

GPU backend exactness: fill and copy must be bit-exact with the software renderer;
blend may differ within a tolerance the integrator declares and verifies against
the software renderer. Integrators needing bit-exact output leave blend to software.

Volume and contrast are not graphics: the library draws the controls, the integrator's
hardware layer applies the values.

## 9. Widgets (v1)

Selected from the reference patient-monitor screen; each must be needed there.

| Widget | Behavior |
|---|---|
| Label | Static text, bitmap font. |
| Numeric value | Large digits, units, color change on alarm-limit state supplied by app. Data timeout: if no update within an app-set period, shows a defined invalid look ("---"). |
| Waveform | Sweep mode with erase bar; samples pushed by app via queue; bounded sample buffer. Data timeout: if samples stop, shows a defined "no data" state. |
| Alarm banner / indicator | Priority colors and flash rates per IEC 60601-1-8; deterministic flash timing from library tick. |
| Button | Pressed/focused states; touch or knob/key activation. |
| Icon / image | Constant image data. |
| List / menu | Vertical list, focus highlight, scroll within bounded item count. |
| Value editor | Adjust number within app-given min/max/step via knob or up/down; result sent as request. |
| Confirm dialog | Two-step change → confirm for patient-critical settings. |
| Screen manager | All screens built at init; switching changes visibility only. |

Reference screens:

```
Main monitor
+-----------------------------------------------+
| ! HIGH PRIORITY: SpO2 LOW        12:04  Bed 3 |  alarm banner
+-----------------------------------+-----------+
| ECG II  /\_/\___/\_/\___/\_       | HR    72  |  waveform + numeric
+-----------------------------------+-----------+
| Pleth   ~~~~~~~~~~~~~~~~~~        | SpO2  88  |
+-----------------------------------+-----------+
| Resp    ~~~~~~~~~~~~~~~~~~        | RR    16  |
+-----------------------------------+-----------+
| [Silence]  [Alarms]  [Trends]  [Menu]         |  buttons
+-----------------------------------------------+

Settings menu
+-----------------------------------------------+
| Settings > Alarm limits                       |
+-----------------------------------------------+
| > HR high            120 bpm                  |  list with focus
|   HR low              50 bpm                  |
|   SpO2 low            90 %                    |
|   Alarm volume         6                      |
|   Contrast             8                      |
+-----------------------------------------------+
| [Back]                       [Edit]           |
+-----------------------------------------------+
```

## 10. Safety features

- **Strip CRC:** library computes a CRC per rendered strip and exposes it, so the
  integrator can compare against display-controller readback or expected values.
- **Render verification of critical widgets:** the integrator marks individual
  widget instances as *critical*. This is available for **label, numeric value and
  alarm banner** (text-bearing widgets). For each critical widget, after its pixels
  are output, an independent checker reads back the widget's pixel region through
  the Display interface and compares each glyph cell's CRC against reference CRCs
  precomputed offline by the font converter, for the text/value the application
  sent. A mismatch (wrong digit, wrong position, corruption) is reported through the
  fault hook. The checker shares no drawing code with the renderer. Verification time
  counts toward the frame budget. Non-text widgets (waveform, icon, button, list)
  are not verified in v1.
- **Frame counter / heartbeat:** increments per completed frame so the integrator's
  monitor can detect a frozen display.
- **Stale data per widget:** numeric and waveform widgets enforce data timeouts
  (section 9), covering a sensor/application task that stops updating.
- **Safe-state screen:** a constant pre-rendered image pushed **directly through the
  Display interface**, bypassing the widget tree and renderer, so it still works if
  the library's rendering has failed.
- **Defined error behavior:** every public function returns a status; invalid inputs
  yield a defined error, never undefined behavior; a fault hook notifies the
  application.
- **Value echo:** see 7.6.

## 11. Fonts and images

- An offline converter produces constant C++ arrays (bitmap fonts, images), plus a
  reference CRC per glyph per supported color format, for render verification
  (section 10).
- Converter output is verified by tests that render glyphs/images and compare to
  reference, so the tool does not require DO-330 qualification.
- The converter is not delivered as certified code.
- Text: UTF-8 input; any left-to-right script that needs no shaping (Latin, Greek,
  Cyrillic, CJK as plain bitmaps). Glyph subsets chosen at conversion time to fit
  the footprint. No right-to-left or complex shaping (Arabic, Hebrew, Indic) in v1.

## 12. Verification

- **Host (PC):** unit tests; pixel-exact golden-image comparisons (possible because
  of fixed-point math); MC/DC coverage measurement; MISRA static analysis in CI.
- **Target (Cortex-M4):** timing (worst-case frame), footprint (code/RAM), and
  integration tests with the reference ports.
- GPU backends verified by comparing output against the software renderer.
- **Certification credit:** the same requirements-based test suite is built for host
  and target; target results (reference compiler: GCC arm-none-eabi, reference M4
  board) are the credited evidence; host runs are for development speed.
- **Configurations:** the kit's evidence covers a defined set of reference
  configurations (each of RGB565, RGB888, ARGB8888, with documented resolution,
  pool and strip sizes; soft-float and Cortex-M4F hard-float builds). The test
  suite ships re-runnable, so an integrator who changes the configuration header or
  compiler re-runs it to produce evidence for their own build.

## 13. Documentation and traceability

- **Doxygen** for API and internal documentation; every public and private function
  documented with purpose, parameters, return/status, pre/post-conditions, and its
  **requirement ID(s)**.
- Requirements kept as text files in the repository with stable IDs, so trace
  matrices can be generated.

## 14. Phases

0. **Process setup:** plans (software development, verification, configuration
   management, quality assurance), coding standard, requirement templates,
   CI with static analysis and coverage.
1. **Core:** memory pools, fixed-point math, strip renderer, primitives, porting
   interfaces, bare-metal + M4 port, PC simulator.
2. **Widgets:** the ten v1 widgets and the two reference screens.
3. **Safety features and certification kit:** CRC, render verification of critical
   widgets, heartbeat, safe-state screen,
   trace matrices, coverage reports, timing/footprint reports, IEC 62304 mapping.

## 15. Left to the builder

- Directory layout, build system, test framework, naming conventions.
- Choice of reference RTOS and reference M4 board.
- Choice of static analysis and coverage tools (noting qualification cost).
- CRC polynomial and fixed-point format(s).
- Internal data structures for pools, dirty areas, and the widget tree.
- Requirement tool/format, provided IDs are stable and traceable.

## 16. Open items (to be resolved under change control)

- Licensing model (open source vs commercial).
- Exact IEC 60601-1-8 alarm colors and flash frequencies (to confirm against the
  standard before writing requirements).
- Compilers used by target integrators (C++17 support in qualified compilers).
- Which reference configurations (resolution, MCU clock) can actually reach 60 fps
  in pure software: known only after Phase 1 measurements.
- Reference glyph CRCs assume a fixed foreground/background color per critical
  widget; if critical text must render over varying backgrounds, the verification
  scheme needs revisiting.
