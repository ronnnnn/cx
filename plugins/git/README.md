# Git Plugin

Codex 向けの Git / GitHub ワークフロー plugin です。

## Skills

- `git:commit`
- `git:japanese-text-style`
- `git:pr-auto`
- `git:pr-ci`
- `git:pr-create`: 未コミットの変更は推奨メッセージで確認なしにコミットし、Ready for review の PR を作成します。
- `git:pr-explain`
- `git:pr-fix`
- `git:pr-review`
- `git:pr-status`
- `git:pr-update`
- `git:pr-watch`
- `git:wt`

## Notes

- PR、CI、worktree などの Git / GitHub workflow を skill ごとに分けています。
- ローカル変更レビューは `dev:review` に移設しています。
- コミットや push は、repo の `AGENTS.md` で確認必須にされている場合、その境界を優先します。
