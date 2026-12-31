## Tasks for judo-meta-query

Part of feature: **karaf45-jakarta-runtime**

# judo-meta-query (rank 4)

Change `karaf45-jakarta-runtime`. Build and test on JDK 21.

The script is enough here; the module passed its tests with it (design D9). Keep the other `javax` packages.

- [x] Run `python openspec/changes/karaf45-jakarta-runtime/convert-jakarta.py <module>` from the superproject, in a commit of its own (design D2, D3) — script run; commit left to the orchestrator
- [x] Existing Pax Exam test passes on Karaf 4.5.1 (test-plan #TP-6) — does not apply: the only test, `QueryModelLoadITest`, is `@Ignore`d since 2020 and cannot run (its model file is missing, `config()` uses the not yet injected `queryModel`), so the build reports it as skipped. Checked instead with a temporary, not committed Pax Exam test: `hu.blackbelt.judo.meta.query.osgi` is ACTIVE on Karaf 4.5.1, Java 21.0.7
- [x] The module build passes, with the command from the agent prompt

