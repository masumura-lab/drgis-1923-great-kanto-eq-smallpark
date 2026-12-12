# 関東大震災復興小公園（東京市）

[災害復興GISデータアーカイブ](https://masumura-lab.jp/dr_gis/) のデータセットです。

- 最新版のダウンロード：[Releases](../../releases/latest)。常に `https://github.com/masumura-lab/drgis-1923-great-kanto-eq-smallpark/releases/latest/download/<ファイル名>` で最新版を取得できます
- 解説ページ：https://masumura-lab.jp/dr_gis/datasets/drgis-1923-great-kanto-eq-smallpark/
- 更新履歴：[CHANGELOG.md](CHANGELOG.md)

<!-- drgis:metadata:start -->
<!-- この範囲は metadata.yml から自動生成されます。直接編集せず、metadata.yml を直して `drgis.py meta` を実行してください。 -->

## データの概要

関東大震災では、公園緑地や広場が焼け止まりとなったことが火災の鎮火要因の一つとされ、公園設置の重要性が高まりました。

東京市はこれを踏まえ、震災の焼失区域において、復興小学校に隣接させるなどして52か所の小公園を整備しました。

このデータは、東京都都市整備局のパンフレット「復興小公園の再生」（2023年8月）をもとに、52か所の小公園の位置と概要をポイントで示したものです。

| 項目 | 内容 |
|---|---|
| 対象災害 | 関東大震災（1923年） |
| 対象地域 | 東京市 |
| 対象時期 | 1926-1931 |
| 座標系（正本・GeoPackage） | EPSG:6668（GeoJSON は EPSG:4326） |
| 版 | 1.0.0 |
| 作成者 | 益邑明伸（東京都立大学） |
| ライセンス | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| DOI | [10.5281/zenodo.25132383](https://doi.org/10.5281/zenodo.25132383) |

### ファイル

| ファイル | 内容 | ジオメトリ |
|---|---|---|
| `drgis-1923-great-kanto-eq-smallpark.gpkg` のレイヤー `tokyo` / `drgis-1923-great-kanto-eq-smallpark_tokyo.geojson` | 東京市 | Point |

## 元のデータ（出典資料）

- 東京都都市整備局市街地整備部企画課「復興小公園の再生」（パンフレット）, 2023年8月発行, 登録番号(5)43（参照 2023-12-08） https://www.toshiseibi.metro.tokyo.lg.jp/bosai/fukkou-kouen-saisei.html

## データ作成方法

パンフレットに記載された各公園の所在地をもとにポイントを作成し、パンフレットの記載内容を属性として入力した（2023年12月、益邑明伸）。

2026年の移行時に、列名を英語にそろえ、GISソフトが付けた列（OBJECTID・WKT）と、ジオメトリと重複する緯度・経度の列を除いた。

### 精度・利用上の注意

ポイントは現在の公園の位置を示すもので、開設当時の区域や形状は表さない。

## 属性の定義

| 列名 | 型 | 説明 |
|---|---|---|
| `id` | 整数 | 通し番号（1〜52） |
| `ward` | 文字列 | 現在の区名（例："千代田区"） |
| `ward_no` | 整数 | パンフレットに書かれている区ごとの番号 |
| `name` | 文字列 | 2023年現在の公園名 |
| `former_name` | 文字列 | 旧公園名（公園名が変更された場合のみ） |
| `description` | 文字列 | パンフレットに書かれている公園の説明 |
| `school_relation` | 文字列 | 小学校との位置関係（パンフレットの4類型："校庭に隣接" / "校舎に隣接" / "道路が介在" / "その他"） |
| `area_m2` | 整数 | 面積（平方メートル、パンフレットの記載） |
| `opened` | 整数 | 開設年（西暦） |
| `closed` | 整数 | 廃止年（西暦、廃止された場合のみ） |
| `address` | 文字列 | 現住所（区名以下） |

## 関連情報

- 地図：[地図と振り返る関東大震災100年](https://experience.arcgis.com/experience/b200443172c240b1b14bac79fb8e386b)

## 引用

出典として「災害復興GISデータアーカイブ」と記載してください。論文等では CITATION.cff（GitHub の「Cite this repository」）または DOI を使ってください。

<!-- drgis:metadata:end -->
