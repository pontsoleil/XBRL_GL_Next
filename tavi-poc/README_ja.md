[English](README.md) | **日本語**

# XBRL GL Next — Tavi概念実証

Tavi PWD 2026-09-01に基づく議論用試作です。正式なTavi適合性は確認されていません。

## 技術解説資料

[**Understanding Tavi Taxonomies — Journal Entry PoC（PDF）**](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/Understanding_Tavi_Taxonomies.pdf) — 整数版・UUIDv7版のJournal Entryタクソノミ、Structured Tidy Dataと検証の範囲を説明する8ページの技術配布資料です。正式なTavi PWD適合性を宣言するものではありません。

## Journal Entry PoC — COR／PLTのファイル例（2026年11月15日候補）

11月2日の従来版は整数キー／UUIDv7の単独Taxonomyでした。今回の**置換候補**は、既存の公開ファイル名を維持しながらCOR／PLTを分離する設計です。正式登録・一式回帰は未完了であり、旧版の受入証跡は今回のPASSと扱いません。

| 版 | COR Taxonomy | PLT Taxonomy | Instanceモジュール | Structured Tidy Data CSV |
| --- | --- | --- | --- | --- |
| 整数型出現識別子 | [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) | [`tavi-plt-tax.json`](taxonomy/tavi-plt-tax.json) | [`tavi-plt-ins.json`](instance/plt/tavi-plt-ins.json) | [`tavi-ins.csv`](instance/plt/tavi-ins.csv) |
| UUIDv7型出現識別子 | [`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json) | [`tavi-uuid-plt-tax.json`](taxonomy/tavi-uuid-plt-tax.json) | [`tavi-uuid-ins.json`](instance/tavi-uuid-ins.json) | [`tavi-uuid-ins.csv`](instance/tavi-uuid-ins.csv) |

**現在使用する整数PLT例：** Instance Moduleは[`tavi-plt-ins.json`](instance/plt/tavi-plt-ins.json)です。InstanceとCSVのファイル名は一致を必須とせず、`sourceMappings`に記録された対応を用います。旧Instance JSONは現行登録集合から除外します。

置換候補ではCORが業務Conceptと繰り返しAccount用Cubeの候補を持ち、PLTの整数版・UUIDv7版が仕訳用の3 Cube／3 Occurrence Dimensionsを持ちます。**18列のTable TemplateはInstance Module側に定義**します。7データ行のCSV原本は変更しません。

旧単独Taxonomy `tavi-tax.json` に代わる現行Journal Entry PoCの構成として、共通[`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json)と用途別PLT Taxonomyを案内します。整数PLTは[`tavi-plt-tax.json`](taxonomy/tavi-plt-tax.json)、UUIDv7版は、Viewerでの表示とInstance ModuleからのImportの両方で、同一の[`tavi-uuid-plt-tax.json`](taxonomy/tavi-uuid-plt-tax.json)を参照します。共通CORは[`tavi-cor-tax.json`](taxonomy/tavi-cor-tax.json)です。**UUIDv7のCOR／PLT構成はXII Model Viewerで読込・選択FactのCube所属が確認されましたが、全30 Fact／エラー0件の独立した検証記録は未確認**です。

置換候補のInstance ModuleにはImport・Fact Map・Fact Source・Table Template・CSV参照を記録しています。2026年11月14日のPLT正常ケースでは30 Fact／エラー0件が報告されました。11月15日のUUIDv7版では読込と個別FactのCube所属が確認されましたが、**全30 Fact／エラー0件の新規再検証PASSを意味しません**。正式なTavi適合性は未確認です。

独立した[`tavi-schema.json`](taxonomy/tavi-schema.json)は、レビュー時に用いる外部JSON Schemaです。検証対象のTavi JSONには検証用の`$schema`や`$ref`を埋め込まず、スキーマを外部から指定します。このSchemaがXBRL Internationalの公式Schemaであることは確認されていません。

## Viewerとソースの参照

**[Tavi Viewer — Instance・COR／PLT Taxonomy・CSVの表示](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/viewer/tavi-viewer.html)** — 読み取り専用の静的Viewerです。整数版、UUIDv7版および掲載した異常テストのInstanceを選択し、左側のPropertiesタブで**Instance Module／PLT Taxonomy／COR Taxonomy／JSON Schema**を、右側でStructured Tidy Data CSVの転置表を確認できます。転置表の第1列は固定し、データ列を左右にスクロールできます。

**[XII Model Viewer — モデルの探索・診断](https://www.sambuichi.jp/tavi-demo/viewer/model-viewer.html)** — Concept、Domain、Cube、Dimension、Network、生成Factおよび診断結果を確認するための別のViewerです。個別画面の表示をTavi PWDへの正式適合とみなしません。

Tavi Viewerは明示的なInstance／Taxonomy／CSV対応表を使用し、ファイル名から新たなBindingを推論・生成しません。ViewerはEC2側で実行・保守し、GitHub共同開発用のHTML／JavaScriptとして登録しません。EC2での配信動作は別途確認事項です。E07はHOLD、E09Aはエラー未報告であり正常例とは区別します。

**[XBRL GL Next Tavi Demo](https://www.sambuichi.jp/tavi-demo/)** には [Annotated Source Viewer](https://www.sambuichi.jp/tavi-demo/viewer/example-viewer.html) と [PoC Example一覧](https://www.sambuichi.jp/tavi-demo/examples/) もあります。XBRL Internationalの[Project Tavi PWD 2026-09-01公式Demo](https://www.xbrl.org/Specification/tavi/PWD-2026-09-01/demo/tavi-demo-2026-09-01/)を参照する独立した実験環境であり、公式認証・推奨を意味しません。

## COR／PLTの設計と検証証跡 — 2026年11月14日

[**Understanding Tavi Taxonomies — COR／PLT Journal Entry PoC（13ページ、2026年11月14日）**](https://www.sambuichi.jp/docs/?file=XBRL_GL_Next/tavi-poc/Understanding_Tavi_Taxonomies_COR_PLT_Revised_20261114.pdf) — 共通COR意味モデル、用途別PLTパレット、Cube／Dimension／Domain Network、Presentation Networkおよび負例テストの記録を解説します。正式な仕様改訂・適合性証明ではありません。

CORとPLTは別々のTaxonomy Moduleで、PLTはCORの業務ConceptをImportします。CORにはAccountの繰返し用DimensionとCubeが候補としてありますが、複数Accountを用いた正常Instance検証は**未実施**です。PLTのJournal Viewは3つのOccurrence Dimensionsと18列・7データ行のCSVを使用します。

2026年11月14日にXII Model ViewerでPLT正常ケースの**30 Fact・エラー0件**が報告されました。以下の負例テストにおける期待エラー検出PASSは、異常Instance自体が妥当であることを意味しません。

| ケース | 報告された結果 | Instance JSON | CSV |
| --- | --- | --- | --- |
| E01 | Rootキー非整数：期待エラー6件 | [JSON](instance/test_case/E01_root_key_noninteger/E01_root_key_noninteger-ins.json) | [CSV](instance/test_case/E01_root_key_noninteger/E01_root_key_noninteger.csv) |
| E02 | Headerキー非整数：期待エラー2件 | [JSON](instance/test_case/E02_header_key_noninteger/E02_header_key_noninteger-ins.json) | [CSV](instance/test_case/E02_header_key_noninteger/E02_header_key_noninteger.csv) |
| E03 | Detailキー非整数：期待エラー5件 | [JSON](instance/test_case/E03_detail_key_noninteger/E03_detail_key_noninteger-ins.json) | [CSV](instance/test_case/E03_detail_key_noninteger/E03_detail_key_noninteger.csv) |
| E04 | 日付不正：期待エラー1件 | [JSON](instance/test_case/E04_header_date_invalid/E04_header_date_invalid-ins.json) | [CSV](instance/test_case/E04_header_date_invalid/E04_header_date_invalid.csv) |
| E05 | 金額不正：期待エラー1件 | [JSON](instance/test_case/E05_detail_amount_invalid/E05_detail_amount_invalid-ins.json) | [CSV](instance/test_case/E05_detail_amount_invalid/E05_detail_amount_invalid.csv) |
| E07 | QName不正：**エラー未検出、HOLD** | [JSON](instance/test_case/E07_invalid_currency_qname/E07_invalid_currency_qname-ins.json) | [CSV](instance/test_case/E07_invalid_currency_qname/E07_invalid_currency_qname.csv) |
| E08 | 親Dimension欠落：期待エラー5件 | [JSON](instance/test_case/E08_missing_detail_parent_key/E08_missing_detail_parent_key-ins.json) | [CSV](instance/test_case/E08_missing_detail_parent_key/E08_missing_detail_parent_key.csv) |
| E09A | 未使用CSV列：**30 Fact、エラー未報告。正常と判定しない** | [JSON](instance/test_case/E09A_extra_column_only/E09A_extra_column_only-ins.json) | [CSV](instance/test_case/E09A_extra_column_only/E09A_extra_column_only.csv) |
| E09B | 未定義Dimension：QName／Fact Spaceの期待エラー | [JSON](instance/test_case/E09B_undefined_dimension/E09B_undefined_dimension-ins.json) | [CSV](instance/test_case/E09B_undefined_dimension/E09B_undefined_dimension.csv) |

これらのInstance Moduleは上記のXII Model Viewerで確認できます。11月2日の旧Integer／UUIDv7版の公開記録を、11月14日の追加候補の新しい検証・正式公開結果とは扱いません。

## 履歴資料と検証範囲

旧Simple版、Full v3版、4モデルのTaxonomy、Arelleパッチ、旧レポートメタデータ経路は現行公開PoCの対象から撤回されています。原本と既存の履歴証跡はWORKに保全します。履歴資料や残存ファイルを現行サポート対象のInstance形式として説明しません。

2026年11月2日のレビュー用公開では、9ファイルの登録集合（新規7件・既存保持2件）についてCanonical登録、Official GIT反映、commit、pushが完了しています。JSON構文、外部Draft-07による構造検証、CSVとTable Templateの整合、ローカル参照、Windows ChromeでのViewer表示を確認しました。これらの確認は、Tavi PWD正式適合、ネイティブimport意味解決、親出現識別の整合、Fact再現を証明するものではありません。
