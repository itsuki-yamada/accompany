# Domain Docs

エンジニアリング系スキルがコードベースを調査するときに、ドメイン文書をどう読むかのルール。

## Before exploring, read these

- ルートの **`GLOSSARY.md`**、または
- ルートに **`GLOSSARY-MAP.md`** がある場合は、そこから参照されている各コンテキストの `GLOSSARY.md` のうち対象に関連するもの
- **`docs/adr/`**: 作業対象に関係する ADR（multi-context リポジトリでは `src/<context>/docs/adr/` も確認する）

これらのファイルが存在しない場合は**黙って進む**。不足を指摘したり、先回りで作成を提案したりしない。`/domain-modeling` スキル（`/grill-with-docs` や `/improve-codebase-architecture` から呼ばれる）が、用語や意思決定が実際に決まったときに作成する。

## File structure

このリポジトリは **single-context** 構成である。

```
/
├── GLOSSARY.md              （必要時に作成）
├── docs/
│   └── adr/                 （既存。`<issue番号>-<slug>.md` 形式）
└── app/
    ├── server/
    ├── vscode/
    └── desktop/
```

（multi-context 構成にする場合はルートに `GLOSSARY-MAP.md` を置き、コンテキストごとに `GLOSSARY.md` と `docs/adr/` を分ける。）

ADR を新規作成するときは、スキル既定の連番ではなく、対応する Issue の番号を使う（`docs/adr/<issue番号>-<slug>.md`）。書式は既存の ADR に合わせる。

## Use the glossary's vocabulary

出力でドメイン概念を名付けるとき（Issue タイトル、リファクタリング案、仮説、テスト名など）は、`GLOSSARY.md` に定義された用語を使い、避けるべき同義語へ揺らさない。

必要な概念がまだ用語集にない場合は、プロジェクトが使わない言葉を持ち込んでいる可能性（見直し）か、本当の不足（`/domain-modeling` 向けに記録）のシグナルである。

## Flag ADR conflicts

出力が既存の ADR と矛盾する場合は、黙って上書きせず明示的に示す。

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
