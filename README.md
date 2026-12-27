# pre-release-review

English · [简体中文](README.zh-CN.md)

An agent skill for reviewing a change or a whole project before release. Give your coding agent a release candidate, confirmed requirements, and any verification evidence. The report explains what changed, which paths the evidence covers, and what still stands in the way of a release.

## Use it

Place this repository in a skills directory supported by your agent. Keep the folder name `pre-release-review` and [SKILL.md](SKILL.md) at its root. You can also use the review instructions directly.

**The report follows the language of your request.** You can specify a different output language. Code identifiers keep their original spelling.

For a change review, give the agent a baseline and an acceptance criterion.

> Use pre-release-review to compare this branch with main. Guests must not see delisted products in listings, search results, or detail pages. Our regression report covers only listings. Check the affected paths and explain which evidence is still missing.

For a first release, specify the candidate commit, target environment, and critical workflows. Ask for a phased review of the whole project.

## What gets reviewed

The agent follows the same workflow across seven dimensions.

| Dimension | Question |
| --- | --- |
| Business logic | Which confirmed rule authorizes the state transition? |
| Security and reliability | What persists after a failure, and is retry safe? |
| Business scope and impact | Which existing callers inherit the change? |
| Database tables and fields | How will the migration affect old records and active queries? |
| Reference data and enums | How do existing filters and reports handle a new value? |
| APIs, permissions, and data boundaries | Where does the server enforce access to each record? |
| Project conventions and maintainability | How many implementations of the same rule must stay in sync? |

[Read the author's walkthrough in Chinese](https://www.soulful.cc/archives/pre-release-review-guide).

## Read the recommendation

In the catalog example, a passing listing test leaves search and detail pages unverified unless other evidence covers them. A confirmed serious defect in any one path can block release while the other checks are still pending.

The review applies the first matching decision below. Each finding includes its location, evidence, impact, and a way to verify the fix.

1. **Block release** for a confirmed critical or high-severity issue, a mandatory security violation, or an explicit blocker.
2. **Hold for evidence** if a critical check is missing, a critical phase is incomplete, or coverage is unclear.
3. **Fix and re-review** when critical evidence is complete but a required pre-release action remains open.
4. **Recommend release** once all applicable critical checks pass and all required pre-release actions are closed.

The recommendation applies to the reviewed candidate and environment. The team makes the release decision.

## License

[MIT](LICENSE)
