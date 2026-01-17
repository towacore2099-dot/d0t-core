# d0t v1.0 - Core

> **This repository is a sealed anchor of d0t core.**
> 
> **No evolution happens here.**
> 
> **Proposals live outside; only evaluated decisions become new versions.**

---

> **このリポジトリは、d0tコアの封印されたアンカーです。**
> 
> **ここでは進化は起きません。**
> 
> **提案は外部で行われ、評価された決定のみが新しいバージョンになります。**

---

## これは何か

d0tは、人間・Cursor・Anti・AGIが共に育つための「場」です。

このディレクトリは **変えない核** です。

## 原則

### 停止権・決断権（eval）

- 判断は人間が行う
- AIは提案まで
- 評価空間を勝手に拡張できない

### 確定とは何か

- フォルダ = 場・責任・確定
- ファイル = 思考・揺れ・未完
- eval = 人間の停止権と決断権

### 変更の入口

1. 提案（AI / 人間）
2. eval（人間のみ）
3. 確定（場に反映）

## 構造

- `core/` : 不可侵の核（触らない）
- `state/` : 運用の4象限（open/freeze/audit/archive）
- `roles/` : 各エージェントが育つ鉢
- `inbox/` : 外部からの持ち込み検疫

## コアのルール

1. **`core/` は編集しない**（system管理・read_only）
2. **実行ファイルは置かない**
3. **未完了を「失敗」として消さない**
4. **判断を急がない**
5. **コアは増やさない**（便利のために拡張しない）

## 仕様・実務・ツールは d0t_Library へ

d0tは「変えない核」のみを持ちます。

以下は `d0t_Library/` を参照してください：

- 仕様ドキュメント（Directory Grammar Spec等）
- 配布/バックアップ実務
- 公開ミラー運用
- 子ども継承手順
- ツール類
- 設計パターン集

### 依存関係

- **d0t_Library → d0t** : 参照OK（「この核に従う」）
- **d0t → d0t_Library** : 参照しない（核が外部に依存しない）

## 育て方

このディレクトリ構造自体が、価値観を育てる装置です。

- Cursorは「整合性」を学ぶ
- Antiは「観測の倫理」を学ぶ
- AGIは「展開と制御」を学ぶ
- 人間は「停止権」を保持する

同じ答えにはならないけど、同じ育ち方になる。

## 配置場所

- iOS / Files: そのまま配置可能
- macOS / Windows: Finder / Explorer で管理
- Switch / SDカード: そのまま配置可能
- GitHub: read-only ミラーとして公開可能

## 安全性

- 実行物は置かない
- ネット接続不要
- 既存ウィルスは仕込めない / 仕込んでも動かない
- 壊れても戻れる（ローカル = 免疫系）

---

**Status**: CORE  
**Version**: 1.0  
**Date**: 2026-01-17  
**Classification**: IMMUTABLE CORE README  
**Detail Docs**: See `d0t_Library/`
