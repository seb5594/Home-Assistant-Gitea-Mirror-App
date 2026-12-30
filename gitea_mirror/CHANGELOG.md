# Changelog

## 3.97.1

* Dependencies: Update ghcr.io/raylabshq/gitea-mirror Docker tag to v3.97.1.

<details>
<summary>Original upstream changelog</summary>

## Fixes

- **Uploaded files wait for rate limits** (#830). When GitLab or GitHub limits requests, copying uploads now waits instead of failing file after file. If the limit stays, the rest are copied on the next sync.
- **A failed upload is a warning once** (#852), with the reason and a link. While it keeps failing for the same reason it is logged as info, also after a restart.
- When a source's rate limit made the app wait longer, some requests still went out too early. They now wait for the longer time, and the log says why when the app stops waiting.

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.97.0...v3.97.1

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.97.1)
</details>

## 3.88.1

* Clone upstream source with Git inside the Bun build stage so Supervisor BuildKit can build the app.

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.88.0).

## 3.88.0

* Build the upstream release from source with Bun 1.5.0 to preserve the JavaScript entrypoint and dependencies required by Home Assistant Ingress.
* Keep the Home Assistant base and repository-resolved APK packages; remove the obsolete mirror-state repair startup command.

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.88.0).

## 3.87.0

* 📦 Update raylabshq/gitea-mirror to 3.87.0 (was 3.85.0).

<details>
<summary>Original upstream changelog</summary>

## Changes

- **The Activity Log loads in pages** (#807). The Activity Log read the whole job history at once, and read it again every three seconds with LIVE on, so a long history made the page slow to open. It now shows the newest 100 entries and loads more as you scroll. Search, the filters, the status counts and the name list still cover the whole log, worked out by the server now. Search finds the entries whose message, details or name contain every word you type, where it used to match loosely. Export still saves every entry that passes the filters.
- **Updated libraries**: better-auth 1.7.30, Astro 7.5, React 19.3, @astrojs/react 7 and react-table 9 among them, and the patched releases of `fast-uri` and `semver`. `css-what`, which has three advisories, is no longer in the image.

## Fixes

- **SAML sign-in rejects malformed XML**. An override held the SSO plugin on `@xmldom/xmldom` 0.8, which ignores the error handler the plugin's SAML checks pass, so a malformed SAML response was parsed instead of rejected. The plugin now gets the 0.9 release it asks for.
- **A warning no longer changes an organization's status on the Organizations page**. A warning about an organization showed as its status in the list until the page was reloaded.

## Notes

- One database migration, applied on startup, which adds an index to the job history for the Activity Log. v3.86.0 still runs on the upgraded database.
- `GET /api/activities` now returns 100 entries at a time, newest first. To read further, pass the response's `nextCursor` as `before`, or ask for up to 1000 with `limit`. It also takes `status`, `type`, `name`, `repositoryId` and `q`. Entries no longer carry `itemIds` and `completedItemIds`. See [the API docs](https://gitea-mirror.raylabs.io/docs/api/).

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.86.0...v3.87.0

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.87.0)
</details>

## 3.85.0

* 📦 Update raylabshq/gitea-mirror to 3.85.0 (was 3.84.1).

<details>
<summary>Original upstream changelog</summary>

## Features

- **Sync on push** (#802, thanks @simonjohansson). Mirrors of GitHub repositories can now update seconds after a push instead of waiting for the next scheduled sync. Set `GITHUB_WEBHOOK_SECRET`, make `/api/webhooks/github` reachable from GitHub, and add a webhook with the same secret to the organization or repository. A push syncs the code, with the force-push check; issues, releases and the rest still come with the schedule. A push that arrives while the repository is syncing adds one more sync after that run. The **Sync on push** pill on the **Automatic Syncing** card shows whether it is on and the address to give GitHub. See [Sync on push](https://gitea-mirror.raylabs.io/docs/configuration/#sync-on-push).

## Notes

- No database migrations.
- `GITHUB_WEBHOOK_SECRET` is new and optional. Without it, `/api/webhooks/github` answers 404.

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.84.1...v3.85.0

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.85.0)
</details>

## 3.84.1

* 📦 Update raylabshq/gitea-mirror to 3.84.1 (was 3.82.0).

<details>
<summary>Original upstream changelog</summary>

## Fixes

- **A failed page is tried once more** (#784, thanks @zwimer). With the larger pages of v3.84.0, a busy Gitea can take a page close to a proxy's timeout, and a page that failed stopped that step for the repository until the next sync. A page from the destination or from a Gitea or Forgejo source that times out, loses its connection or gets a server error is now read again after 10 seconds. Pages from Gitea and Forgejo sources also get a minute to answer instead of 30 seconds.

## Notes

- No database migrations.

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.84.0...v3.84.1

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.84.1)
</details>

## 3.82.0

* 📦 Update raylabshq/gitea-mirror to 3.82.0 (was 3.78.3).

* Original upstream changelog: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.82.0)

## 3.78.3

* 📦 Update raylabshq/gitea-mirror to 3.78.3 (was 3.77.0).

<details>
<summary>Original upstream changelog</summary>

## Fixes

- **Syncs of large trackers went quiet for minutes** (#763, #765, thanks @zwimer). Every sync read every issue of the mirror twice, once for issues and once for pull requests, to find the copies it had made before, without a word in the log. On a repository with 20,000 issues and pull requests that took about ten minutes each, even when nothing had changed. Gitea Mirror now keeps which destination issue holds each copy. Incremental syncs read only the issues the destination changed since the last read and look up the copies they need by number, so a few changes cost a few requests. The mirror is still read in full on the weekly full pass, the first time, and whenever the stored numbers no longer match it, and a debug line says when and why. Nothing a sync copies changed.

## Notes

- One database migration, applied on start: a new table, `destination_issue_numbers`, which holds the destination issue number of each copied issue and pull request.
- The first sync of each repository after upgrading still reads its mirror's issues in full, once per pass, to store the numbers. Later syncs are the fast ones.

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.78.2...v3.78.3

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.78.3)
</details>

## 3.77.0

* 📦 Update raylabshq/gitea-mirror to 3.77.0 (was 3.75.0).

<details>
<summary>Original upstream changelog</summary>

## Features

- **Scheduled syncs skip what did not change** (#740). Every scheduled sync synced every repository in full: it asked the destination to pull and read every enabled kind of metadata from the source, even when nothing had happened since the last sync. Now each run first checks the source and syncs only what changed. A repository without a push is not asked to pull, and its issues, pull requests, discussions, releases and container images are copied only when they changed. A GitHub source answers for 50 repositories in one GraphQL request, from GraphQL's own budget, and a mirrored wiki is compared by its refs, like `git ls-remote`. Labels, milestones, advisories, the description and topics have nothing that says when they change, so every repository still gets a full sync about every seven scheduled syncs, between daily and every 30 days, at its own time so full syncs spread out instead of landing in one run. A part that failed runs again at the next sync instead of the whole repository, a failed repository syncs everything, and a change to what is mirrored or where syncs everything once. When the destination never ran a pull it was asked for, the next run asks again (#493). There is nothing to set; `SCHEDULE_SYNC_ONLY_CHANGED=false` turns it off if a release ever misses changes. **Sync** on the Repositories page always syncs everything. See [Automation](https://gitea-mirror.raylabs.io/docs/configuration/#automation).
- **GitHub API use on the Sources card** (#740). Each GitHub source shows how much of its hourly REST and GraphQL budget is used and when each resets, from GitHub's `/rate_limit`, which costs nothing to read. It refreshes every minute while the page is open, turns amber at 80% and red when a budget is used up or the app is waiting for it. The numbers cover everything using the same GitHub account, as GitHub counts them. See [Sources](https://gitea-mirror.raylabs.io/docs/sources/#github-api-use).

## Changes

- **Scheduled syncs run at most once an hour** (#740). A schedule that runs more often, like `30m` or `*/15 * * * *`, runs hourly, and the log says so once. `SCHEDULE_ENABLED=true` without an interval now means daily at 22:00, like a schedule turned on in the app, instead of hourly. `SCHEDULE_ONLY_MIRROR_UPDATED` and `SCHEDULE_UPDATE_INTERVAL`, which skipped repositories by when they were last mirrored rather than by what changed on the source, no longer do anything, and the log says so while one is set. A sync sends the mirror interval to Gitea only when it holds another one.

## Fixes

- **Working out the next run of a cron schedule took seconds** (#740). It checked every minute until one matched, which took about 2 seconds for a weekly schedule and 14 for a monthly one, and held up the server each time a scheduled sync started and the Automation tab each time it showed the next sync. It now goes day by day, in under a millisecond, with the same results around clock changes.

## Notes

- The first scheduled sync after the upgrade syncs everything, since no repository has a record of what it synced yet. After that, full syncs spread out over about seven scheduled runs.
- If a scheduled sync ever misses a change, `SCHEDULE_SYNC_ONLY_CHANGED=false` makes every sync a full one again. Please open an issue if you need it.
- `SCHEDULE_ONLY_MIRROR_UPDATED` and `SCHEDULE_UPDATE_INTERVAL` can be removed from your environment.
- No database migrations.

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.76.0...v3.77.0

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.77.0)
</details>

## 3.75.0

* 📦 Update raylabshq/gitea-mirror to 3.75.0 (was 3.72.0).

<details>
<summary>Original upstream changelog</summary>

## Features

- **Issues and merge requests from GitLab** (#726, thanks @zwimer). GitLab sources mirrored only the code, the wiki and LFS objects. Issues with their comments, labels and milestones, and merge requests with their commits, changed files, comments, approvals and comments on lines of code, now come from the GitLab API, on gitlab.com and self-hosted GitLab alike. Merge requests become issues titled `[PR #n]`, so issue `#5` and merge request `!5` both arrive. With **Uploaded images and files** on, files uploaded to them are copied too. Confidential issues and internal notes stay behind. Releases are still not read from GitLab. See [What each source can mirror](https://gitea-mirror.raylabs.io/docs/sources/#what-each-source-can-mirror).

## Fixes

- **Pull requests from deleted forks on Forgejo** (#727, thanks @zwimer). Forgejo fails with a server error to list the changed files of a pull request whose fork was deleted, so those pull requests were written without their files, logged Forgejo's error page and were read again on every sync. The files now come from the pull request's diff, and commits that fail the same way from comparing its merge base and head. An HTML error page from any source is now logged by its title.

## Notes

- The GitLab token needs `read_api`. GitLab shows comments, labels and milestones only to a token, even on a public project: without one, issues and merge requests are copied without them, and the log says so once per repository.
- Gitee and Git URL sources have no issues to copy, and the log now says so once when issues or pull requests are turned on.
- No database migrations.

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.74.0...v3.75.0

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.75.0)
</details>

## 3.72.0

* 📦 Update raylabshq/gitea-mirror to 3.72.0 (was 3.69.0).

<details>
<summary>Original upstream changelog</summary>

## Features

- **Renamed organizations and users are followed** (#714, #716, thanks @tiennm99). An organization, or a user added like one, renamed on GitHub stopped importing under its old name, or imported the repositories of whichever account took the name next. Gitea Mirror now keeps the id GitHub gives each organization and user, which survives a rename, so the organization takes the new name: new repositories land under it, and existing mirrors stay where they are until **Move**. A normal run makes no extra request. When the account was deleted and someone else took the name, nothing is imported, the organization shows Failed with the reason, and its repositories are not mirrored or synced, from the organization or one at a time, until that clears. See [Renamed organizations and users](https://gitea-mirror.raylabs.io/docs/repositories-and-organizations/#renamed-organizations-and-users).
- **Change the log level without a restart** (#717, thanks @zwimer). The bug at the top of the Configuration page, beside the clock, shows the server log's level by its color and picks another: debug, info, warn or error. It applies right away, so running syncs keep going. Nothing is stored, so the next start goes by `LOG_LEVEL` again; **Use LOG_LEVEL** goes back sooner. See [Logs](https://gitea-mirror.raylabs.io/docs/deployment/#logs).

## Changes

- **Shorter dates.** The Activity Log, the Dashboard and the Last run and Next run lines wrote the month in full, which pushed the run times onto two lines. The month is now abbreviated, in the order your browser writes dates: Dec 8, 2026 in the US, 8 Dec 2026 in the UK. The run times sit on one line again.

## Fixes

- **The Activity Log's CSV export keeps the date in one column.** The date's comma split the first column in two. The export now writes timestamps as ISO 8601, such as 2026-12-08T16:27:00.000Z.

## Notes

- One database migration, applied on start. Organizations and users added before this release get their GitHub id the next time their repositories are listed.

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.71.0...v3.72.0

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.72.0)
</details>

## 3.69.0

* 📦 Update raylabshq/gitea-mirror to 3.69.0 (was 3.68.3).

<details>
<summary>Original upstream changelog</summary>

## Features

- **Copies of uploaded images and files** (#682, #691, thanks @zwimer). Screenshots, videos and files dragged into a GitHub issue, pull request, discussion or advisory stay on GitHub, so a mirror shows broken images once the repository or the upload is gone. Turn on **Uploaded images and files** under **Mirror Content**, or set `MIRROR_UPLOADS=true`, and each one is attached to the mirrored issue or comment it appears in, which then links the copy. Uploads in private repositories are read with the source's token. Each upload is copied once, and issues and comments mirrored before the switch was on get their copies on the next sync. Uploads larger than **Largest file** (`UPLOAD_MAX_SIZE_MB`, 25 MB by default) or of a type your Gitea or Forgejo does not accept keep their GitHub link. Off by default, and it can be set per organization and per repository. See [Configuration](https://gitea-mirror.raylabs.io/docs/configuration/#mirroring).
- **Container images on the Storage page** (#679, #689, thanks @zwimer). Repositories that copy container images now show them on the Storage page: a third part of each bar, an **Images** column and a **Container images** card with the total and the number of images, and they count in the total. The sizes come from your Gitea or Forgejo after a sync that copied a new tag, and from **Refresh sizes**. A layer that several tags share counts once. No GitHub requests. See [Storage](https://gitea-mirror.raylabs.io/docs/repositories-and-organizations/#storage).
- **Image names for container images** (#680, #690, thanks @zwimer). Without a classic token with `read:packages`, only the public image named after the repository was found, so `linuxserver/docker-mods`, whose image is `ghcr.io/linuxserver/mods`, got nothing. A repository's **Mirror options** now have **Image names** under Container images: the images listed there are copied along with the ones found, with or without a token. See [Mirror options for one repository](https://gitea-mirror.raylabs.io/docs/repositories-and-organizations/#mirror-options-for-one-repository).
- **The answer of a discussion links to its comment** (#683, #688, thanks @zwimer). The `Answer:` line in a mirrored discussion's issue named only the comment's author and date, which can't tell two comments from the same day apart. It now links to the answer's comment on the mirror. Issues written before get the link the next time their discussion is synced, or right away with **Re-run Metadata**.

## Changes

- The issue option that keeps or removes images, labeled **Copy images and attachments**, is now **Include images and attachments**, since it never copied anything.

## Fixes

- **Cancel and Save touched in the Mirror options dialog** on wider screens. They now have a gap between them.

## Notes

- One database migration, applied on startup: `repositories.container_images_size` and `repositories.container_images_count`. Repositories that copy images get their sizes on their next sync, or right away with **Refresh sizes**.
- **Uploaded images and files** stays off after the upgrade.

As always, back up your Gitea before upgrading.

**Full changelog**: https://github.com/RayLabsHQ/gitea-mirror/compare/v3.68.4...v3.69.0

Source: [upstream release](https://github.com/RayLabsHQ/gitea-mirror/releases/tag/v3.69.0)
</details>

## 3.68.3

* 📦 Update raylabshq/gitea-mirror to 3.68.3 (was 3.68.1).

## 3.68.1

* 📦 Update raylabshq/gitea-mirror to 3.68.1 (was 3.63.0).

## 3.63.0

* 📦 Update raylabshq/gitea-mirror to 3.63.0 (was 3.62.2).

## 3.62.2

* 📦 Update raylabshq/gitea-mirror to 3.62.2 (was 3.62.1).

## 3.62.1

* 📦 Update raylabshq/gitea-mirror to 3.62.1 (was 3.61.4).

## 3.61.4

* 📦 Update raylabshq/gitea-mirror to 3.61.4 (was 3.59.2).

## 3.59.2

* 📦 Update raylabshq/gitea-mirror to 3.59.2 (was 3.59.0).

## 3.59.0

* 📦 Update raylabshq/gitea-mirror to 3.59.0 (was 3.58.1).

## 3.58.1

* 📦 Update raylabshq/gitea-mirror to 3.58.1 (was 3.56.1).

## 3.56.1

* 📦 Update raylabshq/gitea-mirror to 3.56.1 (was 3.54.0).

## 3.54.0

* 📦 Update raylabshq/gitea-mirror to 3.54.0 (was 3.53.0).

## 3.53.0

* 📦 Update raylabshq/gitea-mirror to 3.53.0 (was 3.51.7).

## 3.51.7

* 📦 Update raylabshq/gitea-mirror to 3.51.7 (was 3.51.6).

## 3.51.6

* Match the app version to the pinned upstream image version (3.51.6); the packaged upstream software is unchanged.
* Refresh the Git package pin to 2.54.1-r0 because Alpine no longer provides the previously pinned build.
* Keep daily automatic updates within the current upstream major version.
* Require Renovate Dependency Dashboard approval and manual PR merge for major Docker image updates.
* Keep historical Alpha release notes below; the Home Assistant wrapper remains experimental.

## 1.0.0-alpha.6

* 📦 Update raylabshq/gitea-mirror to 3.51.6 (was 3.51.5).

## 1.0.0-alpha.5

* 📦 Update raylabshq/gitea-mirror to 3.51.5 (was 3.51.3).

## 1.0.0-alpha.4

* 📦 Update raylabshq/gitea-mirror to 3.51.3 (was 3.51.2).

## 1.0.0-alpha.3

* 📦 Update raylabshq/gitea-mirror to 3.51.2 (was 3.51.0).

## 1.0.0-alpha.2

* Update the base image and packaged dependencies to available release versions; restore reproducible CI builds.

## 1.0.0-alpha.1

* First version: Gitea Mirror 3.46.0 in Home Assistant, with the web interface behind ingress.
* Every environment variable of Gitea Mirror is an option, in English and German.
* The Gitea app by alexbelgium is preset; the log checks Gitea and the token and fills in the Gitea
  user name and the browser address from them.
* Sign-in with the Home Assistant account.
