# LinkedCSV

> 日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

LinkedCSV is a schema that extends the [schema:Dataset](https://schema.org/Dataset) to represent CSV files as Linked Data.

## Features
- Extends the `schema:Dataset` class to represent a CSV file as Linked Data
- Provides a `contextUrl` property to specify the URL of the `context.jsonld` file

## Data / API
The project provides a sample of using LinkedCSV to represent an event catalog as Linked Data:

- [https://code4fukui.github.io/event-japan/data-latest/event-latest.csv.jsonld](https://code4fukui.github.io/event-japan/data-latest/event-latest.csv.jsonld) (LinkedCSV)
- [https://code4fukui.github.io/event-japan/data-latest/event-schema.jsonld](https://code4fukui.github.io/event-japan/data-latest/event-schema.jsonld) (Schema)
- [https://code4fukui.github.io/event-japan/data-latest/event-latest.csv](https://code4fukui.github.io/event-japan/data-latest/event-latest.csv) (Data)

## License
MIT License — see [LICENSE](LICENSE).