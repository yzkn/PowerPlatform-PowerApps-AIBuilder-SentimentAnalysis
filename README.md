# PowerPlatform-PowerApps-AIBuilder-SentimentAnalysis

AIBuilder の感情分析の事前構築済みモデルを利用する、 Power Apps で実装したテキスト感情（ネガポジ）分析アプリ

文章全体と文ごとの感情を判定し、結果を保存して見比べられます。

| 分析 | 保存した記録 |
| --- | --- |
| ![分析の画面](Images/App07.png) | ![保存した記録の画面](Images/App08.png) |

画面の画像に表示されている判定と割合は、見本の値です。

---

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/SentimentAnalysis_1_1_0_0.zip](Solutions/SentimentAnalysis_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [Apps](Apps) | 以前のバージョン (キャンバスアプリのパッケージ) |
| [Images](Images) | 画面の画像。`App07.png` と `App08.png` 以外は以前のバージョンのもの |

ソリューション `SentimentAnalysis` には、次のコンポーネントが含まれます。フローはありません。

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| キャンバスアプリ | Sentiment | 分析、保存、検索 |
| テーブル | 感情分析の記録 (`ya_sentimentresult`) | 名前、文章、全体の判定、肯定・中立・否定の割合、文の数、文ごとの判定 |
| セキュリティロール | 感情分析 利用者 | 自分が所有する「感情分析の記録」の作成、参照、更新、削除 |

## 必要なもの

- Dataverse と AI Builder を利用できる Power Platform の環境
- Power Apps Premium など、Dataverse を使用するアプリを実行できるライセンス
- AI Builder クレジットまたは Copilot クレジット

感情分析は、1,000 文字につき 2 AI Builder クレジットを消費します。クレジットの扱いは変わることがあるため、最新の情報は [AI Builder のライセンス](https://learn.microsoft.com/en-us/ai-builder/administer-licensing) を参照してください。接続は Dataverse だけを使用します。

## 導入

1. [Solutions/SentimentAnalysis_1_1_0_0.zip](Solutions/SentimentAnalysis_1_1_0_0.zip) を、Power Apps の [ソリューション] からインポートします。
2. 利用者にアプリを共有し、セキュリティロール「感情分析 利用者」を割り当てます。Dataverse を使用するための基本的な権限がない利用者には、「Basic User」も割り当てます。

以前のバージョンを `Apps` のパッケージから導入している場合、以前のアプリは更新されず、別のアプリとして追加されます。以前のアプリは、開くたびに分析を実行してクレジットを消費します。不要な場合は、削除してください。

## 使い方

1. [分析する文章] に文章を入力します。[例文を入れる] を押すと、例文が入力されます。
2. [分析する] を押します。文章全体の判定、肯定・中立・否定の割合の帯グラフ、文ごとの判定が表示されます。
3. 結果を残す場合は、必要に応じて名前を変更し、[記録に保存する] を押します。

- 分析は [分析する] を押したときだけ実行されます。文章を入力している間はクレジットを消費しません。
- 分析した後に文章を変更しても、表示中の結果は変わりません。保存されるのは、分析したときの文章です。
- 入力できる文章は 5,000 文字までです。モデルの上限は 5,120 文字です ([感情分析のモデル](https://learn.microsoft.com/en-us/ai-builder/prebuilt-sentiment-analysis))。
- 文章全体の判定は、肯定的、中立、否定的、混在のいずれかです。割合は、モデルが返す信頼度です。
- 日本語の文章として分析します。ほかの言語で使用する場合は、下の式の `"ja"` を変更します。

### 保存した記録

[保存した記録] では、保存した結果を新しい順に表示します。名前と文章から検索でき、全体の判定で絞り込めます。一覧の上には、表示中の記録の割合の平均を表示します。スクロールして記録が追加で読み込まれると、平均も変わります。

[開く] を押すと、分析の画面に結果を表示します。記録を開いてもクレジットは消費しません。

## 使用している式

`AnalyzeButton` の `OnSelect` で、感情分析のモデルを 1 回だけ呼び出します。

```powerfx
感情分析.Predict(TextInput1.Text, {Language: "ja"})
```

戻り値のうち、次の値を使用しています。

| 値 | 内容 |
| --- | --- |
| `Document.TopSentiment.Name` | 文章全体の判定 (`Positive`、`Neutral`、`Negative`、`Mixed`) |
| `Document.AllSentiments` | 判定ごとの信頼度 (`Name` と `Confidence`) |
| `Sentences` | 文ごとの結果。`StartIndex` と `Length` は文の位置、`TopSentiment` は判定 |

文ごとの文字列は、次の式で取り出します。

```powerfx
Mid(TextInput1.Text, ThisItem.StartIndex + 1, ThisItem.Length)
```

## 以前のバージョンからの変更点

- 入力の変更に合わせて自動で分析する動作をやめ、[分析する] を押したときに 1 回だけ分析するようにしました。処理中の表示と、エラーの通知も追加しました。
- 文章全体の判定と、割合の帯グラフを追加しました。
- 結果を Dataverse に保存し、検索と比較ができるようにしました。
- 画面に表示していた開発用の式を、この README に移しました。
- 配布の形式を、キャンバスアプリのパッケージからソリューションに変更しました。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
