# Agent entry point for OuluBSD and OuluLinux

Start here when you work on any public OuluBSD or OuluLinux repository. This file
replaces separate instructions about UppBootstrap, UppBuilder and BazaarCore.

## Read in this order

1. [README.md](README.md) in this repository: the layers, what each repository does,
   and the local checkout layout.
2. The `AGENTS.md` (and `README.md`) of the repository you will change. Repository
   rules override general guidance here.
3. Relevant skills in [UppSkillz](https://github.com/OuluBSD/UppSkillz) (`skills/<id>/SKILL.md`),
   for example building with UppBuilder. UppSkillz is the authoritative home for
   generic U++ procedures; repositories point there instead of repeating them.

If the person you work for gives you an additional, non-public map, read it after this
file. It extends this one and takes precedence for the repositories it lists.

## Ground rules

- **Building.** Everything is built with `uppbuilder` (UppBuilder) on top of the
  BazaarCore foundation and a pristine upstream U++ checkout (`~/upp`). Do not build
  against a modified upstream tree. Check `uppbuilder --help` and the repository's
  `AGENTS.md` for the exact invocation.
- **Layering.** A repository may depend only on its own layer or lower ones (see
  README.md). If new code needs something from a higher layer, it belongs higher up.
- **Upstream U++ changes.** Changes to upstream U++ packages go into BazaarCore as
  thin patches (hooks). Put the feature body in normal packages, in BazaarCore or in its
  own repository, so that it can be developed like any other code.
- **Legacy monolith.** `OuluBSD/ai-upp` is read-only source material. Never add a
  dependency on it. When you extract code from it, copy it into the right repository
  and record the source path and commit in that repository's provenance record.
- **Plans live outside repositories.** Do not commit plan, task or handoff files
  into these repositories. If you are given a planning tool or plans location, use it.
- **Paths.** Keep paths inside repositories relative. Only the checkout roots in
  README.md are conventional.
- **Verify by building and running.** State what you built and ran; do not report a
  change as working on the strength of reading code.

## Keeping this map current

When a repository is created, renamed, made public, archived, or changes layer, update
README.md in the same piece of work. This map lists public repositories only.
