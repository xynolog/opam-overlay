# opam-overlay

An opam repository that dune lists before the opam repositories it pins, so
that every package archive a xynolog lock fetches comes from GitHub.

dune 3.24 fetches a locked package's archive from the one URL its opam file
gives, and reads no mirrors. For the package versions whose archive lives off
GitHub, `packages/` holds the opam file dune would pick from the pinned
repositories, with only its url's `src` rewritten to an asset of this
repository's `archives` release. An asset is named by the strongest checksum
the opam file states, so it can hold only the upstream bytes, and dune checks
them on every fetch. `NOTICE.md` lists each archive, its upstream source and
the licenses of the packages it serves.

Nothing here is written by hand. xynolog/build-tools' `ocaml/opam-overlay.py`
writes the entries and `NOTICE.md` (`opam-overlay.py add OVERLAY NAME.VERSION...`),
and the repositories that build through this one hold the commit they pin to
what it derives (`opam-overlay.py check`) and every source they lock to GitHub.
On a push to main, the archives workflow uploads each asset the release lacks
from opam's archive cache, refusing bytes whose checksum differs.
