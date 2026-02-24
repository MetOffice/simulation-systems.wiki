# Simulation Systems Git Migration

This project is aimed to migrate the Met Office simulation systems repositories
to Git ecosystem. See announcements [394](/MetOffice/simulation-systems/discussions/394), and
[337](/MetOffice/simulation-systems/discussions/337) for details.

<img alt="Simulation Systems Git Migration – Upcoming Changes and Timeline - 2" src="https://github.com/user-attachments/assets/dcba215d-833c-4bf9-9260-5815718fdabc" width="700" />


> [!NOTE]
> **Pre-requisites to run the migration script** (for admins)
>
> - Read access to the Met Office Science Repository [MOSRS](https://code.metoffice.gov.uk/trac/home) or the Met Office internal mirror (~~`svn://fcm1`~~ `https://metomi/svn`).
> - Optional Write access to the [Met Office GitHub organisation](https://github.com/MetOffice) for push to remote (usually, an admin).
> - Tools: [`fcm`](https://metomi.github.io/fcm/doc/user_guide/introduction.html), [`git`](https://git-scm.com), [`gitlify`](https://github.com/MetOffice/gitlify), [`jq`](https://jqlang.org), and [`gh`](https://cli.github.com) available on the system.

# Checklist

**Keys:**

:snowflake:SRS trunk Frozen permanently;
:ballot_box_with_check: SRS Trunk and release tags fully migrated to Met Office GitHub;
:white_check_mark: Section completed

1. :white_check_mark: Test `gitlify` translation tool
   - [x] Able to convert only svn trunk to Git.
   - [x] Able to map svn revisions to Git tag.
   - [x] Synchronise trunk updates locally in Git repositories.
     - [x] Set-up a (`scron`) job to update code/tags routinely.

2. :white_check_mark: Create/update GitHub repositories under [MetOffice](https://github.com/MetOffice)
   - [x] :snowflake:`svn:um/main` (@trunk) → [um](/MetOffice/um) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:um/aux` (@trunk) → [um_aux](/MetOffice/um_aux) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:um/meta` (@trunk) → [um_meta](/MetOffice/um_meta) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:um/doc` (@trunk) → [um_doc](/MetOffice/um_doc) (@main) :ballot_box_with_check:
     - [x] Compress/convert large graphics in the repository consulting the authors/IAO.
     - [x] Implement GitHub Action to build/deploy docs: [um_doc/pull/2](/MetOffice/um_doc/pull/2) 
   - [x] :snowflake:`svn:um/mule` (@trunk) → [mule](/MetOffice/mule) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:gcom/main` (@trunk) → [gcom](/MetOffice/gcom) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:jules/main` (@trunk) → [jules](/MetOffice/jules) (@main) :ballot_box_with_check:
     - [ ] **Check licence agreements, if going public. (_JULES in progress..._)**
     - [x] Migrate [JULES documentation](/jules-lsm/jules-lsm.github.io) to the main repository. [jules/pull/2](/MetOffice/jules/pull/2)
   - [x] :snowflake:`svn:socrates/main` (@trunk) → [socrates](/MetOffice/socrates) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:socrates/spectral` (@trunk) → [socrates-spectral](/MetOffice/socrates-spectral) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:utils/shumlib` (@trunk) → [shumlib](/MetOffice/shumlib) (@main) :ballot_box_with_check:
     - [x] remove sensitive information
     - [x] Update README
     - [x] GitHub Actions to
       - [x] Compile and run Tests
       - [x] Generate API documentation     
   - [x] :snowflake:`svn:ukca/main` (@trunk) → [ukca](/MetOffice/ukca) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:monc/casim` (@trunk) → [casim](/MetOffice/casim) (@main) :ballot_box_with_check:
   - [x] :snowflake:`svn:moci/main` (@trunk) → [moci](/MetOffice/moci) (@trunk) :ballot_box_with_check:
   - [x] :snowflake:`svn:lfric/LFRic` (@trunk) → [lfric_core](/MetOffice/lfric_core) (@trunk) :ballot_box_with_check:
     - [x] Repository already exists: ask for admin access to the repository.
   - [x] :snowflake:`svn:lfric/GPL-utilities` (@trunk) → [rose_picker](/MetOffice/rose_picker) (@trunk) :ballot_box_with_check:
   - [x] :snowflake:`svn:lfric_apps/main` (@trunk) → [lfric_apps](/MetOffice/lfric_apps) (@trunk) :ballot_box_with_check:
   - [x] :snowflake:`svn:monc/main` (@trunk) → [monc](/MetOffice/monc) (@trunk) :ballot_box_with_check:
   - [x] Check `config.json` is correct and up-to-date with MOSRS revisions.

3. :white_check_mark: General updates for all repositories (during migration)
   - [x] All _private_ with specific team access only.
   - [x] Repository Description.
   - [x] `README.md`
   - [x] `LICENCE`
   - [x] Contributor Licence Agreement (CLA) checks (Momentum-CA from MetOffice/Momentum).
   - [x] `CONTRIBUTORS.md`
   - [x] Correct Copyright statements, particularly in planned open-source repositories.
     - E.g., _(C) Crown copyright, Met Office. All rights reserved._ (post migration)
   - [ ] ~~Map SRS to GitHub username, where possible.~~ (_Ref: Ben F._)
   - [x] Add/update Issue/PR Templates.

4. :white_check_mark: Testbed
   - [x] Create additional `main` branches (~rename trunk). (_prior to 1st release on GitHub_)   
   - [x] Test Simulation System workflows with GitHub.
   - [x] Make sure tags/releases are still functional.   
   - [x] Update Working practices.
     - [x] Write branch migration guidelines.
   - [x] Partner testing -- Allow limited number of developers to test their workflows.

5. :white_check_mark: During SRS freeze
   - [x] Test `trunk` and `main` are able to merge with different history.
   - [x] Merge `trunk` in _future_ default (`main`) and delete `trunk`

6. :white_check_mark: Update communication plan
   - [x] Update [Simulation Systems Discussion](/MetOffice/simulation-systems/discussions/337)
   - [x] Engage in [Simulation Systems Q&A](/MetOffice/simulation-systems/discussions/categories/questions-and-answers)

7. Post Migration
   - [x] Automated Code Quality checks via GitHub Action
   - [x] Automated CLA verification via GitHub Action
   - [ ] Migrate useful wiki pages from trac to GitHub (_in progress..._)
   - [ ] Test Fab (build tool) integration.
   - [ ] Review Crown copyright statements on all Momentum&reg; codebase.
   - [ ] Consider Git-LFS for large files in the [um_aux](/MetOffice/um_aux) repository.
   - [x] Contact [metomi](/metomi/shumlib) owner to deprecate their repository.
   - [x] Contact [metomi](/metomi/mule) owner to deprecate their repository.
   - [x] `CODEOWNERS` in all repos? (tbc)

# FAQ

<details>
<summary><b>How long it takes to convert svn repo to Git?</b></summary>
The listing below shows the time taken to convert trunk-only branches and
attach svn tags to the Git repository locally using <code>ssd_svn2git.sh</code> script.

```text
$ tail -n1 *.log
==> 20250330T025505_casim.log <==
2025-03-30 02:56:25 Done: casim in 00:01:20

==> 20250330T025625_moci.log <==
2025-03-30 02:59:42 Done: moci in 00:03:17

==> 20250330T025942_jules.log <==
2025-03-30 03:14:50 Done: jules in 00:15:08

==> 20250330T031450_socrates.log <==
2025-03-30 03:17:04 Done: socrates in 00:02:14

==> 20250330T031704_ukca.log <==
2025-03-30 03:18:06 Done: ukca in 00:01:02

==> 20250330T031806_shumlib.log <==
2025-03-30 03:19:40 Done: shumlib in 00:01:34

==> 20250330T031940_mule.log <==
2025-03-30 03:24:19 Done: mule in 00:04:39

==> 20250330T032419_um_aux.log <==
2025-03-30 03:29:52 Done: um_aux in 00:05:33

==> 20250330T032952_um_doc.log <==
2025-03-30 03:42:31 Done: um_doc in 00:12:39

==> 20250330T034231_um_meta.log <==
2025-03-30 03:46:47 Done: um_meta in 00:04:16

==> 20250330T034647_um.log <==
2025-03-30 05:04:04 Done: um in 01:17:17

==> 20250330T050404_gcom.log <==
2025-03-30 05:06:17 Done: gcom in 00:02:13

==> 20250330T050617_lfric_apps.log <==
2025-03-30 05:11:44 Done: lfric_apps in 00:05:27

==> 20250330T051145_lfric_core.log <==
2025-03-30 05:48:32 Done: lfric_core in 00:36:48
```
</details>

<details>
<summary><b>What happens to a tag if the corresponding branch gets deleted?</b></summary>
A branch is simply a way to track a collection of commits. The tag and commit
would stull exist if the branch is deleted. Ref: <a href=/orgs/community/discussions/23918>community/discussions/23918</a>.
</details>

<details>
<summary><b>When will the developers get access to the GitHub repositories</b></summary>
Please refer to the timeline in <a href=/MetOffice/simulation-systems/discussions/394>Simulation Systems Discussion</a>.
We will announce the opportunity to participate during the later part of migration testbed.
</details>

<details>
<summary><b>My forked repository got detached from upstream repository following a visibility change (private to public) upstream</b></summary>
<p>
The "detached" state is a security feature to isolate private forks when the upstream parent becomes public. <b>Only GitHub staff have the administrative privileges required to manually re-link the repository network while preserving existing PR data and history</b>.
</p>

<p>
One option is to recreate the fork from upstream and manually add branches. However, if you already have a lots of develop branches/PRs, its probably best to contact GitHub Support and <a href='https://support.github.com/contact?legacy&subject=Attach%20Fork&tags=rr-forks'>Submit a ticket to reattach your fork with upstream</a> with the following message:<br/>

<i>My upstream private repo became public, which detached my fork. I have open PRs I need to preserve. Please reattach my fork to the original network.</i><br/>

Upstream URL: https://github.com/MetOffice/{repo-name}<br/>
Fork URL: https://github.com/{user}/{repo-name}
</p>

This process should usually get resolved within a day.

</details>