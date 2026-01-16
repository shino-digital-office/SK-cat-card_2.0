# ModeUI v1.x Technical Specification

本書は、ModeUI v1.x の技術仕様を定義する公式仕様書である。

---

## 1. 概要

ModeUI v1.x は、画面を「UI 操作専用モード」に切り替えて使用する  
モード型 UI アーキテクチャである。

ModeUI が有効な間、通常の紙面（Paper World）は無効化され、  
ユーザーの操作対象は ModeUI World のみに限定される。

---

## 2. 世界構造

| World        | 状態              |
| ------------ | ----------------- |
| Paper World  | 通常閲覧状態      |
| ModeUI World | UI 操作専用モード |

いずれか一方のみがアクティブとなる。

---

## 3. コア構成要素

| 要素            | 役割                 |
| --------------- | -------------------- |
| `.modeui`       | ModeUI ルート要素    |
| `.ui-overlay`   | 世界切替制御レイヤー |
| `data-ui-open`  | モードへの入口       |
| `data-ui-close` | モードからの出口     |
| `aria-hidden`   | 世界の可視状態制御   |
| `body.locked`   | スクロールロック制御 |

---

## 4. モード遷移仕様

### 4.1 モード突入

以下の属性を持つ要素がクリックされた場合、ModeUI が起動する：

[data-ui-open="ui-name"]

処理内容：

| 操作                              |
| --------------------------------- |
| Paper World → aria-hidden="true"  |
| 対象 ModeUI → aria-hidden="false" |
| overlay 表示                      |
| body に `locked` クラス付与       |

### 4.2 モード離脱

以下の操作でモードを解除する：

- `[data-ui-close="ui-name"]` クリック
- `.ui-overlay` クリック

処理内容：

| 操作                              |
| --------------------------------- |
| ModeUI → aria-hidden="true"       |
| Paper World → aria-hidden="false" |
| overlay 非表示                    |
| body の `locked` 削除             |

---

## 5. 対応 UI タイプ

| UI タイプ     | 用途                   |
| ------------- | ---------------------- |
| ModeUI Drawer | ナビゲーションメニュー |
| ModeUI Modal  | ダイアログ / フォーム  |

---

## 6. JS 責務分離ポリシー

JavaScript の責務：

- モード遷移管理（openUI / closeUI）
- `aria-hidden` の切替
- body ロック制御

※ UI の見た目・アニメーションは CSS のみで制御する

---

## 7. v1.x の制限

| 制限項目     | 内容          |
| ------------ | ------------- |
| 同時表示     | 常に 1UI のみ |
| 多重モード   | 非対応        |
| ネストモード | 非対応        |
| 背景操作     | 常に不可      |

---

## 8. 設計原則

- すべての ModeUI は同一設計で量産可能
- 見た目と挙動の分離
- World 切替を唯一の責務とする

---

## 9. 設計哲学

ModeUI は「UI 部品」ではなく、  
**世界を切り替えるための設計レイヤーである。**
