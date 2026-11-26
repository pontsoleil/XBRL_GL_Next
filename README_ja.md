[English](README.md) | **日本語**
# XBRL GL Next

XBRL GL Nextは、共通意味モデル（COR／BTX／AAAという絵具箱）から目的別HMDパレットを構成し、Tuple／OIM／Taviなどで表現する取組です。共同レビュー用資料であり、規格としての正式な承認を示すものではありません。

## プロジェクトの段階と公開状態

本リポジトリは共同レビュー用であり、標準団体の公式公開版・承認済み標準を主張しません。プロジェクトのPhaseとTavi PoCのPhaseは別の区分です。

- **Phase 1 — 再現可能なサンプルパッケージ：** Requirements、Part 1–4、意味モデル、Tuple/OIMサンプル、当時のツール・テストを対象とする共同レビュー用パッケージ。Part 5はTaviパレットを別に扱います。
- **Phase 2 — 外部共同レビュー：** 意味モデル、Specialisation、Graph Walk、拡張とTuple/OIM bindingなどを議論します。
- **Phase 3 — 公開候補：** レビューを反映してバージョン、名前空間、ライセンスと公開構成を整備します。
- **Phase 4 — 正式公開と維持管理：** 正式な公開と、以後の更新・拡張・保守を対象とします。

第三者ライセンス等は[日本語の注意事項](THIRD_PARTY_NOTICES_ja.md)、Framework概要は[日本語の案内](TaxonomyFramework/README_ja.md)を参照してください。

## 仕様と処理工程

[Taxonomy Framework](TaxonomyFramework/README.md)の2026年11月6日版を参照してください。Part 1（Semantic Modelling and Taxonomy Foundations）は意味モデリングとタクソノミの基盤、Part 2はTuple Palette Taxonomy、Part 3はOIM Palette Taxonomy、Part 4はAligned Pool and Extension Governance、Part 5はTavi Palette Taxonomyを扱います。CORとBTXはShared、COR-JPNはCORクラスのSpecialisation、BTX-PINTはBTXクラスのSpecialisationによるAligned extensionです。

**FSM → Specialisation／BSM → Graph Walk → Candidate LHM → Reviewed LHM → Post-Graph Walk → Formal HMD → Taxonomy**。Journal Entry Tavi議論用候補は独立した3-Cube PoCです。正式Semantic Modelの改訂はこのPoCの範囲外です。

## ディレクトリ案内

- [semantic-model/](semantic-model/README.md)：FSM、BSM、Reviewed LHM、HMDと意味モデルのauthority
- [taxonomy/](taxonomy/README.md)：Tuple／OIMの独立DTSとTavi候補
- [ids/](ids/README.md)：**Instance Documents（インスタンス文書）**の略。識別子のディレクトリではありません。`ids/tuple/`はXML、`ids/oim/`はCSVとJSONメタデータの組で、JSONがレポートの入口です。
- [Tavi PoC](tavi-poc/README_ja.md) — COR／PLT構成の仕訳例（整数版・UUIDv7版）
- [tools/](tools/README.md)：各スクリプトとFramework Partとの関係
- [tests/](tests/README.md)：第三者による既存テストの再現ガイド
- [definitions/](definitions/README.md)：datatype等の参照定義

## Tavi Journal Entry PoC

Tavi PWD 2026-09-01に基づく議論用試作です。共通COR Taxonomy [`tavi-cor-tax.json`](tavi-poc/taxonomy/tavi-cor-tax.json) は再利用可能な会計Conceptを提供し、繰り返しAccount用のDimensionとCubeの候補も含みます。用途別のPLT TaxonomyはCORをImportし、仕訳ビュー用の3つのCubeと3つのOccurrence Dimensionを定義します。

| 出現識別子 | PLT Taxonomy | Instance Module | Structured Tidy Data CSV |
| --- | --- | --- | --- |
| 整数 | [`tavi-plt-tax.json`](tavi-poc/taxonomy/tavi-plt-tax.json) | [`tavi-plt-ins.json`](tavi-poc/instance/plt/tavi-plt-ins.json) | [`tavi-ins.csv`](tavi-poc/instance/plt/tavi-ins.csv) |
| UUIDv7 | [`tavi-uuid-plt-tax.json`](tavi-poc/taxonomy/tavi-uuid-plt-tax.json) | [`tavi-uuid-ins.json`](tavi-poc/instance/tavi-uuid-ins.json) | [`tavi-uuid-ins.csv`](tavi-poc/instance/tavi-uuid-ins.csv) |

各Instance Moduleは対応するPLTをImportします。18列のTable TemplateはInstance Moduleの `xbrlModel.tableTemplates` にあり、CSVの参照先は `documentInfo.sourceMappings` に記載されています。両版ともテンプレートとCSVヘッダーの列順は一致し、各CSVは7データ行です。

[Tavi Viewer](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/viewer/tavi-viewer.html) はInstance、COR／PLT Taxonomy、CSVの閲覧用です。[XII Model Viewer](https://www.sambuichi.jp/tavi-demo/viewer/model-viewer.html) はモデル、Fact、診断結果の確認用です。

2026年11月14日の整数PLT正常ケースでは30 Fact・エラー報告0件が記録されています。11月15日のUUIDv7版では、XII Model Viewerでの読込みと選択したFactのCube所属が報告されています。これらの観察はTavi PWDへの正式適合性を示すものではありません。詳細は[Tavi PoCのREADME](tavi-poc/README_ja.md)を参照してください。

## Tuple／OIM生成CLI（既存実装）

``text
python tools/taxonomy/xBRLGL_TaxonomyGenerator.py \
  --hmd-dir <HMD_DIRECTORY> \
  --output-dir <TAXONOMY_OUTPUT_DIRECTORY> \
  --namespace <NAMESPACE>
``

`--namespace` は名前空間anchor（例 `https://www.xbrl.or.jp/taxonomy/xbrl-gl-next/plt`）です。既存の位置引数および `-b`／`--base-dir` は後方互換のために保持されています。
