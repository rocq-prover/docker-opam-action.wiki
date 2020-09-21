As all other GitHub Actions, docker-coq-action follows some `Git flow` − with `master` as developing branch, and `v1` (resp. `v2`…) as release branch(es), assuming `v1` / `v1.x.y` follow semantic versioning.

(As an aside, the `v1` git reference is implemented as a branch, rather than a "moving tag", to be closer to standard Git conventions.)

## Steps to be done by the maintainers

* Merge the PRs in `master`

* Release the tag (assuming it is `v1.1.0`) from your local machine:

    ```
    cd .../docker-coq-action
    git checkout master
    git pull
    
    git tag -n  # inspect the existing tags
    git tag -s v1.1.0 -m v1.1.0
    gitk

    git checkout v1
    git merge v1.1.0  # should be fast-forward
    gitk

    git push origin v1.1.0
    git push -n
    git push
    ```

* Make a GitHub release, following somewhat [this template](https://github.com/coq-community/docker-coq-action/releases/tag/v1.1.0):

    `docker-coq-action v1.1.0`
    ```
    New features:
    * List installed packages before build (PR #24 by @liyishuai)
    * Make `opam_file` optional (PR #27 by @erikmd)  
      → if omitted, it defaults to `"."`, installing all `./*.opam` packages from this directory.
    
    Details: https://github.com/coq-community/docker-coq-action/compare/v1.0.1...v1.1.0
    ```