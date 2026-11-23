# Audio algorithm effect tuning — editorial record

Prepared 2026-11-23 from the user-supplied `Rockchip_Developer_Guide_Audio_Algorithm_Effect_Tuning_CN.pdf`, V1.0.0, 2024-08-12, eleven pages. The source's placeholder document ID `RK-KF-SF-XXX` was not invented into a formal identifier. Original PDF unchanged; no separate PDF-download section.

## Coverage

Four complete articles in zh/en/ru/de preserve technical pages 4–11: product and acoustic prerequisites; microphones, SNR/sensitivity, speaker power, loopback choice and sampling requirements; near/far-end definitions and all three talk states; clean playback calibration; RC measurement and power formula; RV1106/RV1103 digital loopback; pre-VQE sweep capture; ADC ALC query/output/set/output; all library/config/model paths; every `ainr` field; all eight debug environment variables and sample filenames; AI VQE capture and both AO playback variants; Audacity analysis and reproducible records.

Six original embedded images are preserved byte-for-byte (five PNG, one JPEG) in every locale, with localized captions and alt text. Diagram labels remain in their original language. No figure omitted and no contact/cover page included. Numerical examples and oscilloscope readings are source results, not newly performed ArmSoM tests.

## Source-specific boundaries and corrections

- Commands, Mode2 and ADC ALC gain mapping are explicitly RV1106/RV1103/Rockit examples, not ready-made P2 Pro configurations. P2 Pro receives a reference-product association and product/docs links only.
- Original component guidance retained: 3–10 m pickup planning example; microphone SNR normally ≥65 dB; analog sensitivity ≥−32 dBV for >5 m; 2 W @ 8 Ω example; 8/16 kHz and ≥16 kHz for the described AI noise/crying cases. Analog-versus-digital experience is not presented as a universal superiority rule. Component SNR is distinguished from assembled-array SNR.
- Source section 2.3 ends the double-talk sentence with an incomplete “回采参考信号和”. The article does not fabricate its missing continuation. Complete surrounding statements are covered; final reproducibility recommendations are editorial additions.
- All PDF display-wrapped command options were rejoined (`--device_ch`, `--out_rate`, `hw:0,0`, `--vqe_cfg`). Shell continuations are added between complete arguments.
- The source's `tinyplay ... -b 2` is retained in a non-executable reference block and explicitly qualified. Verified 2026-11-23 against https://github.com/tinyalsa/tinyalsa/blob/master/utils/tinyplay.c : upstream `-b` is bits, and WAV configuration is read from the header. A separate header-based `tinyplay ... -D 0 -d 0` example is provided, subject to installed-version/card checks. The source example is not silently presented as a generic 16-bit setting. `tinymix` syntax is likewise version-qualified.
- Original `//` prose after exports was moved to body/table descriptions to prevent invalid shell arguments. Eight variable names, values, version roles and output filenames retained.
- `ainr` fields are unchanged, including `Sup_Freq2: -3588` and all `float:` strings. Whitespace within EQ arrays normalized without changing entries. Outer braces make the JSON fragment independently parseable; article says not to replace the entire config with it.
- RC circuit visually checked at native resolution: each measurement branch 500 Ω / 10 nF, approximately 31.8/32 kHz. Not a series speaker-load resistor. Grounding/bridge-output guidance added because the example involves physical oscilloscope connections.
- Power formula recovered from rendered page 7: Vrms=Vpp/(2√2), P=Vpp²/(8R), 9.8 Vpp into 8 Ω gives about 1.50 W. Distinct from earlier 2 W planning example.
- Source gain example: 22=+24 dB, 14=+12 dB, 1.5 dB steps, 12 dB reduction; 14 is not universal. Source recording limit 1 MB retained. Recording-space and stop-after-segment guidance is an editorial operational addition.
- AI/Audio Input is distinguished from artificial-intelligence noise reduction. PCM sample-format/channel/rate import advice is added without inventing an unverified board format.

## Verification and publication

All technical pages and six images inspected. Four-language code-block parity, JSON values, numerical examples, image hashes, source hashes, links, build, metadata, search and responsive presentation checked before release. No board commands run, recordings made or acoustic test results invented. Source SHA-256, figure manifest, article URLs and validation results accompany this record. Live-release verification is saved outside the repository after deployment.
