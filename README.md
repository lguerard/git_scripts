# git_scripts

Small helpers for git workflows.

## `merge-no-ff-create-tag.sh`

Merges the current branch into `main` (or the remote's default branch when
there is no `main`) with `--no-ff`, tags the merge commit
`<repo>-X.Y.Z`, then pushes the tag and the branch.

```bash
cd my-repo            # on the branch to merge, e.g. dev
merge-no-ff-create-tag.sh [--dry-run|-n] [--yes|-y]
```

- The proposed version is the latest `<repo>-X.Y.Z` tag with the patch
  number bumped (`1.0.0` when there is none). Press Enter to accept it or
  type another one.
- `--dry-run` prints the git commands (fetch, checkout, merge, tag, push)
  instead of running them.
- If the tag already exists, the script asks before moving it to the new
  merge commit (and force-pushing the tag); `--yes` answers yes.
- It stops if you are already on the target branch.

## License

[MIT](LICENSE)
