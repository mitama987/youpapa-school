# VERSION_HISTORY_ARCHIVE

ファイルを直したときの差分の記録（新しいものが下）。

## 2026-12-18 — XTP3 の古い金額を今の値段に（ブランチ fix/xtp3-price-2026-12）

- `xtp3/amazon/index.html` ver1.3: 数字だけ差し替え（Amazon在庫復活パック ¥6,000→¥8,000・フル買切り ¥19,800→¥30,000）。価格の注記（219 行目）・FAQ（260 行目）・JSON-LD の Offer（6000→8000・19800→30000）
- `xtp3/amazon/assets/images/addons_05_amazon.webp`: Market（11_Market）の同じ名前の新しい絵（¥8,000）で上書き（40,056 → 40,556 B・1024×1024 のまま）
- `xtp3/assets/images/items/addons_01〜05_*.png／.webp`（ページから参照されていない古い絵）: Market の同じ名前の新しい絵（AI生成 ¥6,000・エンゲージメント ¥6,000・マルチアカウント ¥7,000・コミュニティ ¥6,000・Amazon ¥8,000）で上書き
- 触っていない: `xtp3/assets/images/addons_keyvisual.*`・`pricing_keyvisual.*`（古い値段入り・新しい絵が無い・どこからも参照されていない）

## 2026-12-18 — Amazon LP をベース必須の決まりに（ブランチ fix/amazon-lp-base-required）

- `xtp3/amazon/index.html` ver1.4: 「単体で買える」案内を外し、Market（11_Market/xtp3/amazon）の同じ所の文をそのまま写した。価格の注記（219 行目）・FAQ「この機能だけ単体で買えますか？」の答え（260 行目・問いは Market と同じなので据え置き）・JSON-LD の 1 つ目の Offer（name を「ベースプラン（プレゼントのアドオンに Amazon在庫復活パックを選べる）」・price 8000→10000）

## 2026-12-18 — 古い値段のキービジュアル 2 種を作り直した（ブランチ fix/keyvisual-price-2026-12）

- `xtp3/assets/images/addons_keyvisual.png／.webp`（1536×1024・ページから参照されていない）: アドオンの値段を ¥6,000／¥6,000／¥7,000／¥6,000／¥8,000 に（gpt-image-2.6-sunburst の編集で文字だけ。PNG 1,355,484 → 1,345,934 B・webp 82,788 → 85,484 B）
- `xtp3/assets/images/pricing_keyvisual.png／.webp`（1536×1024・同じく参照なし）: 真ん中 ¥2,980〜 → ¥10,000〜・「アドオン1つ同梱」→「アドオン1つプレゼント」、右 ¥19,800 → ¥30,000・「単品計¥23,000相当」→「個別にそろえると¥35,000〜」・「¥3,200お得」→「¥5,000〜¥7,000お得」（PNG 1,426,802 → 1,395,040 B・webp 91,312 → 95,044 B）
- 27_xtp3-lp・11_Market に置いてある同じ名前の絵と同じバイト（作った道具は ClaudeCompany の `scripts/blog_assets/gen_xtp3_keyvisual_price_up_gpt.py`）

---

## Version History

- ver1.0 / 2026-12-18 / 新規作成（XTP3 の金額の差し替えを記録）
- ver1.1 / 2026-12-18 / Amazon LP のベース必須への差し替えを追記
- ver1.2 / 2026-12-18 / キービジュアル 2 種の作り直しを追記
