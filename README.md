# Tuack Custom

基于 [Tuack](https://gitee.com/mulab/oi_tools) 的定制版本，面向算法竞赛出题、计算机科学教学及 GHCISOJ 校内赛事的命题工作。

本项目在原版 Tuack 的基础上，优化比赛工程管理、预设模板和题面生成流程，以便更高效地创建、组织和维护不同类型的比赛。

## 项目功能

- 保留 Tuack 的比赛及题目工程管理、数据登记、题面渲染等功能。
- 支持使用 `--preset`（`--pre`）选择自定义预设。
- 支持为不同比赛设置独立的配置、编译选项、题面模板和考生须知。
- 新增 `remove`（`rm`）命令，用于移除比赛日或题目，并可选择是否删除对应文件夹。
- 优化默认比赛工程和题目工程的初始化流程。
- 面向 ACSL、OI、ICPC 等比赛风格的命题需求。

## 安装方法

### 从源码安装

在安装了 Python 和 Git 的环境中执行：

```bash
git clone https://github.com/szh0908/tuack-custom.git
cd tuack-custom
python -m pip install .
```

源码仓库需包含完整的 Python 打包配置（如 `setup.py` 或 `pyproject.toml`）。

开发过程中，可使用可编辑安装：

```bash
python -m pip install -e .
```

题面渲染还可能需要 Pandoc、XeLaTeX 等外部工具，具体请参考原版 Tuack 的文档。

## 使用方法

### 基本命令

| 命令 | 缩写 | 功能 |
| --- | --- | --- |
| `contest` | `n` | 在当前目录创建比赛工程 |
| `day` | `d` | 创建比赛日工程 |
| `problem` | `p` | 创建正式题目工程 |
| `reference` | `r` | 创建参考题目工程 |
| `remove` | `rm` | 从当前工程移除指定子工程 |
| `data` | `t` | 搜索并登记测试数据 |
| `samples` | `s` | 搜索并登记样例数据 |
| `pre` | — | 搜索并登记预测试数据 |
| `code` | — | 搜索并登记用户程序 |
| `auto` | `a` | 自动登记测试数据、样例、预测试数据及程序 |
| `prec` | — | 添加默认考生须知 |

### 创建比赛

在一个新的空目录中执行：

```bash
python -m tuack.gen n
python -m tuack.gen d day1
cd day1
python -m tuack.gen p a b c d
```

### 使用比赛预设

以 ACSL 模拟赛为例：

```bash
python -m tuack.gen n --pre acsl
python -m tuack.gen d day1 --pre acsl
cd day1
python -m tuack.gen p a b c d --pre acsl
```

### 移除子工程

在比赛目录中移除比赛日：

```bash
python -m tuack.gen rm day1
```

在比赛日目录中移除题目：

```bash
python -m tuack.gen rm a b
```

该命令会更新配置文件中的 `subdir`，并询问是否同时永久删除对应文件夹。默认保留文件夹。

### 登记数据与生成题面

```bash
python -m tuack.gen auto
python -m tuack.ren noi
```

渲染前请确认题面、样例、测试数据和比赛配置已经准备完成。

## 自定义预设

自定义预设位于 Python 包的 `tuack/presets/` 目录下。以下为 ACSL 预设的示例结构：

```text
tuack/
└── presets/
    ├── problem/
    ├── reference/
    └── acsl/
        ├── contest/
        │   ├── conf.json
        │   └── precautions/
        ├── day/
        │   └── conf.json
        ├── problem/
        │   ├── conf.json
        │   ├── gen.py
        │   ├── data/
        │   ├── down/
        │   ├── pre/
        │   ├── resources/
        │   ├── solution/
        │   ├── statement/
        │   └── tables/
        └── reference/       （可选）
            └── conf.json
```

- 自定义预设的配置文件使用 `conf.json`。
- 预设目录可以按需增加，不必为每种比赛修改 Python 源码。
- 初始化比赛或比赛日预设时，建议将 `subdir` 设置为 `[]`。
- 每个命名预设可以通过 `contest/precautions/` 提供自己的考生须知。
- 如需生成参考题目，请为该预设提供 `reference/conf.json`，其中 `folder` 的值为 `problem`。

## 相关文档

- 原版项目：[Mulab / Tuack](https://gitee.com/mulab/oi_tools)
- 原版使用文档：[Tuack Wiki](https://gitee.com/mulab/oi_tools/wikis/home)
- 自定义版本：[szh0908 / tuack-custom](https://github.com/szh0908/tuack-custom)

## 致谢

感谢 Tuack 原项目的作者及所有贡献者。本项目基于原版 Tuack 开发，并由 Zihan Shen 定制和维护。

## 开源许可证

本项目沿用原版 Tuack 的 GNU 通用公共许可证第 3 版（GPL-3.0）。有关详细许可条款，请参阅 [LICENSE](LICENSE) 文件。

