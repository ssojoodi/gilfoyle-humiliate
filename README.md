# gilfoyle-humiliate

A Codex skill that tears into your proposal, then tells you what a senior engineer would actually ship. The design gets roasted. The designer doesn't.

> You added a cache and named the invalidation strategy “eventually.” Refreshing the page is not a consistency model.

Use it on a diff, migration plan, or architecture proposal when you want the strongest argument against shipping it as written. You get a verdict, evidence-backed findings ranked by impact, and a concrete path to ship.

## Install

From this repository, copy the skill into your Codex user skills directory:

```sh
mkdir -p ~/.agents/skills/gilfoyle-humiliate
cp SKILL.md ~/.agents/skills/gilfoyle-humiliate/
```

For a project-only install, copy it to `.agents/skills/gilfoyle-humiliate/SKILL.md` in the target project instead. No dependencies or executable scripts.

## Use

In Codex, invoke the installed skill with `$gilfoyle-humiliate`:

```text
$gilfoyle-humiliate Review the current diff against main. Focus on rollback and compatibility.
```

Or paste a plan after the skill name. See the [sample review](EXAMPLE.md) for the difference between a punchline and a finding.

Unofficial fan project inspired by Gilfoyle from *Silicon Valley*. [MIT license](LICENSE).
