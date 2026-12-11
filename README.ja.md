[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextGeo

**状況：計画とリポジトリのひな型のみ。実装、デプロイ、研究成果、調達の実績を示すものではありません。初回パイロットは機関と倫理の承認を前提にハラン大学を予定し、まず合成データを用い、その後農業者に任意参加を呼びかけます。**

## 目的
大学構内、農場、将来の都市用途で共有する地理情報と空間分析。

## 構成と対象範囲
敷地と筆、座標参照系、地図レイヤー、地形・標高・勾配、衛星とドローン画像の地理参照、危険の一次評価用レイヤー、権限とデータ由来。

## 議論・研究上の問い
- 許諾済み DEM、測量地点、画像から勾配や空間的リスクをどの程度正確に把握できるか。
- どの座標変換とメタデータが追跡性を保ち、見せかけの精度を避けられるか。
- 研究に集約地図を提供しながら、筆やインフラの機微な地図をどう非公開に保つか。

## 境界と責任
空間形状とレイヤーのメタデータを担当する。権原、地籍証明、工学上の危険判定は扱わない。NextVision が画像特徴を生成し、NextGeo が地図上に配置する。NextAgro は農場運営、NextWater は水利分野、NextData はカタログと権利を担当。外部地籍レイヤーはアクセス許可がある場合のみ使用する。

## 最初のマイルストーン案
合成のキャンパス・農場ポリゴンと標高レイヤーを用意する。資産と許可済み形状を地図化し、資料の解像度と座標参照系を示して勾配を求め、不確かな重ね合わせを表示し、アクセス分離を実証する。実際の地籍をスクレイピングしない。

## 評価と受け入れ基準の案
形状のテストデータと座標参照系の往復変換の100%を許容誤差内で検証する。許可された測量サンプルに標高と勾配を照合し、テナント間クエリを拒否し、全レイヤーに出所・日付・解像度・ライセンスを明記する。地図の設定時間とエラー率を測る。

## 設計上の依存先（実行時の連携ではない）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextConfig](https://github.com/human-centered-computing/nextconfig)

**想定利用先:** [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAgro](https://github.com/human-centered-computing/nextagro)

## 関連する取り組みと参考資料
- 独立した製品リポジトリ: [NextGeo](https://github.com/human-centered-computing/nextgeo)
- 正本となる分析: [NGEO-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextGeo/ANALYSIS.md)
- 研究の議論: [NextAgora / NextGeo](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-geo)
- フレームワーク仕様: [NextGeo](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextGeo)

関連する文書のプルリクエストが一通りレビュー・マージされた後、main の正本へのリンクが利用可能になります。

**参考資料（2026-12-06に確認。候補であり承認済みの版ではない）:**
- [OGC API Features](https://www.ogc.org/standards/ogcapi-features/)
- [PostGIS](https://postgis.net/)
- [TKGM Parsel Sorgu](https://parselsorgu.tkgm.gov.tr/)

実装前に、責任を負うメンテナーと独立したレビュアーを記録します。AI の支援を利用して作成しました。研究上の問いと受け入れ目標は提案であり、研究結果ではありません。

HCC のソフトウェアの既定ライセンスは AGPL-3.0 です。モデル、データセット、取り込む素材には別のライセンスや許可が適用される場合があります。第三者のコードやデータは複製していません。
