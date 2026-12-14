# Windowed latent-upscaler split mode: implementation notes

Baseline: upstream Tela tag `v0.5.20` (commit `181e218e45b15e0d383b516f39f5855f22948f0a`). Implementation branch: `feature/windowed-latent-2stage`. Frozen source baseline: `stable/h3-windowed-latent-2stage-v0.5.20` at commit `cc5d5f24ebac0077712c8d3ba6ff5618a2f9e614`.

## Target behavior

Support H3 context-window rendering and latent-upscaler split mode (`:<S1>+<S2>`) in one render. Stage 1 stops at the exact split boundary and returns the denoised prediction (x0), matching the existing non-windowed `stop_after_step` contract. The latent upscaler transforms that result; stage 2 then renders from the split sigma using the remaining schedule and the upscaled geometry.

## Source findings

- `pipeline/upscale.cpp` plans split mode by retaining the complete stage-1 sigma schedule and setting `stage1_stop_after_step=S1`.
- `dit_sampler.cpp::run_denoise_loop` defines the semantic contract: on the final early-stop step, it evaluates the model but skips the sampler update; render returns `b.denoised`, not `b.x`.
- Windowed sampling has two phases: sequential per-window denoising with carry pins/owned-frame commits, followed by joint overlap-weighted denoising and a global sampler update.
- A stop boundary can land in either phase. Merely deleting the windowed guards would continue sampling past S1 or hand the upscaler the wrong latent.

## Implementation changes

1. `dit_windowed.cpp` derives the active step count from `Request::stop_after_step`, truncates the active evaluation list to that boundary, and clamps the sequential phase to the active count.
2. If the boundary lands in the sequential phase, the last per-window denoised prediction is copied into the window state instead of applying the sampler update. Existing carry pins and owned-frame commits then assemble the stage-1 latent.
3. If the boundary lands in the joint phase, the last normalized overlap-merged denoised prediction becomes the returned global latent, without applying the final host sampler update.
4. Progress/evaluation counts and history-sampler compatibility are calculated against the active stage-1 step count.
5. `pack.cpp` no longer rejects windowed early-stop requests; blended/history samplers remain restricted when the active portion would enter the joint phase.
6. The window blend schedule is resolved against the active stage step count. In split mode, `warmup` auto computes its sequential prefix from S1, not from the full S1+S2 curve; explicit `warmup:N` remains clamped to the active S1 count. The same active-step count is used by the upfront multistep-sampler compatibility check.
7. The encoded packing interface carries the stage stop count explicitly. Stage 1 passes S1; stage 2 passes 0 (full-stage mode).

## Validation record

### Automated build and tests

- GitHub Actions run `49205402041`: completed successfully. Static lint, Linux CPU tests (ASan/UBSan and TSan), Windows CPU tests, and Linux sm_86 release job all passed.
- Windows engine artifact run `49205400090`: completed successfully. Windows x86_64 / CUDA 12.8 engine build, CPU tests, portable package verification, and artifact upload passed.
- These CI jobs validate compilation, package integrity, and the tests they execute. They do **not** constitute an H3 model render on a physical GPU.

### RTX 4060 end-to-end render evidence

A user-provided Tela render log from 2026-12-14 records the complete path:

- Stage 1 windowed joint sampling: `window_step phase=joint step=1/5` through `step=5/5`, with `windows=2`.
- Actual latent upscaler execution: `latent_upscaler src=640x1152 dst=960x1728 t=62 ms=10794.3`.
- Stage 2 re-entered windowed joint sampling: `window_step phase=joint step=1/1 windows=2`.
- Video VAE decode completed and the render summary reported `total=966.89s`; the produced video was reported as 960x1728.

This is end-to-end functional evidence for the tested configuration: two windows, a 5-step stage-1 segment, latent upscaling by 1.5x, a 1-step stage-2 segment, and final decode.

**Binary provenance caveat:** the log's executable path is `C:\\ProgramData\\H3telaStudio\\paths\\943d1a1cb5\\bin\\tela.exe`. The exact SHA-256 of that running executable has not yet been compared with the GitHub artifact/build output. Therefore the runtime behavior is confirmed, but the precise binary-to-commit identity remains to be verified.

## Remaining coverage / limitations

The successful hardware test does not prove every sampler, boundary, or optional path. Additional coverage is still recommended for:

- Stop boundaries inside the sequential phase, exactly at the sequential/joint boundary, and inside the joint phase.
- Substep and history samplers, including their supported/rejected combinations.
- Audio-forced and audio-generated paths, masks, cancellation, progress callbacks, and stage-2 schedule/geometry.
- Repeated renders and different durations/window counts.

Do not interpret the single successful configuration as universal compatibility with every H3 sampler or workflow.

## Upgrade and recovery policy

- Keep `stable/h3-windowed-latent-2stage-v0.5.20` unchanged as the known-good source baseline.
- Continue development on `feature/windowed-latent-2stage` or a new feature branch; do not develop directly on the stable branch.
- When upstream Tela changes, create a new integration branch from the new upstream tag/commit, then rebase or cherry-pick the custom changes and resolve conflicts there.
- Build and run CI first. Then perform a hardware smoke test using the known-good 2-window / 5+1 / 1.5x configuration before replacing the installed engine.
- Preserve the current working engine package and its five Studio payload directories (`bin`, `lib`, `assets`, `presets`, `include`) for rollback. Never assume a Studio application update preserves the custom runtime.
- Do not overwrite the stable branch or replace the working engine merely because a new Studio/Tela version is available.
