# 分析: scam-alert

- 更新日: 2026-12-27
- 対象: `d4e07fe`
- 結論: 良い点は、AI に判定させない方針で小さくまとまっていること。弱点は、テストが無く、DB の定義と更新の SQL がそのままでは動かないとみられること。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コードと SQL は動かしていません。書いてあるのは、リポの中身を読んだ結果と GitHub の記録から言えることだけです。

## 指針

- 直す順は、DB(R1)、画面からの呼び出し(R2)、件数の意味(R3)。Phase 2(LLM の傾向表示)は、Phase 1 が手元で一通り動くと確かめるまで足さない。
- README の方針「AI が判定しない」「画像は保存しない」を保つ。危険度の点数や、画像をファイルや DB に残す処理は足さない。
- 仕様は README と実際のコードを突き合わせて確かめる。`CLAUDE.md` の表定義は `db/schema.sql` と違い(`UNIQUE` と `session_id` が無い)、Phase 1 も「Planning」のまま。README が挙げる `docs/api.md` は、追跡ファイルに無い。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 正しく動くか | 悪い | `db/schema.sql` は `CREATE TABLE` の中に `INDEX` を書いていて、PostgreSQL の文法ではない。`backend/internal/service/db.go` の更新の式 `count = count + 1` も、列の指定があいまいでエラーになるとみられる(どちらも未実行) |
| テストと CI | 注意 | CI は Go Test・Node Test・gitleaks の 3 本で、確認した直近 15 件の実行は成功。だが追跡している 27 ファイルにテストは 0 件で、Go の網羅率のしきい値は 0。成功しても上の問題は見つからない |
| 進み方 | 注意 | コミットは 11 件。アプリの最初の版は 2026-06-27 で、最後のコミットは 2026-11-23。open は PR #9・#10 と Issue #11 |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: 画面、API、DB 定義の一式があり、規模が小さい。R1 と R2 はどちらも小さな直し。
- まとめる材料: まとめ先の候補は、このリポの中身からは分からない(未確認)。
- archive の材料: 追跡ファイルに Dockerfile や公開用の workflow が無く、公開した記録は見当たらない。6 月より後の変更は、主に CI と文書。
- 決めるのに要る事実: サービスとして公開するつもりがあるか。README はリリース種別を `service` としている。

## 改善点

### R1 DB の定義と更新の SQL を PostgreSQL で動くようにする

- 優先: 高
- 観点: 正しく動くか
- 状態: 未着手
- 根拠: `db/schema.sql` の 10・11 行目と 21・22 行目が、表の定義の中の `INDEX` 句。`backend/internal/service/db.go` の 72 行目は `ON CONFLICT ... DO UPDATE SET count = count + 1`。PostgreSQL では前者は文法エラー、後者は `count` があいまいというエラーになるはず(未実行)
- 直し方: `INDEX` 句を表の外の `CREATE INDEX IF NOT EXISTS` に移す。`text_hash` は `UNIQUE` で索引ができるので、`idx_text_hash` は作らない。式は `count = patterns.count + 1` にする。PostgreSQL を立てる CI のジョブを足し、スキーマの適用と、同じ文言を 2 回登録する Go のテストを走らせる
- 完了条件: CI で `psql -v ON_ERROR_STOP=1 -f db/schema.sql` が成功する。同じ `textHash` で `CreateOrUpdatePattern` を 2 回呼ぶテストが、件数 2 を返して通る
- Issue: なし

### R2 開発時に画面から API を呼べるようにする

- 優先: 中
- 観点: 正しく動くか
- 状態: 未着手
- 根拠: `frontend/src/api/client.js` の 3 行目は、`VITE_API_URL` が無いと `http://localhost:8080` を直接呼ぶ。画面は 5173 番で動くので別の origin になり、`vite.config.js` の `/api` の中継は使われない。`backend/cmd/api/main.go` に CORS の応答は無いので、ブラウザが結果を止めるとみられる(未実行)
- 直し方: `client.js` の既定値を空文字にして、Vite の中継を通す。README の起動手順に、`DATABASE_URL` と Google Cloud の認証が要ることを足す
- 完了条件: `VITE_API_URL` を設定せずに `npm run dev` で画面を開き、分析の要求が `localhost:5173/api/analyze` に出てバックエンドの応答が返る
- Issue: なし

### R3 件数と「記録する」の意味を README とそろえる

- 優先: 中
- 観点: 正しく動くか
- 状態: 未着手
- 根拠: `backend/internal/handler/analyze.go` は、分析の時点で `CreateOrUpdatePattern` を呼び件数を増やす。「記録する」の `/api/report` は `reports` に行を足すだけで件数を変えない。画面は「このパターンは N 件記録されています」と出す。README は `POST /api/report` を「パターンを DB に記録」と説明する
- 直し方: 分析は `GetPatternByHash` で読むだけにし(無ければ 0 件)、件数を増やすのは「記録する」にする。`/api/report` が受け取る値は、新しい文言でも記録できる形に設計し直す。あわせて、登録の無い `GET /api/patterns` は README から消すか実装する
- 完了条件: テストで、分析を 2 回呼んでも件数が変わらず、記録を 1 回呼ぶと 1 増える。README の API 表と `main.go` の登録が一致する
- Issue: なし
