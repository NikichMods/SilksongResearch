# Silksong Research — working contract

Follows [NikichMods/DevRules](https://github.com/NikichMods/DevRules).
Start with `WORKING_RULES.md`, then read its action-based guidance. For local Codex use `CODEX_WORKFLOW.md`; for research, Git changes and host integration use the respective DevRules documents.

## Identity and scope

- Game: `Hollow Knight: Silksong`; exact supported host/store/version: `Steam Windows 27374781`.
- Repository: `NikichMods/SilksongResearch`; GitHub Topics: `game-hollow-knight-silksong`, `nikichmods-research`. Keep this Research as a sibling of independent mod repositories, not their parent or production owner.
- Purpose: canonical cross-mod knowledge for this game: accepted host/runtime facts, cross-mod interactions, diagnostics, and clearly labelled game-level feedback/hypotheses.
- Not the production owner of any mod, release, feature specification, build, or user acceptance. Those remain in each independent mod repository (or in an explicitly approved monorepo exception).

## Start-of-work

1. Read this contract and `docs/RESEARCH_INDEX.md`; inspect relevant current knowledge before repeating a probe.
2. Identify target game build and the owner/consumer of the behavior being researched; use exact supporting evidence.
3. Inspect originating mod docs/history/logs as needed, without treating tentative findings as accepted.
4. Prefer narrow experiments; do not publish game binaries, bulk decompiled material, extracted proprietary assets, third-party mods or private user data.

## Knowledge promotion

For an accepted reusable result, update the appropriate canonical document and `docs/RESEARCH_INDEX.md` **during the work that established it**, without waiting for a user reminder. Keep a compact conclusion with:

- game/build and environment;
- fact / accepted result / hypothesis / player report status;
- actual observed behavior and owner/path/final-writer when known;
- linked originating source, test or commit;
- boundaries and unsupported generalizations;
- implications for other mods when material.

Do not copy chats, raw logs, whole research dumps or mod-specific UX/design, versions, acceptance and releases. Link originating project evidence instead of creating a competing source of truth. An investigation with no new reusable result needs no documentation churn.

## Git and ownership

- `main`: coherent durable research and documentation; docs-only updates can go directly to main.
- Use `research/<topic>` when experiments or probe source need isolation.
- Do not take production-mod version numbers, publish mod binaries or change another mod's code from this repository.
- Treat new technical findings as unaccepted until tested at the level they require; follow each owning mod's independent gates.
- No routine CI required for Markdown-only knowledge; add compile/test automation only to prove meaningful research tooling.

## Canonical entry points

- `docs/RESEARCH_INDEX.md` — index of verified shared facts, open hypotheses and source links.
- Research documents listed by that index; add only when a real body of evidence needs a stable owner.
- The owning repositories for any related NikichMods mods and their local `AGENTS.md`.

