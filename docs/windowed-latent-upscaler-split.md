# Windowed latent-upscaler split mode: implementation notes

Baseline: upstream Tela tag `v0.5.20` (commit `181e218e45b15e0d383b516f39f5855f22948f0a`). Work branch: `feature/windowed-latent-2stage`.

## Target behavior

Support H3 context-window rendering and latent-upscaler split mode (`:<S1>+<S2>`) in one render. Stage 1 must stop at the exact split boundary and return the denoised prediction (x0), matching the existing non-windowed `stop_after_step` contract. The latent upscaler transforms that result; stage 2 then renders from the split sigma using the remaining schedule and the upscaled geometry.

## Source findings

- `pipeline/upscale.cpp` plans split mode by retaining the complete stage-1 sigma schedule and setting `stage1_stop_after_step=S1`.
- `dit_sampler.cpp::run_denoise_loop` defines the semantic contract: on the final early-stop step, it evaluates the model but skips the sampler update; render returns `b.denoised`, not `b.x`.
- Windowed sampling has two phases: sequential per-window denoising with carry pins/owned-frame commits, followed by joint overlap-weighted denoising and a global sampler update.
- A stop boundary can land in either phase. Merely deleting the windowed guards would continue sampling past S1 or hand the upscaler the wrong latent.

## Changes made on this branch

1. `dit_windowed.cpp` now derives the active step count from `Request::stop_after_step`, truncates the active evaluation list to that boundary, and clamps the sequential phase to the active count.
2. If the boundary lands in the sequential phase, the last per-window denoised prediction is copied into the window state instead of applying the sampler update. Existing carry pins and owned-frame commits then assemble the stage-1 latent.
3. If the boundary lands in the joint phase, the last normalized overlap-merged denoised prediction becomes the returned global latent, without applying the final host sampler update.
4. Progress/evaluation counts and history-sampler compatibility are calculated against the active stage-1 step count.
5. `pack.cpp` no longer rejects windowed early-stop requests; blended/history samplers remain restricted when the active portion would enter the joint phase.
6. The window blend schedule is now resolved against the active stage step count. In split mode, `warmup` auto therefore computes its sequential prefix from S1, not from the full S1+S2 curve; explicit `warmup:N` remains clamped to the active S1 count. The same active-step count is used by the upfront multistep-sampler compatibility check.

## Important validation still required

- Build the native target with the project's Linux and Windows CI toolchains.
- Verify non-windowed early-stop and ordinary windowed rendering remain unchanged.
- Exercise stop boundaries inside the sequential phase, exactly at the phase boundary, and inside the joint phase, including substep samplers.
- Compare stage-1 tensor shapes, output frame count, overlap seams, NaN/Inf, and the latent handed to the upscaler.
- Verify audio-forced and audio-generated paths, masks, cancellation, progress callbacks, and stage-2 schedule/geometry.
- Do not merge or use as a production build until native CI and an actual H3 GPU render pass.

## Status

Sampler and compatibility-guard changes have been committed to the feature branch. GitHub Actions was enabled on the fork after the initial PR event; this documentation-only update is intended to retrigger PR checks. The changes have not yet been compiled or run against an H3 model. This is an implementation candidate, not a verified fix.
