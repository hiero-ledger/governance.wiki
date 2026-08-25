## Meeting Link

[Here](https://zoom-lfx.platform.linuxfoundation.org/meeting/99574473075?password=deff3fc9-0e80-4877-80de-91499b5480e9)

## Agenda

| # | Topic | Owner | Time |
|---|-------|-------|------|
| 1 | TSC candidate nominations — Sep 2026 election | Jessica | 10 min |
| 2 | Inactive committers and maintainers clean up | Jessica/Sophie/Hendrik | 15 min |
| 3 | Hiero Hackers: a lower-friction sandbox for ideas and repos | Jessica | 5 min |
| 4 | Improving our OpenSSF Scorecard | [name] | 10 min |
| 5 | Improving our OpenSSF Best Practices badges | [name] | 10 min |
| 6 | Committer ladder: growing junior committers, committers, maintainers | Sophie | 10 min |

---

### 1. How to nominate yourself or someone else as a TSC candidate

The **Sep 2026 election** nomination window is **August 25 – September 8, 2026**, for **2 Maintainer seats** and **1 TSC-voted seat**.

Read more in our [blog post](https://hiero.org/blog/tsc-elections-september-2026)

- Nominations are submitted as a PR to the [governance repo](https://github.com/hiero-ledger/governance):
  - Directory: [`elections/nominees/sep-2026-election`](https://github.com/hiero-ledger/governance/tree/main/elections/nominees/sep-2026-election)
  - For a worked example of the finished format, see the [Sep 2025 election nominees](https://github.com/hiero-ledger/governance/tree/main/elections/nominees/sep-2025-election) (e.g. `Alexander-Shenshin.md`, `Georgi-Lazarov.md`, `May-Chan.md`).

---

### 2. Inactive committers and maintainers clean up

Maintainers: please vote on your respective [PRs to cleanup inactive committers and maintainers](https://github.com/hiero-ledger/governance/pulls?q=is%3Apr+is%3Aopen+inactive).

For any changes or objections, please use the PR's comments section. 

Update on responsibilities for committers and maintainers. Please review [this PR.](https://github.com/hiero-ledger/governance/pull/686)

---

### 3. Hiero Hackers: build without the process overhead

[Hiero Hackers](https://github.com/hiero-hackers) is the community's low-governance sandbox — explicitly optimized for "speed and creativity, not process": no heavy branch protection, no required review chains, minimal ceremony. It's the right home for hackathon projects, demos, prototypes, sample apps, and tutorials that don't need (or want) the full Hiero governance model yet.

**Getting your own repo there:**
1. Open an issue at [hiero-hackers/governance](https://github.com/hiero-hackers/governance/issues).
2. Include: the repo name, a short description, and (optionally) other people who should get write access.
3. A maintainer creates the repo and grants write rights to you and your co-committers — no vote, no PR review cycle.

**Discuss:** Got an idea or experiment? This is where it belongs. Anyone want to walk through creating one live on the call?

---

### 4 & 5. Improving our OpenSSF Scorecard and Open SSF Best Practices

Our repos' [Security & Scorecards dashboard](https://hiero-hackers.github.io/analytics/#tab=Security+%26+scorecards) tracks each project against the [OpenSSF Scorecard](https://scorecard.dev) checks — branch protection, code review coverage, dependency update automation, SAST, fuzzing, pinned dependencies, and more. [Open SSF Best Practices Badge](https://www.bestpractices.dev/en) requires logging in and answering some questions.

**Discuss:**
- Which repos are lowest-scoring right now, and why?
- Pick 1–2 concrete, low-effort checks to fix before the next call.
- Assign an owner per repo rather than leaving it as a group todo.

---

### 6. PR governance: growing our junior committers, committers, and maintainers

We want to bring more people up the ladder across Hiero Ledger and Hiero Hackers. Three roles, each a step up in rights and responsibility:

| Role | Qualification (typical) | Rights | Nominated by |
|---|---|---|---|
| **Junior Committer** | Regular activity over several weeks — create PRs, preliminary reviews, triage issues | GitHub Triage: assign issues, label, mark duplicates, close/reopen | Any Junior, Committer or Maintainer |
| **Committer** | Quality contributions over ~3–6 months | Create issues, create PRs, review PRs | Any Committer or Maintainer |
| **Maintainer** | Committer with a track record of project stewardship | Drives roadmap/vision, runs community meetings, reports to the TSC, highest quality reviews | Any existing Committer or Maintainer |

All three go through a PR to the relevant `config.yaml` in governance, followed by a vote among existing codeowners on that project. Full detail: [roles-and-groups.md](https://github.com/hiero-ledger/governance/blob/main/roles/roles-and-groups.md) and the [committer/maintainer FAQ](https://github.com/hiero-ledger/governance/blob/main/roles/committer-and-maintainer-faq.md).

**Discuss:** Which active contributors on your project are ready to nominate right now or who is interested?