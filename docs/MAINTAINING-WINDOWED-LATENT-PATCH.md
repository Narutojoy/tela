# Maintaining the H3 windowed + latent-upscaler patch

## Protected baseline

- Repository: `Narutojoy/tela`
- Upstream base: Tela `v0.5.20`, commit `181e218e45b15e0d383b516f39f5855f22948f0a`
- Frozen custom baseline branch: `stable/h3-windowed-latent-2stage-v0.5.20`
- Development branch: `feature/windowed-latent-2stage`
- Original implementation PR: https://github.com/Narutojoy/tela/pull/1
- Implementation notes and hardware validation: [windowed-latent-upscaler-split.md](windowed-latent-upscaler-split.md)

The stable branch is a source-code recovery point. It is not a guarantee that every future Studio release will load this engine unchanged.

## When upstream Tela or H3-tela-Studio updates

1. **Do not update the stable branch.** Keep it as the last known-good source baseline.
2. Identify the exact upstream Tela tag/commit bundled or required by the new Studio release.
3. Create a new integration branch from that upstream revision, for example `integrate/upstream-vX.Y.Z-windowed-latent`.
4. Compare the new upstream revision with the old upstream base and inspect changes in the H3 sampler, window planner, pipeline/upscale, request packing, and engine packaging interfaces.
5. Reapply the custom implementation as a focused patch (prefer cherry-picking the relevant implementation commits when ancestry permits; otherwise port the changes file-by-file). Do not blindly copy old source files over new upstream files.
6. Run static checks, Linux and Windows CI, CPU tests, and a fresh Windows CUDA engine build.
7. Run the known-good hardware smoke test on the RTX 4060: two windows; stage 1 with five joint steps; latent upscale from 640x1152 to 960x1728; stage 2 with one joint step; final decode. Confirm the log explicitly contains the upscaler line and the second windowed joint phase.
8. Only after the smoke test succeeds, package the new engine and install it into the Studio-managed runtime. Back up the complete runtime payload first.
9. Keep the previous engine package and Studio payload directories available for rollback. If the new Studio update replaces the runtime, reinstall the verified custom package rather than assuming the application folder copy is authoritative.

## Studio installation safety

The known test log used this executable path:

```text
C:\\ProgramData\\H3telaStudio\\paths\\943d1a1cb5\\bin\\tela.exe
```

This differs from the user-visible Studio installation folder. Before replacing an engine after an update, inspect the actual process command line and executable path. Back up and update the runtime that Studio really launches, including matching `bin`, `lib`, `assets`, `presets`, and `include` payloads as applicable. Do not replace only `tela.exe`, and do not delete extra DLLs unless the new package's compatibility has been established.

## Patch reference

The implementation is preserved in the feature branch and PR diff:

https://github.com/Narutojoy/tela/compare/baseline/v0.5.20...feature/windowed-latent-2stage

A plain patch view is available at:

https://github.com/Narutojoy/tela/compare/baseline/v0.5.20...feature/windowed-latent-2stage.patch

Treat the patch as a porting aid, not as a blind patch to apply to unrelated future Tela versions. Review conflicts and upstream semantic changes before applying it.
