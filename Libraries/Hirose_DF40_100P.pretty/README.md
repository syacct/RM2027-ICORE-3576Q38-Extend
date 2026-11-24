# Hirose DF40 100Pin 候选封装库

安装日期：2026-11-12。KiCad 10 全局库名称：Hirose_DF40_100P。

本库包含从 KiCad 官方 GitLab 下载的三个原样封装。Firefly ICORE-3576Q38/JQ38/MQ38 的具体制造商、完整料号和配合高度尚未由 BOM 确认；这些是依据照片与尺寸识别的候选，不代表已确认可替换。

| 封装名称 | 类型 | 配合高度 |
| --- | --- | --- |
| Hirose_DF40C-100DP-0.4V_2x50-1MP_P0.4mm | 公头，100个信号焊盘 + 4个同名MP固定焊盘 | 随所配母座确定 |
| Hirose_DF40C-100DS-0.4V_2x50_P0.4mm | 母座 | 1.5 mm |
| Hirose_DF40HC(3.0)-100DS-0.4V_2x50_P0.4mm | 加高母座 | 3.0 mm |

三者均为2×50信号、0.4 mm间距。公头MP为保持焊盘，不属于第101–104信号。
公头与母座的奇偶排方向不同。给核心板设计底板时，需选对应的异性配对件，并按核心板Pin1标注/原理图核对板级编号，不能直接把核心板上的同型号放到底板。
DS与HC二维焊盘相同，但配合高度及3D外形不同。规格书5.68 mm为核心板总厚度，不是配合高度。

## 来源

官方KiCad封装库：https://gitlab.com/kicad/libraries/kicad-footprints/-/tree/master/Connector_Hirose_DF40.pretty
Hirose公头：https://www.hirose.com/en/product/p/CL0684-4032-1-51
Hirose标准母座：https://www.hirose.com/en/product/p/CL0684-4033-4-51
Hirose3mm母座：https://www.hirose.com/en/product/p/CL0684-4151-0-51

sources.json记录逐文件下载URL和SHA-256；validation.json记录解析和尺寸检查。
下载文件未改动，安装副本与源文件SHA-256一致。

## 验证范围

KiCad 10官方pcbnew可读取全部三个封装；1–100信号焊盘完整且不重复，50列节距0.4 mm、跨度19.6 mm；公头4个MP数量正确。官方CLI已成功导出三个SVG。全局库表增量仅增加本库一条记录，原表已备份。

本次安装为二维PCB封装；原文件中的标准STEP路径予以保留，但对应STEP在本机默认模型目录不存在，本次没有安装3D模型。二维布板不依赖该模型。

这些检查只确认文件兼容性和基础几何，不证明核心板型号匹配或装配性能。
如已打开封装选择窗口，请关闭后重新打开；仍未刷新时重新打开KiCad编辑器。
