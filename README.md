# Long / Short Equity Simulation Journal

A daily simulation journal for discretionary long/short equity investing. Each session runs a full buy-side workflow on a fresh market scenario (macro regime, then sectors, then single names, then portfolio and risk), and is self-scored on a 100-point rubric.

> Disclaimer. All scenarios are synthetic and randomly generated for training. No real prices, no real trades, no investment advice. This repository is a practice routine, not a live track record.

## Why this exists

Investing judgment improves with reps. This journal is a way to take those reps deliberately. One scenario per session, a written thesis at every level (macro, sector, stock, portfolio), an explicit score, and a note of what got missed. Over time the entries show how the reasoning gets sharper.

## Methodology

Every session starts from a time-based seed that fixes around 23 macro figures and keeps them internally consistent (yield curve against policy rate, VIX against credit spreads, copper and BDI against growth, and so on). That produces a unique, non-repeating scenario each time.

The session moves through five steps, scored out of 100.

1. **Macro regime (20 points).** Risk-On, Risk-Off, or Neutral, argued with cross-asset evidence.
2. **Sector calls (20 points).** Long, Short, or Neutral on the day's four sectors.
3. **Stock analysis (25 points).** One name per sector, from ROIC vs WACC to FCF, coverage, and momentum.
4. **Portfolio construction (25 points).** Structure, weights, gross and net exposure, drawdown line, and catalysts.
5. **Narrative consistency (10 points).** Whether macro through portfolio holds together as one thesis.

Analytical priority runs ROIC vs WACC first, then free cash flow, then variant perception, then catalysts, then macro overlay, then balance-sheet risk, with valuation multiples last.

## Session log

**2026-06-09, Seed 1309.** Regime Neutral, my call Risk-On. Score 64 out of 100. Lesson: surface signals read Risk-On, but a 290k payrolls drop was the crack underneath. Count the leading signals, not just the calm ones.

Updated after each session.

---

# ロング / ショート株式 シミュレーション・ジャーナル

ロング/ショート株式の判断力を毎日鍛えるためのシミュレーション記録です。毎回あたらしい市場シナリオに対して、買い手目線の一連の流れ（マクロ、セクター、個別銘柄、ポートフォリオとリスク管理）を実行し、100点満点で自己採点します。

> 注記。シナリオはすべて練習用に自動生成した架空のものです。実在の株価でも実取引でもなく、投資助言ではありません。このリポジトリは練習の記録であって、運用実績ではありません。

## なぜやっているか

投資の判断力は反復で伸びます。このジャーナルはその反復を意図的に積むための仕組みです。1セッションにつき1シナリオ、各レベル（マクロ、セクター、銘柄、ポートフォリオ）で根拠を文章にし、点数を出し、見落としを記録します。続けるほど、思考がどう鋭くなったかが残ります。

## 手法

各セッションは時刻ベースのシードから始まり、約23のマクロ指標を内部整合が取れた形で固定します（イールドカーブと政策金利、VIXと信用スプレッド、銅やBDIと景気など）。これで毎回ちがう、繰り返しのないシナリオが生成されます。

セッションは5つのステップを通り、100点満点で採点します。

1. **マクロレジーム（20点）。** Risk-On、Risk-Off、Neutral をクロスアセットの根拠で判断します。
2. **セクター判断（20点）。** その日の4セクターを Long、Short、Neutral で判断します。
3. **個別銘柄分析（25点）。** 各セクター1銘柄を、ROIC対WACCからFCF、カバレッジ、モメンタムまで見ます。
4. **ポートフォリオ構築（25点）。** 構造、ウェイト、グロスとネット、ドローダウン、カタリストを決めます。
5. **ナラティブ一貫性（10点）。** マクロからポートフォリオまで一本の筋が通っているかを見ます。

分析の優先順位は、ROIC対WACCを最初に、次にフリーキャッシュフロー、変動認識、カタリスト、マクロの重ね合わせ、財務リスクの順で、バリュエーション倍率は最後に見ます。

## セッションログ

**2026-06-09、シード1309。** レジームは Neutral、自分の判断は Risk-On。スコアは64点。学び。表層シグナルはRisk-Onに見えたが、29万人の雇用減が下に隠れた亀裂だった。平穏な指標だけでなく先行シグナルを数える。

セッションごとに更新します。
