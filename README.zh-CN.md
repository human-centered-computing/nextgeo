[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextGeo

**状态：仅处于规划及仓库搭建阶段。并不表示已实施、部署、获得研究结果或完成采购。拟由哈兰大学开展首个试点，须获得机构和伦理批准；先使用合成数据，之后邀请农户自愿参加。**

## 目标
为校园、农场及后续城市应用提供共享地理信息和空间分析。

## 子模块与范围
场地与地块、坐标参考系统、地图图层、地形高程和坡度、卫星及无人机影像地理配准、风险初筛图层、地图权限和数据来源。

## 讨论与研究问题
- 经许可的数字高程模型、地面测量点和影像能以何种准确度描述坡度与空间风险？
- 哪些坐标转换及元数据能确保可追溯性，避免虚假精度？
- 如何让敏感地块和基础设施地图保持私密，同时利用汇总地图支持研究？

## 边界与职责
负责空间几何和图层元数据，不负责法定产权、地籍认证或工程危险判定。NextVision 生成图像特征，NextGeo 将其落图。NextAgro 管理农场运营，NextWater 管理水务，NextData 管理目录和权限；仅在获授权时使用外部地籍图层。

## 拟定的首个里程碑
建立合成校园及农场多边形与高程样例图层；绘制资产和获准几何，依据原始分辨率与坐标参考系统计算坡度，标记不确定叠加层并演示访问隔离。不抓取真实地籍。

## 拟定的评估与验收
100% 的测试几何与坐标参考系统往返转换均满足容差；对照获授权的测量样本比较高度和坡度；拒绝跨租户查询，逐层注明来源、日期、分辨率与许可证；测量地图配置耗时和错误率。

## 设计依赖（并非运行时集成）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextConfig](https://github.com/human-centered-computing/nextconfig)

**预期使用方:** [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAgro](https://github.com/human-centered-computing/nextagro)

## 相关工作与参考资料
- 独立产品仓库: [NextGeo](https://github.com/human-centered-computing/nextgeo)
- 规范分析: [NGEO-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextGeo/ANALYSIS.md)
- 研究讨论: [NextAgora / NextGeo](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-geo)
- 框架规范: [NextGeo](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextGeo)

协同提交的文档拉取请求通过审核并合并后，主分支上的规范链接方可使用。

**参考资料（2026-12-06 核查；候选资料，并非获批版本）:**
- [OGC API Features](https://www.ogc.org/standards/ogcapi-features/)
- [PostGIS](https://postgis.net/)
- [TKGM Parsel Sorgu](https://parselsorgu.tkgm.gov.tr/)

实施前须登记负责维护人员和独立审查人员。文档由 AI 协助编写；研究问题与验收目标属于提案，不是研究结论。

HCC 的默认软件许可证为 AGPL-3.0。模型、数据集及导入资源可能适用其他许可证和权限。未复制第三方代码或数据。
