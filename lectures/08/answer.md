# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP1合格　STEP2不合格　STEP3合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：instructions_shaに変更があり、gate.pyで定義した回答形式と品質ルールの検査に合致しなくなり、不合格になった。
- 気づき・疑問：mlflowで差分を見ると、git_dirtyにも変化があった。これは未コミットの変更があることを示しており、不合格との直接の関係はないことを確認した。
-lec08_baseline.jsonは何をしているのかを確認した。ベースラインという名前からして、基準が書かれてあるのかとイメージしたが、どうやら指示文のshaハッシュ値を保存する役割のようだ。変更前後の状態を品質記録として保存する役目。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：gemini-3.5-flash-liteから􄠄gemini-3.1-flash-liteに切り替えた。
- 結果：
|モデル変更前|gemini-3.5-flash-lite|
| 品質 | 退行ケースの合格率pass_rate=1、出典付与率citation_rate=1 |
| 速さ | `latency_sec3.996`、`latency_sec_median2.9`、`latency_sec_max6.52`（1 回の質問の時間の平均・中央値・最大） |
| 使う量 | `requests_per_question`、`input_tokens10568`、`output_tokens` |
| 版 | `model_version`（gemini-3.5-flash-lite） |

|モデル変更前|gemini-3.1-flash-lite|
| 品質 | タイムアウトで時間内に応答を受け取ることができなかった。 |

- 気づき・疑問：選択するモデルによっては、処理自体を実行することが出来ない場合もあることに留意する。
