# factory-sandbox

Scratch project for watane-factory's JF1-3 run: Alice takes a real PR through Foreman's
independent review to a head-guarded merge and records her receipt. Nothing here is product code.

`main` is guarded by a ruleset: changes arrive by pull request only, the `check` job must pass on a
head that is up to date with `main`, and no force push or deletion.
