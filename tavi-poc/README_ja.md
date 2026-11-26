[English](README.md) | **日本語**

# XBRL GL Next — Tavi概念実証

Tavi PWD 2026-09-01に基づく議論用試作です。正式なTavi適合性は確認されていません。

## 技術解説資料

[**Understanding Tavi Taxonomies — Journal Entry PoC（PDF）**](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/Understanding_Tavi_Taxonomies.pdf) — 整数版・UUIDv7版のJournal Entryタクソノミ、Structured Tidy Dataと検証の範囲を説明する8ページの技術配布資料です。正式なTavi PWD適合性を宣言するものではありません。

## Journal Entry PoC — COR／PLTのファイル例

Journal Entry例は、再利用可能な共通CORの会計Conceptと、用途別PLTの仕訳ビューを分離します。

| 版 | COR Taxonomy | PLT Taxonomy | Instanceモジュール | Structured Tidy Data CSV |
| --- | --- | --- | --- | --- |
| 整数型出現識別子 | [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) | [`tavi-plt-tax.json`](taxonomy/tavi-plt-tax.json) | [`tavi-plt-ins.json`](instance/plt/tavi-plt-ins.json) | [`tavi-ins.csv`](instance/plt/tavi-ins.csv) |
| UUIDv7型出現識別子 | [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) | [`tavi-uuid-plt-tax.json`](taxonomy/tavi-uuid-plt-tax.json) | [`tavi-uuid-ins.json`](instance/tavi-uuid-ins.json) | [`tavi-uuid-ins.csv`](instance/tavi-uuid-ins.csv) |

**現在使用する整数PLT例：** Instance Moduleは[`tavi-plt-ins.json`](instance/plt/tavi-plt-ins.json)です。InstanceとCSVのファイル名は一致を必須とせず、`sourceMappings`に記録された対応を用います。

CORが業務Conceptと繰り返しAccount用Cubeの候補を持ち、PLTの整数版・UUIDv7版が仕訳用の3 Cube／3 Occurrence Dimensionsを持ちます。**18列のTable TemplateはInstance Module側に定義**します。各CSVは7データ行です。

共通Moduleは[`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json)です。整数PLTは[`tavi-plt-tax.json`](taxonomy/tavi-plt-tax.json)、UUIDv7 PLTは[`tavi-uuid-plt-tax.json`](taxonomy/tavi-uuid-plt-tax.json)です。各Instance Moduleは対応するPLTをImportします。

Instance ModuleはImport・CSV Bindingを `documentInfo.importMapping`、`xbrlModel.importedTaxonomies`、`factMaps`、`factSources`、`documentInfo.sourceMappings` に記録します。

独立した[`tavi-schema.json`](taxonomy/tavi-schema.json)は、レビュー時に用いる外部JSON Schemaです。検証対象のTavi JSONには検証用の`$schema`や`$ref`を埋め込まず、スキーマを外部から指定します。このSchemaがXBRL Internationalの公式Schemaであることは確認されていません。

## Viewerとソースの参照

**[Tavi Viewer — Instance・COR／PLT Taxonomy・CSVの表示](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/viewer/tavi-viewer.html)** — 読み取り専用の静的Viewerです。整数版、UUIDv7版および掲載した異常テストのInstanceを選択し、左側のPropertiesタブで**Instance Module／PLT Taxonomy／COR Taxonomy／JSON Schema**を、右側でStructured Tidy Data CSVの転置表を確認できます。転置表の第1列は固定し、データ列を左右にスクロールできます。

**[XII Model Viewer — モデルの探索・診断](https://www.sambuichi.jp/tavi-demo/viewer/model-viewer.html)** — Concept、Domain、Cube、Dimension、Network、生成Factおよび診断結果を確認するための別のViewerです。個別画面の表示をTavi PWDへの正式適合とみなしません。

Tavi Viewerは明示的なInstance／Taxonomy／CSV対応表を使用し、ファイル名から新たなBindingを推論・生成しません。ViewerはEC2側で実行・保守します。

**[XBRL GL Next Tavi Demo](https://www.sambuichi.jp/tavi-demo/)** には [Annotated Source Viewer](https://www.sambuichi.jp/tavi-demo/viewer/example-viewer.html) と [PoC Example一覧](https://www.sambuichi.jp/tavi-demo/examples/) もあります。XBRL Internationalの[Project Tavi PWD 2026-09-01公式Demo](https://www.xbrl.org/Specification/tavi/PWD-2026-09-01/demo/tavi-demo-2026-09-01/)を参照する独立した実験環境であり、公式認証・推奨を意味しません。

## COR／PLTの設計

[**Understanding Tavi Taxonomies — COR／PLT Journal Entry PoC（13ページ、2026年11月14日）**](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/Understanding_Tavi_Taxonomies_COR_PLT_Revised_20261114.pdf) — 共通COR意味モデル、用途別PLTパレット、Cube／Dimension／Domain Network、Presentation Networkおよび負例テストの記録を解説します。正式な仕様改訂・適合性証明ではありません。

CORとPLTは別々のTaxonomy Moduleで、PLTはCORの業務ConceptをImportします。CORにはAccountの繰返し用DimensionとCubeの候補があります。PLTのJournal Viewは3つのOccurrence Dimensionsと18列・7データ行のCSVを使用します。

2026年11月14日の整数PLT正常ケースでは、XII Model Viewerで**30 Fact・エラー報告0件**が記録されています。2026年11月15日のUUIDv7版では、XII Model Viewerでのモデルの読込みと、選択したFactのCube所属が確認されています。これらの観察はTavi PWDへの正式適合性を示すものではありません。

## 負例テストの例

以下は不正な入力条件の例であり、正常なInstanceではありません。

| ケース | 入力条件 | Instance JSON | CSV |
| --- | --- | --- | --- |
| E01 | Rootキー非整数 | [JSON](instance/test_case/E01_root_key_noninteger/E01_root_key_noninteger-ins.json) | [CSV](instance/test_case/E01_root_key_noninteger/E01_root_key_noninteger.csv) |
| E02 | Headerキー非整数 | [JSON](instance/test_case/E02_header_key_noninteger/E02_header_key_noninteger-ins.json) | [CSV](instance/test_case/E02_header_key_noninteger/E02_header_key_noninteger.csv) |
| E03 | Detailキー非整数 | [JSON](instance/test_case/E03_detail_key_noninteger/E03_detail_key_noninteger-ins.json) | [CSV](instance/test_case/E03_detail_key_noninteger/E03_detail_key_noninteger.csv) |
| E04 | 日付不正 | [JSON](instance/test_case/E04_header_date_invalid/E04_header_date_invalid-ins.json) | [CSV](instance/test_case/E04_header_date_invalid/E04_header_date_invalid.csv) |
| E05 | 金額不正 | [JSON](instance/test_case/E05_detail_amount_invalid/E05_detail_amount_invalid-ins.json) | [CSV](instance/test_case/E05_detail_amount_invalid/E05_detail_amount_invalid.csv) |
| E07 | 通貨QName不正 | [JSON](instance/test_case/E07_invalid_currency_qname/E07_invalid_currency_qname-ins.json) | [CSV](instance/test_case/E07_invalid_currency_qname/E07_invalid_currency_qname.csv) |
| E08 | 親Dimension欠落 | [JSON](instance/test_case/E08_missing_detail_parent_key/E08_missing_detail_parent_key-ins.json) | [CSV](instance/test_case/E08_missing_detail_parent_key/E08_missing_detail_parent_key.csv) |
| E09A | 未使用CSV列 | [JSON](instance/test_case/E09A_extra_column_only/E09A_extra_column_only-ins.json) | [CSV](instance/test_case/E09A_extra_column_only/E09A_extra_column_only.csv) |
| E09B | 未定義Dimension | [JSON](instance/test_case/E09B_undefined_dimension/E09B_undefined_dimension-ins.json) | [CSV](instance/test_case/E09B_undefined_dimension/E09B_undefined_dimension.csv) |

これらのInstance Moduleは上記のXII Model Viewerで参照できます。
