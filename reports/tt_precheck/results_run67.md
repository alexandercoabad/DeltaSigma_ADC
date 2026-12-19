# Tiny Tapeout precheck, half-size OTA tile (repository DeltaSigma_ADC)

GitHub Actions `gds` run #67, commit 92ef320, 19 Dec 2026, trigger: push "Add files via upload". All tests passed: 19 tests passed. Total duration 2 min 53 s (gds 43 s, precheck 2 min 5 s, viewer 14 s). Artifacts: gds_render, github-pages-1, precheck_reports, tt_submission.
Transcribed by hand from the run's job summary page (https://github.com/alexandercoabad/DeltaSigma_ADC/actions/runs/50486637461).

Same checks as `results_run102.md` (full-size repository): Magic DRC, Magic LEF read, KLayout FEOL, BEOL, offgrid, pin label overlapping drawing, zero area, KLayout Checks, Pin, Boundary, Power pin, Layer, Cell name, urpm/nwell, hvtp/nwell, lvtn/nwell, Special CL, Analog pin, Verilog syntax: all passed.

Same commit, GitHub Actions `ci` run #62 (https://github.com/alexandercoabad/DeltaSigma_ADC/actions/runs/50486637384): reproduce 37 s, layout-signoff 5 min 44 s, tile 8 min 1 s, container 2 min 11 s; all four jobs green, total 8 min 3 s.
