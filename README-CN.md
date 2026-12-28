# wang-bytemsg233

[English](README.md) | 简体中文

bytemsg233 格式的线协议编解码子集：varint、zigzag sint、字段 tag、长度分隔字符串/字节、fixed32/fixed64（小端）。不包含 schema 编译器。

## 受检完整位宽标量 API

`WriteUnsignedVarint` / `ReadUnsignedVarint`、
`WriteUnsigned64Field`、`WriteUnsignedFixed64` /
`ReadUnsignedFixed64` / `WriteUnsignedFixed64Field` 支持完整 uint64。
`WriteSint64` / `ReadSint64` 使用无符号 ZigZag 表示两个 int64 边界。
旧有符号 `WriteVarint` 与 `WriteUint64Field` 现在拒绝负输入而非静默写零；
`ReadVarint` 保留有符号补码视图，无符号值应使用专用读取 API。

使用输出前检查 `WriterOk`、`ReaderOk`。Error 锁存：非法字段、线类型、
畸形十六进制、溢出、截断均明确失败，读取失败不移动字段起点游标。
`Eof` 会在出错时结束循环，因此仍须检查 `ReaderOk`。
`SkipField` 支持四种标量线类型；字段编号限制 1–536870911。
不宣称严格 UTF-8、Schema 生成、压缩块布局或完整 ByteMsg233 协议。

Wang 1.0.9（macOS arm64）定向 VM/Native 皆通过 9/9。
测试中的标量 golden bytes 已用上游固定 Go 提交
[db7f9cf](https://github.com/neko233-com/bytemsg233/tree/db7f9cf221cc10c3cad22632b0abbb1ba3451d0e)
的公开 encoder.go、decoder.go 独立编码及解码，两项均通过；Wang
同样生成与读取完全相同字节。仅证明本标量夹具一致，不代表完整跨语言生产验收。
