---
sidebar_position: 7
---

# Playback Performance & Image Stream Diagnostics

The visualization interface includes a **Performance analysis** sidebar and an inline **Playback diagnostics** section inside Image panel settings. Use them to diagnose playback stutter, frame lag, slow seeks, and H.264 / H.265 bitstream issues.

:::info About the former "Frame Rate Optimization" option
The legacy bottom-right **Frame Rate Optimization** preset selector (60 / 30 / 10 fps) has been removed. Use the diagnostic tools below to identify bottlenecks. When a recording is served via a shard manifest with multiple profiles, use the top-bar profile selector to switch resolution tiers or raw data.
:::

## Opening Diagnostics {#open-diagnostics}

Diagnostics are collected passively during playback and can be viewed in two places:

### Option 1: Right Sidebar — Performance Analysis (Global View) {#performance-sidebar}

1. Click your avatar in the top-right corner and open **Settings → General**.
2. Check **Show performance analysis sidebar**.
3. Open the right sidebar and switch to the **Performance analysis** tab.

<!-- TODO(screenshot: SC-16): i18n/en/docusaurus-plugin-content-docs/current/viz/img/7-performance-sidebar.png — English UI of the Right Sidebar "Performance analysis" tab showing global playback metrics, topic/finding filters, keyframe warning threshold, per-topic/per-panel metrics, findings list, and blue timeline range highlight on hover -->

### Option 2: Image Panel — Playback Diagnostics (Per-Panel View) {#image-panel-diagnostics}

No global toggle is required. Select any [Image panel](./4-panel/5-image-panel.md) and expand the **Playback diagnostics** section at the bottom of the panel settings tree (below **Custom layers**) to inspect live status and findings scoped to that panel and image topic.

<!-- TODO(screenshot: SC-06): i18n/en/docusaurus-plugin-content-docs/current/viz/img/4-5-image-playback-diagnostics.png — English UI of the collapsed/expanded "Playback diagnostics" section below "Custom layers" in Image panel settings -->

## Global Playback Metrics {#global-playback-metrics}

The **Playback** section at the top of the Performance analysis sidebar refreshes every 500 ms:

| Metric | Description |
| :--- | :--- |
| **Target / actual speed** | Configured playback speed vs. measured effective speed over continuous playback windows. An actual speed persistently below target indicates network, decoding, or main-thread bottlenecks. |
| **Delivered message throughput** | Live rate of messages delivered to panels (Mb/s). |
| **Main-thread timer delay** | Browser main-thread scheduling lag (ms). High values usually point to heavy UI rendering, user scripts, or canvas/DOM work. |
| **Buffering** | Whether the player is currently in the `BUFFERING` state. |
| **Slowest latest seek** | The topic, panel ID, and latency (ms) of the slowest panel in the most recent seek. |

## Filters and Warning Threshold {#filters-and-threshold}

- **Topics** (sidebar only): Show all observed image/video topics or filter to a single topic.
- **Finding type** (sidebar and Image panel): Filter history to all findings or one of the 9 categories below.
- **Warn above keyframe interval** (sidebar only): Choose `0.5 s`, `1 s` (default), `2 s`, `5 s`, or `10 s`. Keyframe gaps exceeding this threshold are flagged as **Long keyframe interval** findings.

## Per-Topic and Per-Panel Metrics {#topic-and-panel-metrics}

### Topic Summary {#topic-summary}

- **Format**: Detected encoding or format label (e.g., `H264`, `H265`, `JPEG`, `RAW`).
- **Analyzed recording intervals**: Expandable list of merged relative time ranges inspected so far.
- **Compressed video checks (H.264 / H.265 only)**:
  - **B-frame locations & First / last B frame**: Deduplicated count (by recording and image timestamp pairs) and range of detected B-frames.
  - **SPS permits reordering**: Indicates whether the SPS header allows frame reordering.
  - **Keyframe interval · latest / longest**: Most recent and longest observed GOP intervals, annotated with whether `image time` or `recording time` was used.
  - **Packet framing and keyframe parameters**: Summary check for Annex B framing and keyframe VPS / SPS / PPS parameter sets.

### Panel Summary {#panel-summary}

Displayed for each Image or 3D panel subscribed to the topic:

- **Status**: `Idle`, `Decoding`, `Looking for keyframe`, `Frame displayed`, `Waiting for frame`, or `Decode failed`.
- **Last decode wait**: Wait time (ms) to decode the latest frame.
- **Displayed frame age**: Difference (ms) between the current playback time and the displayed frame's timestamp.
- **Seek to target frame · latest / P95 (last 256)**: Latency (ms) from initiating a seek until the target frame renders.
- **Successful / cancelled / timed out**: Counts of seek outcomes (timeouts trigger after 10 s).

## Finding Types and Timeline Highlighting {#findings-and-timeline-preview}

Up to 1,024 entries are retained per topic/category (an omission notice appears if older records are evicted), with paginated lists:

| Finding Type | Meaning & Troubleshooting |
| :--- | :--- |
| **Message delivery reversed** | `receiveTime` moved backward during continuous playback, typically due to out-of-order recording or multi-source merging. |
| **Image timestamp reversed** | Image frame timestamp moved backward relative to the previous frame; notes **Decoder reset** when the decoder was reset automatically. |
| **B-frame locations** | B-frames were detected in the compressed video stream. Disable B-frames at encode time (e.g., `bf=0`) for reliable seeking and low-latency decoding. |
| **Long keyframe interval** | Gap between keyframes (IDR / IRAP) exceeded the configured threshold. Long GOPs slow down seek lookback; prefer 1–2 s keyframe intervals. |
| **Missing keyframe parameter sets** | Keyframe packet omits required `SPS` (H.264) or `VPS / SPS / PPS` (H.265) NAL units needed to decode independently from that frame. |
| **Missing Annex B framing** | Video payload is missing Annex B byte-stream start codes. |
| **Empty video payload** | Received a zero-length compressed video payload. |
| **Invalid video access unit** | Malformed NAL unit or slice header that could not be parsed. |
| **Decode failures** | Browser WebCodecs decoder failed with the reported reason. Also check [Image Panel hardware acceleration troubleshooting](./4-panel/5-image-panel.md#screen-tearing-and-stuttering). |

Hovering or focusing any finding row highlights the corresponding time range on the timeline with a **semi-transparent blue band** so you can locate and seek directly to the affected segment.

## Shard Profile Switching (Manifest Mode) {#shard-profile}

When a data platform record or share link plays in shard manifest mode with multiple video profiles, a profile dropdown appears on the right side of the top toolbar:

- Switch between resolution/FPS tiers (for example, `720p · 30fps`) to balance bandwidth and visual quality; the lowest-resolution video profile is selected by default for faster startup.
- In data platform playback, you can also select **Raw Data** to stream the original un-transcoded recording.
- Your selection is persisted locally in the browser.
