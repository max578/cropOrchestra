# Changelog

## cropOrchestra (development version)

- Attaching the package prints a message: this is a development release,
  all exports are experimental, and it is not on CRAN.
- The package has a logo.
- README has status badges and lists related packages.
- CI runs lintr (report-only) and test coverage.

## cropOrchestra 0.1.2

- Documentation names kernR’s mechanism-consistency test directly.

## cropOrchestra 0.1.1

- Roster entry renamed: `flexyBayesOrchestra` is now `quorum`
  (`quorum_dev/quorum`, `max578/quorum`), following the 2026-09-02
  upstream rename and re-dedication as the consensus layer.
  [`cao_roster()`](https://max578.github.io/cropOrchestra/reference/cao_roster.md),
  the DESCRIPTION `Suggests` list, and the vignette roster table are
  updated to match.
- The vignette is brought to the orchestra vignette quality bar v1: one
  question stated in a new user’s words, the
  Why/What/Do/Read/Limits/What to read next/Reproduce shape, a
  colourblind-safe tiered figure of roster status on the rendering
  machine, and every number computed live rather than typed by hand.
  `ggplot2` added to `Suggests` for the figure.

## cropOrchestra 0.1.0

### New features

- Initial release: the Crop Analytics Orchestra front door.
- [`cao_roster()`](https://max578.github.io/cropOrchestra/reference/cao_roster.md)
  returns the fifteen-member release roster (nine core, six supporting)
  frozen 2026-09-02, with each member’s tier, necessity-register role,
  `max578` repository, and visibility.
- [`cao_versions()`](https://max578.github.io/cropOrchestra/reference/cao_versions.md)
  joins the roster with what is actually installed in the current R
  session, `NA` where a member is not installed.
- [`cao_status()`](https://max578.github.io/cropOrchestra/reference/cao_status.md)
  classifies every member as installed-and-matching,
  installed-but-drifted, or missing, and for a missing member gives the
  reason (private repository not yet public, or not yet mirrored on
  r-universe).
- [`cao_install()`](https://max578.github.io/cropOrchestra/reference/cao_install.md)
  installs the requested tier or an explicit set of package names from
  the `max578` r-universe mirror and CRAN, one member at a time, so one
  unavailable member never stops the rest; `dry_run = TRUE` returns the
  plan without installing anything.
- [`cao_check()`](https://max578.github.io/cropOrchestra/reference/cao_check.md)
  runs the fleet’s own gate scripts (the refusal contract and the
  manifest conformance suite) against a supplied ORCHESTRA leader
  workspace, or falls back to
  [`cao_status()`](https://max578.github.io/cropOrchestra/reference/cao_status.md)
  plus a load-check of every installed member.
