# github.com/yaklang/urfavecli

[github.com/urfave/cli](https://github.com/urfave/cli) **v1** 的 Yaklang 维护分支（基于上游 **`v1.22.15`**），作为 `yaklang/yaklang`、`yaklang/shark` 等 Yaklang 生态项目共同复用的统一 CLI 库。

- **上游基准**：`github.com/urfave/cli@v1.22.15`（上游 v1-maint 已不再积极维护，主推 v2）
- **模块路径**：`github.com/yaklang/urfavecli`（Go package 名仍为 `cli`）
- **设计目标**：统一 Yaklang 生态各仓库的 `*cli.App` / `*cli.Command` / `*cli.Context` 类型，避免跨仓库复用子命令时引入多套 `urfave/cli` 导致类型不兼容或传递依赖漂移。

---

## 与原版 `urfave/cli v1.22.15` 的差异

除下方列出的功能增强、稳定性修复与依赖精简外，公开 API 与上游 `v1.22.15` 保持完全兼容。

| 分类 | 原版 `urfave/cli v1.22.15` | `github.com/yaklang/urfavecli` | 关键文件 |
|---|---|---|---|
| **忽略未定义参数** | 遇到未注册的命令行参数直接报错退出 | 在 `App` 与 `Command` 新增 **`IgnoreUnknownFlags bool`**（默认 `false` 保持原版行为）。开启后静默忽略未知参数，自动向子命令透传；配合 `UseShortOptionHandling` 时可智能拆分短参数组合（如 `-abc` 中仅定义 `a`、`b`） | `app.go`、`command.go`、`parse.go`、`ignore_unknown_flags_test.go` |
| **可选值 StringFlag** | `StringFlag` 必须跟参数值，裸用时会消费下一个参数或报错 | `StringFlag` 声明非空默认值（`Value`）时允许裸用并采用默认值；`parseIter` 在遇到 `--` 前补上默认值，其他 flag 与操作数不受影响 | `flag_string.go`、`app.go`、`command.go`、`parse.go`、`optional_string_flag_test.go` |
| **Nil FlagSet 防御** | 对零值 `&cli.Context{}` 或未初始化 `flagSet` 调用 `NumFlags`/`IsSet`/`Set`/`GlobalSet`/`Args` 等方法会直接触发空指针 panic | 为 `Context` 与 `lookupGlobalFlagSet` 的相关访问器增加 `nil` 保护：查询返回零值/空切片，`Set`/`GlobalSet` 返回显式 `error`，避免运行时崩溃 | `context.go`、`ga_ws4_nil_flagset_test.go` |
| **YAML 依赖升级与瘦身** | `altsrc` 依赖已停止维护的 `gopkg.in/yaml.v2`，导致业务工程被迫同时引入 `yaml.v2` 与 `yaml.v3` | `altsrc/yaml_file_loader.go` 迁移至 **`gopkg.in/yaml.v3`**，并新增 `normalizeYamlMaps` 递归兼容层，在保留 `yaml.v3` 标量语义的同时完全兼容 `MapInputSource` 的 `map[interface{}]interface{}` 查找逻辑 | `altsrc/yaml_file_loader.go` |
| **锁定精简传递依赖** | 上游后续小版本（如 `v1.22.17`）会连带抬高 `BurntSushi/toml`、`go-md2man/v2` 等依赖版本 | 统一锁定为 `go 1.22.12`、`BurntSushi/toml v1.3.2`、`cpuguy83/go-md2man/v2 v2.0.4`、`gopkg.in/yaml.v3 v3.0.1` | `go.mod` |
| **模块导入路径** | `github.com/urfave/cli` | `github.com/yaklang/urfavecli`（子包 `github.com/yaklang/urfavecli/altsrc`） | 全仓 |

---

## 安装与使用

```bash
go get github.com/yaklang/urfavecli@v0.1.0
```

```go
import (
	cli "github.com/yaklang/urfavecli"
	// 可选：从 YAML/JSON/TOML 配置文件加载 flag
	"github.com/yaklang/urfavecli/altsrc"
)
```

### 示例：启用 `IgnoreUnknownFlags`

```go
app := cli.NewApp()
app.IgnoreUnknownFlags = true // 忽略未定义的命令行参数，自动向下传递给子命令
app.Flags = []cli.Flag{
	cli.StringFlag{Name: "config"},
}
app.Action = func(c *cli.Context) error {
	// 即使调用方传入了额外的未知 flag，仍可正常解析已定义的 --config
	_ = c.String("config")
	return nil
}
```

---

## 构建标签

- **`urfave_cli_no_docs`**：裁剪 `ToMarkdown`、`ToMan` 等文档生成方法，可减少约 300–400 KB 二进制体积并减少文档相关依赖。

## 文档与许可证

- 上游 v1 使用指南：[cli.urfave.org v1](https://cli.urfave.org/v1/getting-started/)
- 本仓库内置手册：[./docs/v1/manual.md](./docs/v1/manual.md)
- 许可证：与上游一致，MIT License，见 [LICENSE](./LICENSE)。
