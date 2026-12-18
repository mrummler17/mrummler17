# Profile Handover

## 2026-11-03 README Refresh

- Repo: `mrummler17/mrummler17` (public); profile: <https://github.com/mrummler17>.
- Branch: `codex/profile-readme-refresh-nov3`; base: `078f5f0` on `main`.
- The README appears on the public profile after the owner merges this PR.
  No merge or profile publication to main is performed during preparation.
- Cursor's `cursor/profile-readme-refresh-7071` branch was not available in the
  local checkout, its worktrees or GitHub. This revision was prepared from the
  latest main using the owner's requested wording and project requirements.
- README keeps RETSA Group active, with consulting and training paused; retains
  public links for PledgeBoard, TowWise, RETSA Group and Project E36; preserves
  RepoMedic, AI API Proxy Guard and IDA as named projects.
- `assets/profile-banner.png` is the original authorised artwork, copied without
  cropping, conversion or regeneration. PNG: 1536 x 1024, 2,294,681 bytes;
  original Git blob: `93cbd2c4bf072498574cbe05b6ddf494343ab0e5`.
  Keep the README image reference relative so public access does not depend on
  another repository's permissions. Do not replace the artwork without approval.
- Verified: required project names/links, GitHub Markdown rendering, original
  image checksum and all four website URLs (HTTP 200, following redirects).
  Markdownlint passes with only MD041 disabled for the banner-first layout;
  `git diff --check` passes. The old banner URL returns 404 without authentication.
- Check the hosted image without authentication after pushing the public branch;
  record the exact commit URL and checksum result in the review PR. No new
  artwork or image edits are part of this change.
- No PledgeBoard or TowWise application code was accessed for this task. No
  application code, deployment configuration or repository settings changed.
- Next: owner reviews and merges; verify the image on the signed-out profile
  after merge. Revert the squash commit to restore the prior profile if needed.

## 2026-11-10 Intro interests

- Branch: `cursor/profile-intro-interests-edf7`; base: `0d45c63` on `main`.
- Added one sentence to the opening paragraph: interest in AI development,
  learning technology and grassroots motorsport.
- Left the original banner, all project descriptions and links, "How I work"
  and the contact line unchanged. No application repositories were accessed.
- Verified: approved sentence only; four site URLs unchanged and HTTP 200;
  banner blob `93cbd2c4bf072498574cbe05b6ddf494343ab0e5` unchanged;
  markdownlint with MD041 disabled; `git diff --check` clean.
- The profile README updates on the public profile only after this PR is merged.

## 2026-12-05 Portfolio and Grok Build

- Branch: `cursor/profile-portfolio-grok-build-edf7`; base: `c78468a` on `main`.
- Presents the existing project list as a portfolio. Adds a short section on
  building with Grok Build (formerly Cursor): cloud agents, Projects, GitHub
  pull requests, and the ship-pr workflow as designed and piloted in rehearsal.
- Keeps the banner, approved introduction, project descriptions and links,
  "How I work", and the contact line. PledgeBoard and TowWise stay portfolio
  links only. No application repositories were opened.
- Verified in this environment: wording matches the supplied facts; banner blob
  `93cbd2c4bf072498574cbe05b6ddf494343ab0e5` unchanged; markdownlint with MD041
  disabled; `git diff --check` clean. Live HTTP checks of the four public sites
  could not be repeated from this environment.
- The profile README updates on the public profile only after this PR is merged.

## 2026-12-05 Portfolio groups

- Same branch: `cursor/profile-portfolio-grok-build-edf7`. Not merged.
- Grouped the portfolio into featured products, motorsport applications, and
  business tools. Added the eLearning Calculator site, Race Strategy App,
  Race Timing Clock and Fine Print from documentation that could be read.
- Pull requests 37, 38 and 126 stay plain text. Their repositories are
  private, so they are not linked and the repository names are not published.
- Banner unchanged. PledgeBoard and TowWise keep their existing descriptions
  and links. Their production repositories were not opened.
- Named projects with no visible repository are omitted from the README and
  listed on the pull request. The profile updates only after merge.

## 2026-12-05 Final labels

- Same branch: `cursor/profile-portfolio-grok-build-edf7`. Not merged.
- Restored RepoMedic, AI API Proxy Guard and IDA with the one-line
  descriptions from `main`. No repository links and no status label, because
  no repository was visible.
- PledgeBoard, TowWise and the eLearning Calculator are labelled Published:
  a public site is listed, and the application repositories were not reviewed.
- Sydney 300 App is included as Archived from the strategy app docs only.
  Stint Manager, PDF Direct and Flow X Roster stay out. Their purpose could
  not be verified from docs already read.
- Banner unchanged. No production repositories were opened. The profile
  updates only after merge.

## 2026-12-05 List polish

- Same branch: `cursor/profile-portfolio-grok-build-edf7`. Not merged.
- Rewrapped the eLearning Calculator and Fine Print items so a continuation
  line does not start with a hyphen. GitHub was rendering those as nested
  bullets.
- PledgeBoard, TowWise and the eLearning Calculator are now labelled Active,
  by Marcus's decision. The AI tools intro says they are a mix of projects
  and experiments, and that not all are actively maintained. No individual
  status or links were added to those three.
- Sydney 300 App stays Archived. Stint Manager, PDF Direct and Flow X Roster
  stay out until their descriptions are verified.
- Banner unchanged. The profile updates only after merge.

## 2026-12-05 Calculator wording

- Same branch: `cursor/profile-portfolio-grok-build-edf7`. Not merged.
- The eLearning Calculator line now uses Marcus's wording: it estimates
  eLearning development hours using established instructional design models.
  The link and the Active label are unchanged.
- The profile updates only after merge.

## 2026-12-06 Learning apps

- Branch: `cursor/profile-netlify-apps-edf7`, from `main` after the banner
  update. Not merged.
- Added Instructional Design Tycoon, Underwritten and the Basic Barista
  Course from the connected Netlify account. Each is labelled Active and
  linked to its public Netlify address.
- The one-line descriptions were drafted from the site names. The pages
  could not be opened from this environment, so the wording should be
  checked before merge.
- The banner was not changed. The profile updates only after merge.

## 2026-12-06 Learning app wording

- Same branch: `cursor/profile-netlify-apps-edf7`. Not merged.
- ID Tycoon is a browser game about instructional design. Underwritten is a
  browser game about running an insurance company. Both were built with
  Claude. The Basic Barista Course was built entirely with Claude Design
  and can be loaded into an LMS as SCORM.
- The banner was not changed. The profile updates only after merge.

## 2026-12-06 Screen details

- Same branch: `cursor/profile-netlify-apps-edf7`. Pull request 6. Not merged.
- ID Tycoon now includes the screen details: a RETSA Group demo, 12 months,
  real client dilemmas, 20 lessons, no sign-up, and scores stay on the device.
- Underwritten now includes its screen details: a RETSA Group training demo,
  12 quarters, surprise disasters, 15 lessons, no sign-up, and scores stay
  on the device.
- The Basic Barista Course line is unchanged: built entirely with Claude
  Design, and it can be loaded into an LMS as SCORM.
- The banner was not changed. The profile updates only after merge.

## 2026-12-06 Telly and Claude API

- Branch: `cursor/profile-telly-claude-edf7`, from `main` after pull request
  6. Not merged.
- Added Telly from Marcus's own account of the Raspberry Pi project: a Pi
  behind a 2018 TV, asked from a phone, local weather, no subscription, one
  HDMI cable, and it starts when the power comes on. No public link. The
  suburb on the television screen was not copied onto the profile.
- Added a Claude API line under AI and developer tools. No repository, site
  or further description was available, so the line does not claim what the
  calls do, and it does not say Telly uses the Claude API.
- The banner was not changed. The profile updates only after merge.

## 2026-12-18 Contact email

- Branch: `cursor/profile-contact-email-b10a`; base: `add2ea7` on `main`.
- Replaced the profile contact address `training@retsagroup.com.au` with
  `mrummler@outlook.com`, including the matching `mailto:` link. No other
  README wording, links or banner artwork changed.
- The profile README updates on the public profile only after this PR is merged.
