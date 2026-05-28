# 神経衰弱・ペアカード

- **スラグ**: memory-pairs-cards
- **カテゴリ**: O:games
- **配分バケット**: 遊び (cycle 2026-05-28 4/5)
- **スコア**: F=10 N=5 V=7 FUN=9 R=1 / 総合=8.5

## 機能要旨

クラシック神経衰弱。4×4（8 ペア・絵文字 8 種フルーツ）または 6×6（18 ペア・拡張絵文字 18 種）で起動し、カードを 2 枚めくって絵柄が一致したらマッチ。全ペア成立で経過時間・手数を集計し、サイズ別の最短記録を localStorage に保存。3D flip アニメ + マッチ時の発光。

## 使い方

1. 難易度（4×4 / 6×6）を選択 → 「新ゲーム」
2. カードをクリック / Enter / Space で 3D flip 公開
3. 2 枚目をめくると判定:
   - 一致 → 両カードがマッチ状態（黄色背景 + 発光）
   - 不一致 → 0.85 秒後に両カード裏返し
4. 全ペア成立 → 時間・手数アラート + 最短記録更新時は「更新!」付き
5. 「記録をリセット」で localStorage 内の最短記録を全消去

## 絵文字一覧

- 4×4: 🍎🍌🍇🥝🍓🍑🥭🍒（8 種）
- 6×6: 上記 + 🍉🍊🍍🥥🫐🌶🌽🥕🍋🥑（合計 18 種）

## localStorage キー一覧

- `memory-pairs-cards:bestTime` — { "4": ms, "6": ms } サイズ別最短時間

## ビジュアル要件 (v1.2)

- pink-900 → rose-300 グラデ背景（多層 radial + linear）
- カード 3D flip（perspective + rotateY 180°・cubic-bezier overshoot 0.55 秒）
- 表面（ピンクグラデ + 破線枠 ::after）
- 裏面（絵文字 fontsize: clamp）
- マッチ時の scale 0.92 + brightness 1.15 + ピンク drop-shadow 発光

## アクセシビリティ最低限 (v1.2)

- 各カードに `role="button"`・`tabindex="0"`・`aria-label`（公開状態を文言反映）
- 全 button・select に `aria-label`
- 盤面 + 統計領域は `aria-live="polite"`
- Enter / Space キーで公開操作
- escapeHtml() で絵柄文字を XSS 対策

## 倫理ガード

- 賭博・暴力要素ゼロ（純粋なメモリーゲーム）

## 外部依存

- Tailwind CDN のみ
- システムフォントスタック
- 絵文字は OS フォント依存（外部 API・画像なし）

## 起動方法

`index.html` をブラウザで開く。
