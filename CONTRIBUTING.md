# 如何参与 Amplified Individual · Contributing

> 本指南适用于本组织内所有仓库;开 PR / issue 时会自动提示阅读。
> 中文在前,English 在后(This guide applies to all repositories; Chinese first, English below).

---

# 中文

**一句话:** Fork 仓库 → 克隆你的 fork → 建分支 → 修改并本地验证 → 推到你的 fork → 向组织的仓库发 **Pull Request** → 等 review 合并。**永远不要直接 push 到 `main`。**

## 1. 开始之前

- 有 GitHub 账号,并阅读该仓库的 `README.md`。
- 贡献通过 **Fork + Pull Request**,由 owner 审核后合并。
- 如果你只是组织 member(默认只读),这正是预期的:fork 到自己名下再提 PR。

## 2. Fork(重要)

- 在组织仓库右上角点 **Fork**,fork 到你自己的账号。**不要**用"下载 / 新建仓库 / 复制粘贴"——那不是 fork,无法把 PR 发回组织仓库。
- **可见性:**
  - 父仓库是 **private** → 你的 fork 也是 **private**(只有你能看到)。组织需在 *Settings → Member privileges* 开启 **Allow forking**。
  - 父仓库是 **public** → fork 一定是 **public**;GitHub 不允许把 public 仓库的 fork 设为私有。

## 3. 克隆你的 fork

```sh
git clone https://github.com/<你的用户名>/<仓库名>.git
cd <仓库名>
# 加一个指向上游(组织仓库)的 remote,便于同步
git remote add upstream https://github.com/Amplified-Individual/<仓库名>.git
```

## 4. 新建分支

```sh
git checkout -b fix/short-description
```

命名建议:`feat/…`(新功能)、`fix/…`(修 bug)、`docs/…`(文档)、`content/…`(文案素材)。

## 5. 修改并本地验证

- **网站仓库**:用本地服务器预览,**不要**直接双击 HTML。
  ```sh
  python3 scripts/serve.py 8000   # 打开 http://localhost:8000
  ```
- 跑测试:
  ```sh
  node --test tests/*.test.mjs
  python3 -B -m unittest discover -s tests -p 'test_ranges.py'
  node scripts/sync-cases.mjs --check
  ```
- 其它仓库(program / oer)按各自 `README.md` 的验证方式执行。

## 6. 提交

- 小而聚焦,一次 PR 做一件事。
- 提交信息说明**改了什么、为什么**。
- **不要**提交:`secrets`、`.env`、密钥、原始完整访谈视频、个人联系方式、授权文件、内部台账。

## 7. 推到你的 fork

```sh
git push -u origin fix/short-description
```

## 8. 发起 Pull Request

- 回到**组织仓库**,点击 **Compare & pull request**。
- **base** = 组织仓库的 `main`;**compare/head** = 你 fork 的分支。
- 填写自动出现的 **PR 模板**:改了什么、关联 issue、自查清单,UI 改动附截图。

## 9. 审查与合并

- 由 owner 审核;可能要求修改。你在**自己的分支**继续 `commit + push`,PR 会自动更新。
- **不要**自己合并自己的 PR,也不要往 `main` 直接推。
- 合并后(通常 squash),删除分支。

## 10. 保持 fork 同步

```sh
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

或直接在 GitHub 上点 **Sync fork**。

## 11. 内容与素材规则

- 真实、有来源;关键叙述标**时间码**。
- **原话 ≠ 编辑归纳 ≠ 提问 ≠ 翻译**,四者分清。
- 素材需受访者**同意**;授权范围未确认前不公开。
- 中文占位稿、英文字幕自动稿等**占位内容不要擅自补写或当成定稿**。
- 大文件(视频 / 超大图片)按约定存放,不进仓库。

## 12. 遇到问题

- 开一个 **issue** 说明问题,或在 PR 里 @ 相关 owner。

## 提交前自查

- [ ] 我从**自己的 fork 分支**发 PR,没有直接 push `main`
- [ ] 已在本地跑测试并预览
- [ ] 没有 secrets / `.env` / 密钥
- [ ] 没有大视频或私人资料
- [ ] 内容真实、有来源、尊重占位与授权

---

# English

**TL;DR:** Fork the repo → clone your fork → create a branch → edit and verify locally → push to your fork → open a **Pull Request** to the org repo → wait for review and merge. **Never push directly to `main`.**

## 1. Before you start

- Have a GitHub account and read the repository's `README.md`.
- Contributions go through **Fork + Pull Request**, reviewed and merged by an owner.
- If you're a member with read-only access, that's by design: fork it, then open a PR.

## 2. Fork (important)

- Click **Fork** (top-right of the org repo) to fork to your own account. Do **not** use download / new-repo / copy — a plain copy is not a fork and **cannot** open a PR back to the org repo.
- **Visibility:**
  - If the parent repo is **private**, your fork is **private**. The org must enable **Allow forking** under *Settings → Member privileges*.
  - If the parent repo is **public**, the fork is **public**; GitHub does not allow a private fork of a public repo.

## 3. Clone your fork

```sh
git clone https://github.com/<your-username>/<repo>.git
cd <repo>
# add a remote pointing at the upstream (org) repo, to keep in sync
git remote add upstream https://github.com/Amplified-Individual/<repo>.git
```

## 4. Create a branch

```sh
git checkout -b fix/short-description
```

Naming: `feat/…`, `fix/…`, `docs/…`, `content/…`.

## 5. Edit and verify locally

- **Website repo:** preview with the local server — do **not** double-click the HTML.
  ```sh
  python3 scripts/serve.py 8000   # open http://localhost:8000
  ```
- Run tests:
  ```sh
  node --test tests/*.test.mjs
  python3 -B -m unittest discover -s tests -p 'test_ranges.py'
  node scripts/sync-cases.mjs --check
  ```
- For other repos (program / oer), follow the verification steps in their `README.md`.

## 6. Commit

- Keep PRs small and focused — one thing per PR.
- Explain **what** changed and **why**.
- **Never commit:** secrets, `.env`, keys, raw full interviews, personal contact info, consent forms, internal records.

## 7. Push to your fork

```sh
git push -u origin fix/short-description
```

## 8. Open a Pull Request

- Go to the **org repo** and click **Compare & pull request**.
- **base** = the org repo's `main`; **compare/head** = your fork's branch.
- Fill in the auto-loaded **PR template**: what changed, related issue, checklist, and screenshots for UI changes.

## 9. Review and merge

- An owner reviews and may request changes. Keep committing to **your branch**; the PR updates automatically.
- **Do not** merge your own PR or push directly to `main`.
- After merge (usually squash), delete the branch.

## 10. Keep your fork up to date

```sh
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

Or click **Sync fork** on GitHub.

## 11. Content and media rules

- Be truthful and sourced; tag key claims with **timecodes**.
- Keep **original quotes ≠ editorial summaries ≠ questions ≠ translations** clearly separate.
- Media requires **consent**; don't publish before the allowed scope is confirmed.
- Don't fill in placeholders (Chinese drafts, auto captions) or treat them as final.
- Large files (video / huge images) go to the agreed storage, not the repo.

## 12. Need help

- Open an **issue**, or @ an owner in the PR.

## Pre-PR checklist

- [ ] Opened from my own fork branch, no direct push to `main`
- [ ] Ran tests and previewed locally
- [ ] No secrets / `.env` / keys
- [ ] No large media or private data
- [ ] Truthful, sourced, respects placeholders and consent
