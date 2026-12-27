# 伦敦晚霞预报存档 · London sunset forecast log

每天自动公开发布的晚霞预报和实测结果，用来检验预报准不准。预报在日落**之前**提交，结果在日落**之后**提交；git 提交时间和 GitHub 收到推送的时间都可以核对，事后无法改动而不留痕迹。

Daily sunset-colour forecasts for London, committed **before** sunset, and the observed outcome, committed **after**. Commit and push times make the record checkable.

## 文件

- `forecasts/YYYY-MM-DD.json`：当天上午发布的预报，覆盖当天起 4 天（日落已过的日子不计入）。
  - `p`：晚霞可能性（0–1）。5 家气象机构按回测权重平均，与 ECMWF 51 次集合模拟的平均各占一半。
  - `models_yes` / `ensemble_yes`：晚霞指数 ≥ 0.35 的机构数和模拟次数。
  - `per_model`、`ensemble_members`：每家机构、每次模拟的晚霞指数。
- `outcomes/YYYY-MM-DD.json`：当天日落后由 TfL 交通摄像头自动判定的结果。
  - `label`：`burn` 显著、`good` 还不错（v5 起）、`meh` 一般、`grey` 无、`null` 有效摄像头太少无法判定。
  - `warm_p90`：各摄像头天空区域暖色增量的第 90 百分位。
  - `warm_top`：暖色增量最高的 10% 摄像头的平均值（2026-12-15 起用它判定，见下）。
  - `vivid_top`：同上，按颜色饱和度加权（2026-12-15 起才有）。
  - `rule`：判定用的规则版本。
  - `revised`：规则改版前的判定（如果有）。
  - `human`：人在现场看到的评价（`burn` / `good` / `meh` / `grey`），可能在当晚或之后补上。有它时以它为准；自动判定保持当时提交的原样，不改。

## 方法

晚霞指数由日落方位角上 0–400 km 的低、中、高云量计算：头顶中高云（受照云层）× 远处光路通畅程度 × 头顶无厚低云 × 无降水。云量预报来自英国气象局、ECMWF、DWD ICON、NOAA GFS、Météo-France（经 Open-Meteo，CC BY 4.0）。

实测：日落前约 100 分钟用晴空画面确定每个摄像头的天空区域和色彩基线，日落前 10 分钟至后 20 分钟每 10 分钟采样一次（2026-12-15 起延长到日落后 50 分钟；2026-12-27 起提前到日落前 20 分钟）。判定只用日落前 10 到日落后 20 分钟的几轮，其余时段只作记录，见 v4。摄像头数据 Powered by TfL Open Data，含 OS 数据 © Crown copyright and database rights 2016。只发布数字，不发布摄像头画面。

判定阈值是初始经验值，积累足够天数后会根据人工评价调整；调整会在提交记录里写明。

- v1（2026-12-11 至 12-14）：`warm_p90` ≥ 0.35 为 burn，≥ 0.12 为 meh。12-13（人看：一般）和 12-14（人看：火烧云）的 `warm_p90` 都约 0.13，分不开。
- v2（2026-12-15 起）：`warm_top` ≥ 0.21 为 burn，≥ 0.10 为 meh。0.21 取在 12-13（0.17）和 12-14（0.27）之间，只有两天依据，人工评价攒够后会重新拟合。
- v3（2026-12-16 起）：不再让每台摄像头各取自己最红的一轮，而是每一轮单独算同一时刻全城最红的 10%（`warm_top`），取最红的一轮，且这一轮至少 40 台摄像头认得出天空；阈值不变。原因：12-15、12-16 日落后 30–50 分钟天已黑、只剩约 20 台可用，雨天镜头上车尾灯的红光被当成了晚霞（人看：灰）。规则改版时已发布的日子按新规则重算，原来的判定保留在 `revised` 里（git 历史里也有）。
- v4（2026-12-19 起）：只看天还亮的几轮 —— 日落前 10 分钟到日落后 20 分钟（日出：日出前 20 到日出后 10 分钟）；另外跳过画面坏掉（下半截竖条纹花屏）的摄像头。原因：12-18 日落后 40 分钟天已黑，最红的几台是车尾灯、店招和两台花屏，被判成火烧云（人看：一点颜色）。已有的人工评价（12-13 一般、12-14 火烧云、12-16 灰、12-18 一般）在 v4 下全部对上。
- v5（2026-12-21 起）：在 `meh` 和 `burn` 之间加一档 `good`：`warm_top` 0.18–0.21。其余不变。

采样时间调整（2026-12-27，判定规则不变，仍是 v5）：日落改为日落前 20 分钟开始，日出改为日出前 60 分钟开始。原因：12-27 日出最红的一轮正好是当天拍到的最早一轮（日出前 20 分钟），更早的可能漏掉了。新增时段天色较暗，容易把路灯和车灯当成霞光，所以先只记录、不参与判定，核对几天后再决定是否纳入。

Sampling change (2026-12-27; rule still v5): sunset sampling now starts 20 min before sunset, sunrise sampling 60 min before sunrise. The added rounds are recorded but not used for the outcome label until they have been checked for street-light and headlight contamination.

## 朝霞（日出）· Sunrise

2026-12-15 起同样记录日出。Sunrise forecasts and outcomes are logged the same way from 2026-12-15.

- `sunrise/forecasts/YYYY-MM-DD.json`：前一天 **21:00** 发布，覆盖接下来 4 个日出（文件名是发布日期）。光路朝日出方位角，取日出前 20 分钟到日出后 10 分钟里最好的一刻（朝霞常在日出前最红）。字段同上，`sunset` 换成 `sunrise`。
- `sunrise/outcomes/YYYY-MM-DD.json`：日出前 60 分钟（2026-12-27 及以前为 30 分钟）到日出后 20 分钟每 10 分钟采样，判定只用日出前 20 到日出后 10 分钟的几轮。日出时天还暗，认不出天空在哪，所以只拍前几天日落时认出了天空的摄像头，等日出后约 100 分钟天亮了再拍参照，然后用参照量之前的每一轮。判定规则与晚霞相同（`rule`），尚未针对日出单独校准。
