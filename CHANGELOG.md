# Changelog

## 0.1.3 - 2027-01-02

### Fixes and other changes

- chore(deps): bump 3 dependencies to their latest releases (#8) (888245e)

## 0.1.2 - 2027-01-02

### Fixes and other changes

- chore(deps): bump 3 dependencies to their latest releases (#5) (ddbd087)

## 0.1.1 - 2027-01-02

### Fixes and other changes

- chore(deps): bump 5 dependencies to their latest releases (#2) (02d0060)

## 0.1.0 - 2026-12-29

First version in its own repository: extracted from
[nixos-dotfiles](https://github.com/Industrial/nixos-dotfiles) `rust/tools/vfetch`
with its history. The binary is still `vfetch`.

Voltaic 3.1.0 (from 0.3.0). `src/*.vlt` is the Voltaic 3 surface, produced by
`voltaic lift` from the Rust that Voltaic 0.3.0 generated, gated on building
the same Rust: the program and its tests are unchanged. What lift could not
spell in Voltaic 3 it kept in `rust` blocks; rewriting those idiomatically is
follow-up work.
