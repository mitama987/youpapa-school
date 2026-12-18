# VERSION_HISTORY_ARCHIVE

ファイルを直したときの差分の記録（新しいものが下）。

## 2026-12-18 — XTP3 の古い金額を今の値段に（ブランチ fix/xtp3-price-2026-12）

- `xtp3/amazon/index.html` ver1.3: 数字だけ差し替え（Amazon在庫復活パック ¥6,000→¥8,000・フル買切り ¥19,800→¥30,000）。価格の注記（219 行目）・FAQ（260 行目）・JSON-LD の Offer（6000→8000・19800→30000）
- `xtp3/amazon/assets/images/addons_05_amazon.webp`: Market（11_Market）の同じ名前の新しい絵（¥8,000）で上書き（40,056 → 40,556 B・1024×1024 のまま）
- `xtp3/assets/images/items/addons_01〜05_*.png／.webp`（ページから参照されていない古い絵）: Market の同じ名前の新しい絵（AI生成 ¥6,000・エンゲージメント ¥6,000・マルチアカウント ¥7,000・コミュニティ ¥6,000・Amazon ¥8,000）で上書き
- 触っていない: `xtp3/assets/images/addons_keyvisual.*`・`pricing_keyvisual.*`（古い値段入り・新しい絵が無い・どこからも参照されていない）

## 2026-12-18 — Amazon LP をベース必須の決まりに（ブランチ fix/amazon-lp-base-required）

- `xtp3/amazon/index.html` ver1.4: 「単体で買える」案内を外し、Market（11_Market/xtp3/amazon）の同じ所の文をそのまま写した。価格の注記（219 行目）・FAQ「この機能だけ単体で買えますか？」の答え（260 行目・問いは Market と同じなので据え置き）・JSON-LD の 1 つ目の Offer（name を「ベースプラン（プレゼントのアドオンに Amazon在庫復活パックを選べる）」・price 8000→10000）

---

## Version History

- ver1.0 / 2026-12-18 / 新規作成（XTP3 の金額の差し替えを記録）
- ver1.1 / 2026-12-18 / Amazon LP のベース必須への差し替えを追記
