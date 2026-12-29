# Antigravity Kickoff Prompt

Copy and paste the prompt below into your Antigravity IDE session after unzipping this folder as your workspace root:

---

Read `SPEC.md` completely. It is the single source of truth for this monorepo (`backend/` in Rust + MongoDB for Fly.io, and `watchos/` as a standalone watchOS app managed by XcodeGen).

Execute **Phase 1 through Phase 7** sequentially:
1. Complete all tasks in the current phase.
2. Run the verification commands for that phase (`cargo test` / `cargo clippy` for Rust; `xcodegen generate` + `xcodebuild` for watchOS).
3. Do NOT move to the next phase until the current phase builds and passes tests with zero errors.
4. Never hand-edit `.xcodeproj` or `.entitlements` files — always update `watchos/project.yml` and regenerate with `xcodegen generate`.
5. Keep all secrets out of source files and git; use `backend/.env.example` and `watchos/Config/Secrets.xcconfig.example` as templates.

Start with **Phase 1** now and report the verification output when Phase 1 is complete.
