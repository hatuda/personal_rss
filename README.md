# 本プロジェクトについて

このプロジェクトはGemini CLIを用いたニュースフィードプロジェクトです。

# 操作方法について
1. Geminiを起動します。
    ```bash
    gemini 
    ```
2. カスタムスラッシュコマンドを実行します。
    ```bash
    /wc:news
    ```
3. プロジェクトルート直下に`news`フォルダが生成され、ニュースフィードが保存されるので確認します。
   - コマンド実行日時`yyyyMMdd_HHmmss`でフォルダが生成され、その中に`news.md`が保存されます。
   - 例: `news/20231010_153045/news.md`

# 希望するニュースの設定
基本的にはプロジェクトルート直下にある`news_config.json`を編集します。

```json
{
  "topics": [
    {
      "name": "technology",
      "count": 5
    },
    {
      "name": "business",
      "count": 3
    },
    {
      "name": "entertainment",
      "count": 4
    }
  ],
  "language": "jp",
  "country": "jp"
} 
```