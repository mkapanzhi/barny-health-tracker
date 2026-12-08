# Play Console checklist (TASK-014)

Status legend: [ ] not done, [x] done in this repo. Nothing here has been entered in Play Console.

## Graphics (requirements from Play Console Help)
- [ ] App icon: 512 x 512 px, 32-bit PNG with alpha, up to 1024 KB. Candidate in repo: `app/src/main/ic_barny-playstore.png` (size and alpha not verified).
- [ ] Feature graphic: 1024 x 500 px, JPEG or 24-bit PNG without alpha. Keep key content away from the edges.
- [ ] Phone screenshots: 2 to 8, JPEG or 24-bit PNG, each side 320 to 3840 px, long side at most 2.3 times the short side. For recommendation eligibility use at least 4 portrait 9:16 screenshots of at least 1080 x 1920.
- [ ] Alt text for each asset, 140 characters or less.
- [ ] No device frames, no price or ranking words, real system screenshots only, test data only, clean status bar.

Screenshot set (only existing screens, per language): 1) onboarding with species choice; 2) home screen with chart and reference range; 3) quick add sheet; 4) bulk entry; 5) events calendar. Take EN screenshots only after the Russian-text issue in `privacy-audit.md` is fixed.

## App content
- [ ] Privacy policy URL: enable GitHub Pages (Settings > Pages > Deploy from branch > `main` > `/docs`), then verify `https://mkapanzhi.github.io/barny-health-tracker/privacy-policy/en.html` and `ru.html` open without login.
- [ ] Data safety: see `data-safety.md`.
- [ ] Contact email: sup.bht@yandex.ru.
- [ ] Ads: "No ads" only after the dependency and merged-manifest check.
- [ ] App access: no login; the first launch asks for a pet name and species.
- [ ] Target audience and content rating: developer decision; answer the questionnaire truthfully. Do not target children unless Families policy is reviewed.
- [ ] Category and tags: do not pick Medical automatically. Compare Health & Fitness and Lifestyle in the console.
- [ ] Health apps declaration: required for all apps. The form's feature list describes human health topics. Decide in the console whether "My app doesn't provide any health features" fits a pet record keeper. Do not select Medical Device Apps without a regulatory reason.
- [ ] Languages (English, Russian) are separate from countries.
- [ ] Countries: free app, no purchases. Google states free apps remain downloadable in Russia and Belarus, and Belarus supports developer and merchant registration. Account verification requirements and the actual country list must be checked in the console.

## Out of scope here
Release build, signing check, internal testing and the final release checklist (TASK-015).
