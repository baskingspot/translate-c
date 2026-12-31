# Upstream

This is a copy of `ziglang/translate-c` at commit
`cfac21f3199b2b02ce3fd7db652aa456421fe4ab` (the `zig-0.17.x` line), kept in
the baskingspot org so builds do not depend on codeberg.org, which is
unreliable from CI. The only change from upstream is the `.aro` dependency in
`build.zig.zon`, which points at `baskingspot/arocc` (the same commit and
hash) instead of codeberg.
