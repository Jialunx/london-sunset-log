# 伦敦晚霞预报存档 · London sunset forecast log

每天自动公开发布的晚霞预报和实测结果，用来检验预报准不准。预报在日落**之前**提交，结果在日落**之后**提交；git 提交时间和 GitHub 收到推送的时间都可以核对，事后无法改动而不留痕迹。

Daily sunset-colour forecasts for London, committed **before** sunset, and the observed outcome, committed **after**. Commit and push times make the record checkable.

## 文件

- `forecasts/YYYY-MM-DD.json`：当天上午发布的预报，覆盖当天起 4 天（日落已过的日子不计入）。
  - `p`：晚霞可能性（0–1）。5 家气象机构按回测权重平均，与 ECMWF 51 次集合模拟的平均各占一半。
  - `models_yes` / `ensemble_yes`：晚霞指数 ≥ 0.35 的机构数和模拟次数。
  - `per_model`、`ensemble_members`：每家机构、每次模拟的晚霞指数。
- `outcomes/YYYY-MM-DD.json`：当天日落后由 TfL 交通摄像头自动判定的结果。
  - `label`：`burn` 显著、`meh` 一般、`grey` 无、`null` 有效摄像头太少无法判定。
  - `warm_p90`：各摄像头天空区域暖色增量的第 90 百分位。

## 方法

晚霞指数由日落方位角上 0–400 km 的低、中、高云量计算：头顶中高云（受照云层）× 远处光路通畅程度 × 头顶无厚低云 × 无降水。云量预报来自英国气象局、ECMWF、DWD ICON、NOAA GFS、Météo-France（经 Open-Meteo，CC BY 4.0）。

实测：日落前约 100 分钟用晴空画面确定每个摄像头的天空区域和色彩基线，日落前 10 分钟至后 20 分钟每 10 分钟采样一次。摄像头数据 Powered by TfL Open Data，含 OS 数据 © Crown copyright and database rights 2016。只发布数字，不发布摄像头画面。

判定阈值是初始经验值，积累足够天数后会根据人工评价调整；调整会在提交记录里写明。
