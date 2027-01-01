# Issue tracker: GitHub

このリポジトリの Issue と仕様は GitHub Issues（`itsuki-yamada/accompany`）で管理する。操作には `gh` CLI を使う。

ストーリーの書き方・粒度・GitHub Project #6 の運用（Project ID / Status field ID / Status option ID など）は [docs/story-management.md](../story-management.md) に従う。

## Conventions

- **Issue を作成する**: `gh issue create --title "..." --body "..."`。複数行の本文はヒアドキュメントを使う。ストーリーを Project #6 に載せる場合は [docs/story-management.md](../story-management.md) の手順に従う。
- **Issue を読む**: `gh issue view <number> --json number,title,body,labels,comments`。
- **Issue 一覧を取る**: `gh issue list --state open --limit 200 --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`（必要に応じて `--label` や `--state` を付ける）。
- **sub-issue にする**: `gh issue create --parent <parent> ...`、または作成後に `gh issue edit <parent> --add-sub-issue <child>`（`gh` 2.94+）。古い `gh` の場合は `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`（数値の database id。下記 Blocking と同じ）。sub-issues が使えない場合は子 Issue 本文の先頭に `Part of #<parent>` を書く。
- **Blocking**: GitHub の native issue dependencies を使う。`gh issue create --blocked-by <n>,<n> ...` または `gh issue edit <child> --add-blocked-by <blocker>`（`gh` 2.94+）。古い `gh` の場合は `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`（`gh api repos/<owner>/<repo>/issues/<n> --jq .id` で取得した数値の database id を使う。`#number` や `node_id` ではない）。使えない場合は子 Issue 本文の先頭に `Blocked by: #<n>, #<n>` を書く。すべての blocker が close されたら着手可能。
- **open な blocker 数を数える**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`（open のみ。0 なら着手可能）。`gh issue view <n> --json blockedBy` は closed も含むため、`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'` で絞る。
- **コメントする**: `gh issue comment <number> --body "..."`
- **ラベルの付与・削除**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **close する**: ストーリーのプルリクが `main` にマージされた場合は Done にして close してよい。それ以外（プルリクを伴わないストーリー、Not planned で閉じる場合など）は close や Done への変更の前に人間の確認を取る（[AGENTS.md](../../AGENTS.md)）。手順は `gh issue comment <number> --body "..."` で理由を残してから `gh issue close <number>` を実行する（すでに閉じた Issue に対して `gh issue close --comment` を使うと、コメントが落ちても終了コード 0 になる）。対応しない場合は `gh issue close <number> --reason "not planned"` を使う。

リポジトリは `git remote -v` から推定する（クローン内では `gh` が自動で推定する）。

Issue は必ずユーザー自身のリポジトリに作成し、`mattpocock/skills` には作成しない。fork では `gh` が upstream を向くことがあるため、セッションで初めて `gh issue create` を実行する前に `gh repo view --json nameWithOwner` で作成先を確認し、想定外ならユーザーに確認する。

## Pull requests as a triage surface

**PRs as a request surface: no.** _（外部 PR を機能リクエストとして扱う場合は `yes` に変更する。`/triage` がこのフラグを参照する。）_

`yes` にした場合は、`gh pr` を使って Issue と同じラベル・状態で扱う。

- **PR を読む**: `gh pr view <number>` のあと `gh pr view <number> --comments`（非 TTY では `--comments` は本文を出さずコメントのみ出力する）。差分は `gh pr diff <number>`。
- **triage 対象の外部 PR 一覧**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **コメント / ラベル / close**: `gh pr comment`、`gh pr edit --add-label` / `--remove-label`、`gh pr close`。

GitHub は Issue と PR で番号空間を共有するため、`#42` はまず `gh pr view 42` で解決し、見つからなければ `gh issue view 42` にフォールバックする。

## When a skill says "publish to the issue tracker"

GitHub Issue を作成する。タイトル・粒度・sub-issue の扱い・Project への追加は [docs/story-management.md](../story-management.md) に従う。

## When a skill says "fetch the relevant ticket"

上記「Issue を読む」に従って取得する。

## Wayfinding operations

`/wayfinder` が使う。**map** は 1 つの Issue で、子 Issue をチケットとして束ねる。

- **ラベルの準備**: `wayfinder:*` ラベルは未作成。初回に `gh label list --search wayfinder` で確認し、足りないものを `gh label create "wayfinder:<name>"` で作る（`map` / `research` / `prototype` / `grilling` / `task`）。
- **Map**: `wayfinder:map` ラベルを付けた 1 つの Issue（本文に Notes / Decisions-so-far / Fog を持つ）。`gh issue create --label wayfinder:map`。
- **Child ticket**: map に GitHub sub-issue として紐づける（上記「sub-issue にする」）。sub-issues が使えない場合は map 本文のタスクリストに追加し、子 Issue 本文の先頭に `Part of #<map>` を書く。ラベルは `wayfinder:<type>`（`research` / `prototype` / `grilling` / `task`）。着手したら担当者に assign する。
- **Blocking**: 上記「Blocking」を参照。
- **Frontier query**: map の open な sub-issue のうち、assignee なし・open blocker なしのものを map 順で取得し、先頭を選ぶ。`gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`。sub-issues が使えない場合は map 本文のタスクリストを読み、assignee 付きや `Blocked by` に open な Issue があるものを除く。
- **Claim**: `gh issue edit <n> --add-assignee @me`（セッション最初の書き込みとして行う）。
- **Resolve**: `gh issue comment <n> --body "<answer>"` → `gh issue close <n>` の順に実行し（プルリクを伴わないため、close の前に人間の確認を取る）、map の `## Decisions so far` に要点とリンクを追記する。
