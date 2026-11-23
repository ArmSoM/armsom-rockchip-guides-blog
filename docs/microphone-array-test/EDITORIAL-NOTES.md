# Microphone-array test article — editorial record

Prepared 2026-11-23. Scope: one complete technical article in zh/en/ru/de, with nine inline figures, an editable 12-item acceptance checklist, matching formulas, product references and eight links from existing P2 Pro / VQE articles.

## Source and coverage

- User-supplied `Rockchip_Developer_Guide_Microphone_Array_TEST_CN.pdf`, RK-KF-SF-002, V1.1.0, 2025-05-08, 13 pages. SHA-256 and figure locations are recorded in the adjacent JSON files.
- Full technical coverage of physical pages 4–13: environment and tools; all audio filenames; loudspeaker power, clipping, THD and reference-channel noise; microphone clipping, SNR and sealing; amplitude, frequency response, phase and channel order; pickup/AGC, DOA, wake-word and single/double-talk; all twelve appendix test items and the three referenced companion filenames.
- Front matter, legal/contact information, readership and revision table were not turned into article content. The original PDF was not changed or copied into a download section.
- Source only available in Chinese. All locales use the original technical images with localized alt text/captions. Original image labels are preserved, not represented as translated diagrams.
- Ten embedded images form nine figures. Figure 1 renders its two original panels together; figures 2–9 preserve original PNG bytes. No technical illustration omitted. No whole-page cover or business-card image used.

## Numerical and editorial checks

- Environment: <40 dB and 200–500 ms. Source does not specify weighting for every dB quantity; no A-weighting inferred outside 63 dBA.
- Playback: 100% volume, microphone-position pressure ≤90 dB, no clipping. THD: 100 Hz <10%, 200 Hz <6%, 350 Hz and above <5%; low-frequency distortion >10% triggers source filter suggestion.
- THD restored from rendered formulas: sqrt(sum((Gi/G1)^2)); source example −30/−64/−46 dB gives approximately 16%. Clearly identified as calculation example, not passing result.
- Source THD prose incorrectly refers to figure 4. Actual spectrum illustration is figure 3; article places it correctly and gives a descriptive spectrum caption.
- Reference noise <−65 dBFS both during `mute.wav` playback and stopped playback.
- SNR: 63 dBA, 10 s active + 10 s silent, full-band >20 dB. Sealing: external source 1 m, approximately 80 dB, each port blocked approximately 10 s, at least 15 dB attenuation.
- Frequency-response agreement ±1 dB restored from page rendering. Figure is an illustration, not an independent universal response target.
- Phase example: 3.5 cm, 48 kHz, 90°≈0 ms/0 samples; 0°≈0.103 ms/5 samples; 1 m source, 1 kHz. Source figure 8 labels four delay points: explicitly described as a separate waveform example, not changed to five or presented as the geometry result.
- All four MIC/reference ordering alternatives preserved. Microphone physical ordering and algorithm mapping kept distinct.
- DOA requires at least two microphones. Source-specific wake parameter statement is not generalized to all SDKs. Distinct source azimuths retained; no universal assertion that every array fails for co-directional sources.
- Single-talk echo removal clarified as removal of remote playback echo, not near-end speech. `agc`, `DOA`, `aes` retained with support/raw-data instructions.
- Appendix retains twelve rows and blank results, including original blank stimulus cells. No fabricated PASS values. DC/interference/mechanical-noise thresholds are not invented.
- WAV stimuli, XLSX and companion PDFs are references only; files were not supplied as attachments in this source. No fake downloads introduced.

## ArmSoM additions and sources

- Reproducible recording metadata and three-stage board/enclosure/algorithm validation are explicitly editorial engineering recommendations.
- P2 Pro is a reference product, not an assertion that all configurations support a complete ready-to-use array or that any acceptance test was run.
- Verified 2026-11-23: https://docs.armsom.org/armsom-p2pro and https://www.armsom.org/product-page/p2pro . Article limits product facts to RK3308B-S and documented MIC/PDM/I2S interface availability. No frequency, memory or price claims imported.
- Local links: P2 Pro audio applications, RK3308 audio-array hardware design, VQE parameters, Android 3A module.
- No commands executed on hardware, audio recordings made, or independent acoustic measurements performed.

## Release validation

Source coverage, language parity, figures, links, metadata, HTML build, desktop/mobile presentation, search, sitemap and translated navigation are checked before publication. Machine-readable results are stored in `validation.json` and `browser-checks.json`. Deployment and live-content verification are recorded outside the repository after the release commit.
