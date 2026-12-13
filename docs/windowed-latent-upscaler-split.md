# Windowed latent-upscaler split mode: implementation notes

Baseline: upstream Tela tag `v0.5.20` (commit `181e218e45b15e0d383b516f39f5855f22948f0a`). Work branch: `feature/windowed-latent-2stage`.

## User-visible target

Allow H3 context-window rendering and latent-upscaler split mode (`:<S1>+<S2>`) in the same render. Preserve the current two-pass handoff: stage 1 generates the low-resolution latent to the split sigma, the latent upscaler transforms it, and stage 2 resumes from that latent at the same split sigma using the remaining sigma schedule.

## Confirmed current blockers

1. `native/src/models/h3/pipeline/encode.cpp` rejects windowed + split mode before sampling.
2. `native/src/models/h3/pack.cpp` rejects any windowed request with `stop_after_step > 0`.
3. `native/src/models/h3/dit_windowed.cpp` rejects `base.stop_after_step > 0` in `render_windowed`.
4. The split plan in `native/src/models/h3/pipeline/upscale.cpp` uses a full stage-1 sigma list plus `stage1_stop_after_step`; the normal non-windowed sampler returns the final denoised prediction at that boundary.
5. Windowed sampling has a sequential phase (window-local denoising with carry pins and owned-frame commits) and a joint phase (per-window denoised predictions are overlap-weighted and normalized, then the global latent is advanced). The phase boundary is controlled separately by `WindowSchedule::seq_steps`.

## Required algorithm changes

Do not merely remove the three guards. Windowed sampling must honor an early-stop boundary in both phases:

- Define an effective sampling-step count as `stop_after_step` when set, otherwise the full sigma step count. Validate it against the sigma schedule.
- Clamp the sequential phase to the effective step count and make the joint phase stop at the same boundary.
- At the final early-stop step, preserve the denoised prediction (x0) rather than applying the final sampler update. This must match `dit_sampler.cpp::run_denoise_loop`, whose early-stop path returns `b.denoised` rather than `b.x`.
- If the final step is in the sequential phase, commit the denoised prediction for each window to the global stage-1 latent while preserving carry-pin ownership and overlap semantics. If the final step is in the joint phase, return the normalized global denoised accumulation without applying another host sampler update.
- Keep the full schedule available for stage-2 planning/progress accounting, but ensure window modulation, eval counts, noise staging, and progress callbacks only consume the steps actually executed.
- Keep the window blend mode and existing sampler restrictions intact. History-based samplers remain subject to the existing blended-window restrictions.

## Follow-up integration

- Permit the combination in `encode.cpp` only after the window sampler implements the boundary above.
- Relax the generic `pack.cpp` rejection only for the supported two-stage split path; do not make arbitrary user `--stop-after-step` window renders appear supported without validation.
- Ensure stage 2 still plans its own window schedule using the remaining sigma knots and the upscaled geometry.
- Verify audio behavior: stage 1 audio latent must be handed off/locked exactly as the current split/refine path expects, and no audio window behavior should be silently changed.
- Update progress totals so stage 1 reports only the first S1 steps and stage 2 reports only S2 steps.

## Test matrix before enabling by default

1. Non-windowed split mode remains unchanged.
2. Windowed render without latent upscale remains unchanged.
3. Windowed + split mode with a single window (control case).
4. Windowed + split mode with multiple windows and overlap, with final boundary in sequential phase.
5. Same with final boundary in joint phase.
6. Compare stage-1 output shape, stage-2 output shape, frame count, and seam metrics; confirm no NaN/Inf.
7. Test 0-history sampler and existing pin blend behavior; verify unsupported blended/history combinations still fail with the existing actionable error.
8. Verify cancellation, progress totals, audio latent shape/scale, and stage-2 handoff.

## Current status

This is an investigation/design record only. No sampler behavior or compatibility guard has been changed yet. The implementation should not be considered complete until the native project builds and the test matrix above passes.
