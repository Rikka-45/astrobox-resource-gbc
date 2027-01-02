# 编译与打包流程（审核方自行编译用）

所有模拟器都是**裸机 Canopus 原生模块**（thumb-freestanding-eabi / Cortex-M33），
不用 Rust、不用 Android NDK，纯 C/C++ 交叉编译后由 `canopus-pack.py` 打成 `.canopus`。

## 工具链

| 组件 | 用途 | 说明 |
|---|---|---|
| `zig` (0.14+) | 交叉编译器 | 直接用 `zig cc` / `zig c++` 当 freestanding 编译器，无需装 ARM GCC |
| `canopus-sdk` | 打包与门禁 | `tools/elf_trim.py`（裁剪 ELF 形状）、`tools/load_gate.py`（加载门禁）、`pack/canopus-pack.py`（打包/校验） |
| Python 3.10+ | 跑脚本 | 无第三方依赖 |

`SDK` 与 `ZIG` 都可以用环境变量指到任意位置，脚本里默认是作者本机路径。

## 目标固件

`xiaomi-band-9-pro-3.1.190`，固件哈希：

```
3e264bc267431ec71843cc7c2e4acd928b9280ea39ee1cd888636adcebabf82f
```

这个哈希是硬校验，包里的 `firmware_sha256` 必须与设备一致，否则安装直接被拒。

## 通用收尾（每个模块都一样）

```bash
python3 $SDK/tools/elf_trim.py module.o module.elf --shape --wire-entry
PYTHONPATH=$SDK/tools python3 $SDK/tools/load_gate.py module.elf     # 加载门禁
python3 $SDK/pack/canopus-pack.py build     --module-id <ID> --version <VER> --version-code <VC>     --target xiaomi-band-9-pro-3.1.190=module.elf     --firmware-sha256 xiaomi-band-9-pro-3.1.190=3e264bc267431ec71843cc7c2e4acd928b9280ea39ee1cd888636adcebabf82f     --resources <资源目录> -o out.canopus
python3 $SDK/pack/canopus-pack.py verify out.canopus
python3 $SDK/pack/canopus-pack.py inspect out.canopus
```

`--resources` 只在包内带资源时才需要（例如 GBA 的分页 ROM 缓冲、Java 的按键图 `btn_java.bin`）。
全部模拟器都是 **norom** 包：不带任何 ROM，游戏由用户自己放。


## GBC（gbc 0.6.8 / vc68）

源码：`source/gbc-0.6.8-source.zip` → 解出后即是产出这个包的开发树（`core/` + `probe/` + `tools/`）。

```bash
cd gbc-0.6.8-source
SDK=/path/to/canopus-sdk ZIG=/path/to/zig VER=0.6.8 MID=gbc ./build_snapshot.sh
# 产物：./obj/module.elf（脚本内含 elf_trim + load_gate_big 门禁）
```

`build_snapshot.sh` 做的事：`zig cc` 以 `-Os` 逐文件编 `core/{cpu,emu,lcd,lcdc,mem,refresh,hw,palette,rtc,sound,events}.c`
与 `probe/{gbc_loader,gbc_sys,gbcprobe,host_stub}.c`（`-DMOD_ID/-DMOD_VER` 注入版本号），
`zig ld.lld -T merge.ld --gc-sections` 链接，`tools/fix_full.py` 修链接后重定位，`elf_trim.py --shape --wire-entry` 出可加载 ELF。

打包：`--module-id gbc --version 0.6.8 --version-code 68`，norom，无资源。

说明：`source/` 里是开发树快照（抓取于 2026-12-31），代码内含 0.6.2→0.6.8 的修复记录，能编出 0.6.8 这一版；
但不能保证与已发布 ELF 逐字节一致（工作树可能带后续微调）。审核方验的是"源码能编出可加载、版本号一致的模块"。
