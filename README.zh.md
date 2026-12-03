# czsc-gui · 中文使用说明

> 基于缠中说禅（CZSC）理论的 PyQt6 桌面端量化分析工具，适合做本地 CSV 复盘与通达信 K 线联动的 A 股研究者。
>
> 来源仓库：https://github.com/zexiwenyi/czsc-gui ｜ 可见性：公开 ｜ 主分支：main
> 最后同步：2026-11-26 ｜ 文件数：107

## 一、这是什么

czsc-gui 把 czsc 缠论分析引擎包装成可直接运行的桌面界面：加载 CSV 后，在 pyqtgraph 绘制的 K 线图上叠加分型标记与笔的连线，并用列表与滑块辅助查看。项目按版本并行维护多个目录，V1.01 是纯 CSV 离线分析，V1.02 起加入通达信实时行情与原生 K 线推送，V1.03 引入 scipy 波段检测对比，V1.04 修复跳转 URL 与公式变量名冲突。
值得注意的是，文件树中还有 `czsc_gui_v105/`、`czsc_gui_v106/`，但原 README 的版本表只写到 V1.04，未说明这两个版本的具体变化。

## 二、核心机制

- **CZSC 分析引擎**：依赖 `czsc>=0.10.12`（Rust 编译）完成分型、笔等结构计算，封装在 `core/czsc_engine.py`。Rust 内置的 `Mark` 枚举无法直接 `from czsc import Mark`，项目用 `_get_mark_type()` 动态获取。
- **双数据源**：`data_loader.py` 负责 CSV 离线加载；`tdx_engine.py`（V1.02+）通过通达信 `tqcenter` / `TPythClient.dll` 拉取实时 K 线，仅 Windows 可用。
- **图表与桥接**：`kline_widget.py` 用 pyqtgraph 绘制 K 线与分析结果；`tdx_chart_push.py` 把笔线、分型标记经 `SIGNALS_TQ` 推送到通达信原生图表。
- **波段对比**：V1.03 的 `peak_detector.py` 基于 `scipy.signal` 做波段检测，用于与缠论结构对照。
- **版本化目录**：每个版本都有独立的 `main.py`、`config.py`、`core/`、`views/`、`widgets/`，同一套界面逐版叠加能力，互不覆盖。

## 三、目录结构

```
czsc-gui/
├── README.md / requirements.txt / .gitignore
├── data/                         # 示例数据（上证指数 1 分钟 K 线，5 个交易日）
├── czsc_gui_v101/                # V1.01 CSV 离线分析版
│   ├── main.py                   # 主入口
│   ├── config.py                 # 全局配置（颜色、窗口参数）
│   ├── core/                     # czsc_engine.py（分析引擎）、data_loader.py（CSV 加载）
│   ├── views/                    # overview.py（总览）、structure.py（缠论结构分析）
│   └── widgets/                  # kline_widget.py（K 线图组件）
├── czsc_gui_v102/                # V1.02 通达信联动版
│   └── core/                     # 新增 tdx_engine.py、tdx_chart_push.py
├── czsc_gui_v103/                # V1.03 波段对比版
│   └── core/                     # 新增 peak_detector.py
├── czsc_gui_v104/                # V1.04 修复版（跳转 URL、公式变量名）
├── czsc_gui_v105/                # 文件树中存在，原 README 未说明
└── czsc_gui_v106/                # 文件树中存在，原 README 未说明
```

## 四、快速开始

前置条件：Python 3.9+（推荐 3.11+）；通达信联动仅支持 Windows，并需 64 位通达信金融终端。

```bash
# 1. 先装核心分析引擎（最重要的一步）
pip install "czsc>=0.10.12"
python -c "from czsc import CZSC, RawBar, Freq, Direction; print('czsc ok')"

# 2. 再装其余依赖
pip install -r requirements.txt
# 或逐个安装：PyQt6>=6.5.0、pyqtgraph>=0.14.0、pandas>=2.0.0、numpy>=1.24.0

# 3. 启动 CSV 离线版
cd czsc_gui_v101
python main.py
```

通达信联动版：

```bash
cd czsc_gui_v102
python main.py
```

首次启动需在“缠论结构分析”页手动点击“连接通达信”；在数据源下拉框选“通达信实时”，设置代码（默认 `999999.SH`）、周期（1m/5m/15m/30m/1h/1d）与 K 线数量（50-500），点击“获取数据”，分析后可“推送到TDX”或“跳转K线”。推送前需在通达信公式管理器新建指标公式 `CZSC_TQ`，内容见原 README。

自定义 CSV 需包含列：`symbol, dt, open, high, low, close, vol, amount`。

## 五、注意事项

- 本项目是量化分析工具，**仅供学习、谨慎实盘**；示例数据不构成投资建议。
- `czsc` 必须先于其他依赖安装；若找不到对应 wheel，可试 `pip install czsc --pre` 或从源码安装。
- 通达信联动依赖客户端已启动登录，且 `PYPlugins/user/tqcenter.py`、`TPythClient.dll` 存在；程序通过 Windows 注册表查找安装路径。
- 推送后若通达信 K 线图没有缠论标记，检查是否已创建并应用 `CZSC_TQ` 公式。
- V1.05 / V1.06 目录在文件树中存在但原 README 未展开，使用时请以源码为准。
- 本仓库为自建项目，核心分析能力依赖上游库 `waditu/czsc`，并非本仓库原创实现。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/czsc-gui
- czsc 上游：https://github.com/waditu/czsc
- 通达信金融终端：https://www.tdx.com.cn/
