# sw64 (Sunway) support for github.com/josharian/native

`josharian/native` 现在通过 `golang.org/x/sys/cpu.IsBigEndian` 判断字节序，因此 sw64 的支持来自 `x/sys`：

- `golang.org/x/sys` 的 sw64 支持由 `github.com/yaklang/go-sys` 提供（`cpu/endian_little.go` 的 build tag 包含 `sw64`，`cpu.IsBigEndian = false`）。
- 本仓库不再需要维护架构列表，sw64 构建直接走 `binary.LittleEndian`，也不会再打印 `unrecognized arch sw64` 警告。

## 历史 / History

在 `v1.1.0` 及更早版本中，本仓库使用 `endian_generic.go` 的兜底实现，会在 sw64 上打印警告。旧版本对应的修复仍以 tag `v1.1.0-sw64.1` 发布，供 yaklang 钉住 `github.com/josharian/native v1.1.0` 时使用。

## 验证 / Validation

在真实申威 WX-H8000（kernel 4.19 / glibc 2.28）上编译并运行 yaklang（经 gopacket 间接使用本包），启动日志不再出现 `unrecognized arch sw64`，报文解析结果与 x86 一致。
