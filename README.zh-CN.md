# 使用商用现成设备开展卫星计算的实验数据

[![Total views](https://raw.githubusercontent.com/OPEN-TianSuan/.github/main/traffic/MobiCom24-SatelliteCOTS.svg)](https://github.com/OPEN-TianSuan/.github/blob/main/traffic/MobiCom24-SatelliteCOTS.csv "Cumulative recorded repository views; updated hourly")
[![README](https://img.shields.io/badge/README-English-blue?style=flat-square)](README.md)

[English](README.md) | **Chinese**

本仓库公开 MobiCom 2024 论文 [Deciphering the Enigma of Satellite Computing with COTS Devices: Measurement and Analysis](https://arxiv.org/abs/2401.03435) 的数据和分析工具。实验基于天算星座的 BUPT-1 卫星，使用 Atlas 200 DK 和 Raspberry Pi 4B，研究在温度、功耗和能源约束下如何使用在轨算力。上游项目：[TiansuanConstellation/MobiCom24-SatelliteCOTS](https://github.com/TiansuanConstellation/MobiCom24-SatelliteCOTS)。

| 实验 | 目录与内容 |
| --- | --- |
| 温控 | [温度概览](Temperature-Overview/)、[温度与功耗](Temperature-Power-Variations/)、[过热](Temperature-Overheating/)、[升温速率](Temperature-HeatingRate/)、[日照与地影](Temperature-DaylightEclipse/) |
| 能源 | [能源概览](Energy-Overview/)、[单轨周期](Energy-ShortTerm/)、[两周趋势](Energy-LongTerm/)、[可用能源](Energy-Available/)、[能源效率](Energy-Efficiency/) |
| 统一遥测 | [平台遥测汇总](CommonData-Telemetries/) |

各实验目录包含数据处理和绘图脚本，数据位于各目录的 `Data` 子目录。复现时按[英文说明](README.md#usage-instructions)准备 Python 3.9.11 和 NumPy、pandas、SciPy、Matplotlib，解压汇总遥测文件 `telemetry_all.csv.zip`，再从根目录运行 `bash run_all.sh`。输出为 PDF 图表和日志。地面测试使用 Monsoon Power Monitor 记录电流。论文图表与实验目录的对应关系见[英文索引](README.md#paper-structure-to-folder-structure)。
