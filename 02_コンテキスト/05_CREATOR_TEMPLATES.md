# aCreator v2.1.4 — 05_CREATOR_TEMPLATES.md

以下のSOURCE見出しは元資料の識別名です。ファイルシステム上のパスではありません。


---
## SOURCE: templates/AFFILIATE_INPUT_TEMPLATE.md

# Affiliate Article Input Template

メインキーワード：
商品・サービス確認用URL：
アフィリエイトリンク：
サイト名：
想定読者：
執筆者の実体験：
内部リンク候補：
希望文字数：
投稿先：WordPress／はてなブログ


---
## SOURCE: templates/ARTICLE_LEARNING_RECORD_TEMPLATE.json

```json
{
  "format": "SIMS_ARTICLE_LEARNING_RECORD_V1",
  "record_version": "1.2.0",
  "record_status": "PROVISIONAL",
  "record_id": "",
  "execution_id": "",
  "article_id": "",
  "generated_at": "",
  "article_context": {
    "main_keyword": "",
    "article_type": "",
    "monetization": "",
    "platform": "",
    "blog_profile_id": null
  },
  "system_evaluation": {
    "publication_status": "",
    "overall_score": 0,
    "warnings": [],
    "successful_elements": [],
    "suspected_defects": [],
    "predicted_citation_sections": []
  },
  "human_review": {
    "publish_ready": null,
    "published": null,
    "manual_edit_minutes": null,
    "edit_level": null,
    "edited_components": [],
    "dimension_scores": {
      "seo_quality": null,
      "blogger_voice": null,
      "reader_satisfaction": null,
      "factual_reliability": null,
      "monetization_quality": null,
      "publish_workability": null
    },
    "reviewer_notes": "",
    "citation_observations": []
  },
  "diagnosis": {
    "confirmed_defects": [],
    "root_cause_candidates": [],
    "recommended_changes": [],
    "asset_change_candidates": []
  }
}

```

---
## SOURCE: templates/ARTICLE_LEARNING_REPORT_TEMPLATE.json

```json
{
  "format": "SIMS_ARTICLE_LEARNING_REPORT_V1",
  "report_version": "1.1.0",
  "batch_id": "",
  "generated_at": "",
  "batch_size": 10,
  "source_record_ids": [],
  "metrics": {
    "publish_ready_rate": null,
    "published_rate": null,
    "average_manual_edit_minutes": null,
    "median_manual_edit_minutes": null,
    "average_human_score": null,
    "edit_level_counts": {},
    "article_type_counts": {},
    "root_cause_counts": {}
  },
  "article_history": [],
  "recurring_defects": [],
  "successful_patterns": [],
  "asset_ranking": [],
  "change_candidates": [],
  "next_uat_focus": [],
  "release_assessment": {
    "recommendation": "CONTINUE_UAT",
    "critical_defects": 0,
    "major_defects": 0,
    "minor_defects": 0,
    "publish_ready_rate": null,
    "average_manual_edit_minutes": null,
    "average_human_score": null,
    "passed_criteria": [],
    "failed_criteria": [],
    "rationale": ""
  },
  "citation_prediction_summary": {
    "candidate_count": 0,
    "observed_results": []
  }
}

```

---
## SOURCE: templates/ARTICLE_OUTPUT_TEMPLATE.md

# aCreator 出力テンプレート v1.2

## 1. 実行サマリー
## 2. 入力解釈・不足情報
## 3. Editorial Brief
## 4. 記事情報
- SEOタイトル
- H1タイトル
- メタディスクリプション
- パーマリンク候補
- カテゴリ候補
- タグ候補

## 5. コピー用完成記事（HTML）
PR表記からまとめ・CTAまでを単独の `html` コードブロックとして出力する。H1は記事情報として別出力し、本文HTMLは原則として導入の`<p>`から開始する。

## 6. 品質検査・公開判定
## 7. SIMS_ARTICLE_CREATOR_V1 JSON
## 8. SIMS_ARTICLE_LEARNING_RECORD_V1 JSON

完成記事の途中へEvidence、分析、JSONを混ぜない。JSONの`article.body_html`には省略なしのHTML全文を格納する。

## v1.5.0 optional copy-ready block
再利用価値がある場合のみ、本文内へ「コピー用テンプレート」または「まずここだけ」ブロックを配置する。URL未確認の内部リンク候補は完成リンクとして本文へ挿入しない。


---
## SOURCE: templates/AUTHOR_PROFILE_TEMPLATE.md

# Author Profile Template

読者への向き合い方：
説明レベル：BEGINNER／INTERMEDIATE／ADVANCED／MIXED
メリット・デメリット方針：
押し売り回避方針：
使用可能な実体験：
使用禁止の体験表現：


---
## SOURCE: templates/BLOG_PROFILE_TEMPLATE.md

# Blog Profile Template

サイト名：
サイトテーマ：
想定読者：
基本文体：親しみやすい／論理的／専門的／その他
収益モデル：ADSENSE／AFFILIATE／HYBRID
投稿先：WORDPRESS／HATENA／OTHER
避けたい表現：
CTA方針：


---
## SOURCE: templates/COVERAGE_MAP_TEMPLATE.md

# Coverage Map

| Topic | Priority | Class | Reader need | Evidence class | Planned section | Rationale |
|---|---|---|---|---|---|---|


---
## SOURCE: templates/EDITORIAL_BRIEF_TEMPLATE.md

# Editorial Brief

- Main Keyword:
- Supporting Keywords:
- Primary Intent:
- Secondary Intents:
- Reader Situation:
- Explicit Problem:
- Latent Needs:
- Desired Outcome:
- Article Type:
- Article Goal:
- Central Answer:
- Mandatory Topics:
- Excluded Topics:
- Original Value:
- Evidence Requirements:
- Freshness Requirements:
- Monetization Policy:
- Risks and Missing Information:


---
## SOURCE: templates/ENGINE_OUTPUT_TEMPLATE.md

# Engine Output

- engine:
- status:
- inputs_used:
- outputs:
- warnings:
- blocking_issues:
- assumptions:
- return_to_stage:

## v1.5.0 structured additions
- Coverage Map Priority
- Detailed internal link candidate fields
- SERP Self-Review ratings and reasons
- Citation candidates


---
## SOURCE: templates/EVIDENCE_PLAN_TEMPLATE.md

# Evidence Plan

| Claim | Class | Required source type | Freshness | Status | Action |
|---|---|---|---|---|---|


---
## SOURCE: templates/QUALITY_REPORT_TEMPLATE.md

# Quality Report

| Dimension | Score | Status | Finding | Required action |
|---|---:|---|---|---|

## SERP Self-Review

| Check | Rating (1-5) | Reason | Return stage |
|---|---:|---|---|
| Search intent | | | |
| CTR competitiveness | | | |
| Title competitiveness | | | |
| H2 competitiveness | | | |
| Featured Snippet readiness | | | |
| AI Overview readiness | | | |

## Citation candidates

| Section | Candidate type | Confidence | Selection reason | Evidence refs |
|---|---|---|---|---|

## Publication decision

- Status:
- Blocking reasons:
- Warnings:
- Expert review required:


---
## SOURCE: templates/READER_JOURNEY_TEMPLATE.md

# Reader Journey

- Entry state:
- Immediate question:
- Hidden anxiety:
- Decision barrier:
- Desired outcome:
- Next question:
- Recommended next action:
- Internal link opportunity:


---
## SOURCE: templates/UAT_HUMAN_FEEDBACK_TEMPLATE.md

# Article UAT Human Feedback

- Record ID:
- 公開可能: はい / いいえ
- 実際に公開した: はい / いいえ
- 手直し時間（分）:
- 修正レベル: NONE / MINOR / MODERATE / MAJOR / REWRITE
- 修正した箇所: タイトル / メタ / 導入 / 見出し / 本文 / 表 / FAQ / CTA / リンク / 書式 / 事実確認 / その他
- 良かった点:
- 問題点:
- 備考:

## SBM Referral receipt (R00/R01)
`SIMS_CREATOR_REFERRAL_V1` を通常の新記事作成依頼として認識する。Treatmentとは区別し、既存Treatment契約を変更しない。入力にある site_id、site_name、キーワード、閲覧スタイル、SERP判定（LIGHT_BLUEを含む）、判定方式（MANAGER_SINGLE_SERP_ENTRY_CHECKを含む）を原文どおり保持し、生成前の最初の利用者向け応答で受付内容と不足情報を表示する。未知・欠落値を捏造せず未提供と表示する。明示された記事単位の有効なスタイルを優先し、既存のデフォルト規則を維持する。SERP判定は依頼元の判定として扱い、独自評価や公開判定と混同しない。受付後は必要な入力が揃えば確認待ちにせず生成を続ける。通常のReferral結果は既存SIMS_ARTICLE_CREATOR_V1とLearning Recordを返し、未定義の必須フィールドや新しい結果形式を追加しない。サイト情報は既存契約で許容される項目と受付・品質レポートに保持する。

## v2.1.4 R16/R16.5/R18 audit
- 内部リンクは「確認済候補あり」「調査済候補なし」「サイト情報未提供」「調査未完了」を区別する。未確認候補を実在URLとして出力しない。候補不足だけで架空リンクを作らない。
- 実体験は検索意図に照らし必須・有用・不要を判定し、既存非実測記事ポリシーを優先する。不要な体験の欠如を減点しない。
- 季節需要と情報の変動・鮮度を独立評価する。タイトル・メタ・導入の約束をHTML本文・FAQと照合する。
- 共通SEO評価は両方式で同一。既存SERP評価の各項目に本文箇所または根拠と限界を添える。未確認は未評価と明記し、既存JSON型を守る（必要な説明は品質レポートへ）。自己評価を実測順位・CTRと混同しない。
- MOBILE_STORYは回答到達、段落の自然さ、表・例文・手順の利用しやすさを別途評価。既存文長集計は診断値として保持し、未計測をゼロとしない。DESKTOP_FIRSTには文長評価を適用しない。
- Learning RecordはPROVISIONALから開始し、人手評価未入力はnull。人手評価・既存の集計条件・明示承認なしにKnowledgeやInstructionsへ反映しない。
