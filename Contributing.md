<!--- ## Projects --->
<!--- Checkout our [GitHub project](Link here) to see what should be done. (WIP) --->

## Workflow

```mermaid
---
title: Example Workflow
---
%%{
    init: {
        'gitGraph': {
            'showCommitLabel': false,
            'mainBranchName': 'master'
        }
    }
}%%
gitGraph
    commit tag: "1.2.0"
    branch dev order: 3
    checkout dev
    branch cultures order: 4
    checkout cultures
    commit
    commit
    checkout dev
    merge cultures tag: "1.3.0-alpha.1"
    checkout master
    branch hotfix order: 1
    branch debug order: 2
    commit
    commit
    checkout dev
    branch journal-entries order: 4
    checkout journal-entries
    commit
    commit
    checkout dev
    branch economy order: 4
    checkout economy
    commit
    checkout journal-entries
    commit
    checkout debug
    commit
    checkout hotfix
    merge debug tag: "1.2.1-rc.1"
    checkout master
    merge hotfix tag: "1.2.1"
    checkout dev
    merge hotfix
    checkout economy
    commit
    checkout dev
    merge economy tag: "1.3.0-beta.1"
    checkout journal-entries
    commit
    merge dev
    commit
    checkout dev
    merge journal-entries tag: "1.3.0-beta.2"
    branch release order: 3
    commit
    commit
    checkout dev
    merge release tag: "1.3.0-rc.1"
    checkout master
    merge dev tag: "1.3.0"
```

### Versioning

|      Type       | Description              |
|:---------------:|:-------------------------|
| `*.*.*-alpha.*` | Adding Features          |
| `*.*.*-beta.*`  | Polishing added features |
|  `*.*.*-rc.*`   | Release Candidate        |
|     `*.*.*`     | Release                  |

### Branches

|                                       Branch                                       | Description                                                                                                                                                                                                                      |
|:----------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    [`master`](https://github.com/TwilyLighty/Project-Twilight-2.0/tree/master)     | Version-bumping<br>This goes to the Steam Workshop page<br>**Do NOT commit directly to this branch**                                                                                                                             |
|       [`dev`](https://github.com/TwilyLighty/Project-Twilight-2.0/tree/dev)        | Integration of all the other feature branches<br>Playtest occurs at this stage before release<br>Can be merged into `master` through version-bumping PRs<br>**Do NOT commit directly to this branch**                            |
|    [`hotfix`](https://github.com/TwilyLighty/Project-Twilight-2.0/tree/hotfix)     | Hotfixes from issues directly from `master`<br>Created when an issue is detrimental to the function of the mod<br>Can be merged into `master` and `dev` through version-bumping PRs<br>**Do NOT commit directly to this branch** |
|       [`feature`](https://github.com/TwilyLighty/Project-Twilight-2.0/pulls)       | Active development of each named feature branch<br>Can be merged into `dev` through regular PRs<br>**Commit to these branches**                                                                                                  |
| [`feature-subfeatures`](https://github.com/TwilyLighty/Project-Twilight-2.0/pulls) | Active development of a part of a feature<br>Untested and largely experimental changes<br>Can be merged into its base `feature` branch through regular PRs<br>**Commit to these branches**<br>                                   |


