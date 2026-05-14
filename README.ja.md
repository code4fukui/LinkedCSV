# LinkedCSV

LinkedCSVは、[schema:Dataset](https://schema.org/Dataset)を拡張し、CSVファイルをLinked Dataとして表現するためのスキーマです。

## 機能
- `schema:Dataset`クラスを拡張し、CSVファイルをLinked Dataとして表現
- `context.jsonld`ファイルのURLを指定するための`contextUrl`プロパティを提供

## データ / API
本プロジェクトでは、LinkedCSVを使用してイベントカタログをLinked Dataとして表現するサンプルを提供しています:

- [https://code4fukui.github.io/event-japan/data-latest/event-latest.csv.jsonld](https://code4fukui.github.io/event-japan/data-latest/event-latest.csv.jsonld) (LinkedCSV)
- [https://code4fukui.github.io/event-japan/data-latest/event-schema.jsonld](https://code4fukui.github.io/event-japan/data-latest/event-schema.jsonld) (スキーマ)
- [https://code4fukui.github.io/event-japan/data-latest/event-latest.csv](https://code4fukui.github.io/event-japan/data-latest/event-latest.csv) (データ)

## ライセンス
MIT License — [LICENSE](LICENSE)を参照してください。
