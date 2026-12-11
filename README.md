# hi3863 — WS63 星闪工程

基于海思 WS63 系列（Wi-Fi 6 + 星闪多模）的工程骨架，使用 HiSpark Studio 插件进行编译与烧录。本仓库只保存工程配置，SDK 源码以 git submodule 方式引用。

## 工程结构

```
hi3863/
├── .gitmodules        # 记录 SDK 子模块引用
├── hi3863.hiproj      # HiSpark Studio 工程配置（sdk_path=./sdk）
└── sdk/               # 子模块：指向 hi3863_sdk 仓库（SDK 源码）
    ├── application/   # 业务代码写在这里
    ├── drivers/       # 硬件驱动
    ├── kernel/        # LiteOS 内核
    ├── middleware/    # 中间件
    ├── protocol/      # 通信协议
    └── ...
```

## 快速开始

### 1. 克隆仓库（含子模块）

```bash
git clone --recursive https://github.com/Griffith-Lin/hi3863.git
```

如果已用普通方式克隆，需补拉子模块：

```bash
git submodule update --init --recursive
```

### 2. 打开工程

用 HiSpark Studio 打开本目录下的 `hi3863.hiproj` 即可。工程已通过 `sdk_path=./sdk` 指向子模块目录，无需额外配置 SDK 路径。

### 3. 编译与烧录

编译、烧录均通过 HiSpark Studio 插件完成（目标：`WS63-LITEOS-APP`，工具链：`cc_riscv32_musl_fp_win`）。

- 编译：HiSpark Studio 菜单 → 编译（或对应快捷键）
- 烧录：串口协议，波特率 921600，产物为 `output/ws63/fwpkg/ws63-liteos-app/ws63-liteos-app_all.fwpkg`

> 详细的环境搭建与编译烧录步骤，参见 SDK 官方文档：
> https://docs.hisilicon.com/projects/fbb_ws63/master/

## 编写业务代码

业务代码写在子模块的应用层目录中：

```
sdk/application/samples/<你的应用名>/
```

参考 `sdk/application/samples/` 下已有的示例（如 BLE、Wi-Fi、外设等），新建目录并补充对应的 `CMakeLists.txt` 与 `Kconfig`。

## 子模块说明

- 子模块仓库：https://github.com/Griffith-Lin/hi3863_sdk.git
- SDK 版本固定（不随主仓库升级），如需更新 SDK，请在 `sdk/` 目录内另行拉取并提交子模块指针：

```bash
cd sdk
git pull
cd ..
git add sdk
git commit -m "更新 SDK 子模块"
```

## 注意事项

- 克隆时务必使用 `--recursive`，否则 `sdk/` 目录为空，工程无法编译。
- 构建产物（`output/`、`interim_binary/`、`build.log` 等）已被 `sdk/.gitignore` 忽略，不会纳入版本管理。
- `hi3863.hiproj` 中的 `jlinkScriptPath` 指向本机 HiSpark Studio 插件路径，属个人环境配置，与源码无关。
