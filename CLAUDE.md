# CLAUDE.md — geo-zrs 的 AI 入口

> 通用规则见用户级 `~/.claude/CLAUDE.md`；本文件仅含本项目特有信息。

## 项目概述

**geo-zrs** = 数据集分发仓 + zrs 格式（ZRS2 分段 + KZF1 复合容器）的唯一实现源。上游 `dat` 由本仓自带转换器转换；**零生态私有依赖**，消费方（如 zigroute）依赖本公开仓，反过来不成立。格式/匹配器/转换器全在 `src/`。

## 快速开始

```sh
zig build test                                  # 库单测
zig build zrs-convert                           # 构建转换器
./zig-out/bin/zrs-convert --src <dat-dir> --out dist --ads-override ads-lite.txt
./update.sh [--publish]                         # 抓上游 → full+base 同批转换 → zip → manifest → Release
```

## 关键契约

- **新鲜度真源 = `version.json`**（`v:2`，双指纹：zip sha = 下载完整性，解压后 zrs sha = 提取正确性）；**不用 etag/304**。
- 资产走 GitHub Release，**永不入 git 史**；只保留最近 5 个 `data-*` release；同 tag 重跑幂等（删旧重建）。
- 匹配器直接在 **mmap 文件页**上二分：零堆展开、懒分页，`memprobe` 验证 RSS。
- base 13 数据集是内嵌兜底（永远完整），full 是增强。

## 门禁

- `zig build test` 须绿；改格式必须同步 README「Format」节 + `version.json` 契约。
- 每日刷新 = `.github/workflows/update.yml`（18:23 UTC，零 secret）；本地等价 = `./update.sh`。
- 发版顺序：**先发 geo-zrs** 再发 kiss（见用户级 memory「先发 geo-zrs」）。

## 文档指针

- 产物清单/数据集集合/边界情况 → `README.md`
- 格式与转换器落点 → `src/zrs.zig`（格式）+ `src/dat.zig`（protobuf）+ `src/convert.zig`
- link-unlock 决策表（与流水线无关）→ `diag/`
