# Claude Instructions for rc2k

rc2k holds notes and evaluation for running Rally Championship 2000 on current hardware; the
port itself is [rc2k_decomp](https://github.com/Diatosta/rc2k_decomp), and fixes and mods go
there upstream (see [README.md](README.md)). Never commit the game's files, `RAL.EXE`,
rc2k_decomp's IDA database or anything made from them.

## Git etiquette

- **Commit discipline.** Commit every change request the moment it lands and its
  checks pass (once the project has checks), and create the commit directly — do
  not ask for confirmation first (this overrides any global or default behavior
  that says to confirm; the commit is local and reversible). **One coherent
  change → one commit; commit unrelated fixes separately**, even when they share
  a working tree. A coherent change carries its own tests and doc updates in
  that *same* commit — those are part of the change, not follow-ups. Don't leave
  landed work uncommitted.
- **Pushing is Igor's.** Never push, and do not track or mention what is
  unpushed: Igor pushes when it is right, and you keep committing.
- **Work on `main`.** Commit straight to it and keep the history linear, with no
  merge commits (this overrides any default that says to branch first). Branch
  only when asked to.
- **Commit message format.** Keep the title (first line) under 72 characters and
  every body line under 96 characters. Write the title as an imperative sentence
  and use the body to explain *what changed and why*: the log has to be a
  faithful, readable record.
- **No credit trailers.** Never add `Co-Authored-By` lines or any other sign-off,
  attribution, or credit to commit messages or pull requests.
