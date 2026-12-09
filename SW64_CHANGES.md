# sw64 (Sunway) support for github.com/josharian/native

sw64 (Sunway/申威) is little endian, but it is not in this package's
architecture lists, so builds fell through to `endian_generic.go`, which
printed `unrecognized arch sw64` and derived the byte order at run time with
`unsafe`.

This branch adds `sw64` to the little-endian list so the package selects
`binary.LittleEndian` at compile time and no longer logs a warning on every
startup. Two build-constraint lines change; no other architecture is
affected.

Validated by building and running `yaklang` (which reaches this package
through `gopacket`) on a real Sunway WX-H8000 machine.
