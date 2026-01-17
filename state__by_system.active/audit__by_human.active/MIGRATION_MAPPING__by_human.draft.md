# d0t移行マッピング v1.0

**Date**: 2026-01-17  
**Status**: MIGRATION PLAN

---

## 移行方針

### 原則

1. **コピーで移行**（元は残す）
2. **重要度の高いものから**
3. **d0t文法に準拠したリネーム**
4. **既存パスは `archive/` に記録**

---

## フェーズ1: コア仕様ドキュメント（最優先）

### core/ への移行

| 元パス | 新パス | 理由 |
|--------|--------|------|
| `d0t_Library/core/d0t_manifest.json` | `d0t/core__by_system__with_read_only.v1/d0t_manifest__by_system.v1.json` | コア仕様 |

### state/freeze/ への移行（凍結済み仕様）

| 元パス | 新パス | 理由 |
|--------|--------|------|
| `d0t_Library/01_PHASE_C_FROZEN/` | `d0t/state__by_system.active/freeze__by_human.active/phase_c__by_human__with_freeze.v1/` | PHASE_C凍結 |
| `d0t_Library/90_PROJECT_LINKS/AGI_Humanity_Recovery/20260117_d0t_directory_grammar_spec_v1.0.md` | `d0t/state__by_system.active/freeze__by_human.active/spec_directory_grammar__by_human__with_freeze.v1.0.md` | 確定仕様 |
| `d0t_Library/90_PROJECT_LINKS/AGI_Humanity_Recovery/20260117_d0t_minimal_tree_template_v1.0.md` | `d0t/state__by_system.active/freeze__by_human.active/spec_minimal_tree__by_human__with_freeze.v1.0.md` | 確定仕様 |
| `d0t_Library/90_PROJECT_LINKS/AGI_Humanity_Recovery/20260117_d0t_philosophy_local_first_design.md` | `d0t/state__by_system.active/freeze__by_human.active/philosophy_local_first__by_human__with_freeze.v1.0.md` | 設計思想 |
| `d0t_Library/90_PROJECT_LINKS/AGI_Humanity_Recovery/20260117_d0t_implementation_plan.md` | `d0t/state__by_system.active/freeze__by_human.active/plan_implementation__by_human__with_freeze.v1.0.md` | 実装計画 |

---

## フェーズ2: 進行中プロジェクト

### state/open/ への移行

| 元パス | 新パス | 理由 |
|--------|--------|------|
| `d0t_Library/02_PHASE_D_COGNITIVE/` | `d0t/state__by_system.active/open__by_human.active/phase_d_cognitive__by_human.active/` | 進行中 |
| `d0t_Library/90_PROJECT_LINKS/AGI_Humanity_Recovery/` | `d0t/state__by_system.active/open__by_human.active/agi_humanity_recovery__by_human.active/` | 進行中プロジェクト |
| `d0t_Library/STATE/01_PHILOSOPHY/` | `d0t/state__by_system.active/open__by_human.active/philosophy__by_human.active/` | 哲学的探求 |
| `d0t_Library/STATE/02_RESEARCH/` | `d0t/state__by_system.active/open__by_human.active/research__by_human.active/` | 研究ノート |
| `d0t_Library/STATE/03_DESIGN/` | `d0t/state__by_system.active/open__by_human.active/design__by_human.active/` | 設計ドキュメント |

---

## フェーズ3: プロトコル・コンセプト

### state/audit/ への移行（レビュー待ち）

| 元パス | 新パス | 理由 |
|--------|--------|------|
| `d0t_Library/03_PROTOCOLS/` | `d0t/state__by_system.active/audit__by_human.active/protocols__by_human.draft/` | レビュー・更新検討 |
| `d0t_Library/04_CONCEPTS/` | `d0t/state__by_system.active/audit__by_human.active/concepts__by_human.draft/` | 概念整理 |

---

## フェーズ4: アーカイブ

### state/archive/ への移行

| 元パス | 新パス | 理由 |
|--------|--------|------|
| `d0t_Library/99_ARCHIVE/` | `d0t/state__by_system.active/archive__by_human.active/legacy__by_human.2026-01-17/` | 過去のアーカイブ |
| `d0t_Library/d0t_project_complete_structure_v1.0.md` | `d0t/state__by_system.active/archive__by_human.active/project_structure_v1.0__by_human.2026-01-17.md` | 旧構造記録 |

---

## フェーズ5: 特殊ドキュメント

### README / 継承文書

| 元パス | 新パス | 理由 |
|--------|--------|------|
| `d0t_Library/TO_THE_CHILDREN_OF_2099.md` | `d0t/state__by_system.active/freeze__by_human.active/to_children_2099__by_human__with_freeze.v1.0.md` | 継承文書（凍結） |
| `d0t_Library/LIFE_DEFINITION_AND_OUTERMOST_PHILOSOPHY_v1.0.md` | `d0t/state__by_system.active/freeze__by_human.active/life_definition__by_human__with_freeze.v1.0.md` | 哲学的核心 |

---

## 移行スクリプト実行順序

### ステップ1: コア仕様（最優先）

```bash
# 今日作成した仕様ドキュメント
cp d0t_Library/90_PROJECT_LINKS/AGI_Humanity_Recovery/20260117_d0t_*.md \
   d0t/state__by_system.active/freeze__by_human.active/
```

### ステップ2: 継承文書

```bash
# 重要な継承ドキュメント
cp d0t_Library/TO_THE_CHILDREN_OF_2099.md \
   d0t/state__by_system.active/freeze__by_human.active/to_children_2099__by_human__with_freeze.v1.0.md
```

### ステップ3: 進行中プロジェクト

```bash
# AGI_Humanity_Recoveryプロジェクト全体
cp -r d0t_Library/90_PROJECT_LINKS/AGI_Humanity_Recovery \
      d0t/state__by_system.active/open__by_human.active/agi_humanity_recovery__by_human.active/
```

### ステップ4: PHASE_C凍結

```bash
# 凍結済みフェーズ
cp -r d0t_Library/01_PHASE_C_FROZEN \
      d0t/state__by_system.active/freeze__by_human.active/phase_c__by_human__with_freeze.v1/
```

---

## 移行後の検証

### チェックリスト

- [ ] コア仕様が `freeze/` に配置されている
- [ ] 進行中プロジェクトが `open/` にある
- [ ] アーカイブが `archive/` にある
- [ ] すべてd0t文法に準拠している
- [ ] 元の `d0t_Library/` は温存されている

---

## 注意事項

### やること

1. **コピーで移行**（元は削除しない）
2. **d0t文法でリネーム**
3. **日付を付ける**（アーカイブ時）
4. **READMEを各ディレクトリに追加**

### やらないこと

1. 元ファイルを削除しない
2. 実行ファイルは移行しない
3. 一度に全部移行しない（段階的に）

---

*このマッピングは移行の指針です。実際の移行は段階的に行います。*
