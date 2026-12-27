# Privacy audit (TASK-014)

Base: `main` @ `79cf2441a2dfcd1f19b2b4d3d6e32af16a0146b6` (merge of PR #40). Reviewed through the GitHub API only: no build, no emulator, no network capture. A merged PR is not evidence of a working build, secret safety or Play policy compliance.

## Data map

| Data / feature | Processed where | Leaves device | Recipient and purpose | Code basis |
|---|---|---|---|---|
| Pet name, species | Room `barny_health.db` (`pets`), DataStore `settings`, SharedPreferences `onboarding_prefs` | Not found | App only: profile | `OnboardingActivity`, `PetRepository`, `SettingsDataStore` |
| Pet photo | Picked via `GetContent("image/*")`, copied to `filesDir/pet_photo.jpg`, path in DataStore | Not found | App only: avatar | `OnboardingActivity`, `HomeFragment` |
| Measurements | Room `measurements`; legacy JSON in SharedPreferences `charts_prefs`, `dates_prefs` | Not found | App only: history, charts | `MeasurementEntity`, `DataRepository` |
| Calendar events | Room `calendar_events.db` | Not found | App only: calendar | `EventStore`, `EventsFragment` |
| Reference ranges | Seeded into Room | No | Informational, Cornell AHDC example ranges | `DatabaseSeeder`, `PetReferenceIntervals` |
| Backup / transfer | `allowBackup=false`; `backup_rules.xml` and `data_extraction_rules.xml` exclude sharedpref, database, file | Excluded by configuration | None | `AndroidManifest.xml`, `res/xml` |
| Deletion | Single measurement, single event, photo clear (onboarding) | n/a | n/a | DAOs, `OnboardingActivity` |

## Confirmed facts
- Source manifest has no `uses-permission`; no WebView, `ACTION_SEND`, `ACTION_VIEW`, `CreateDocument` or `OpenDocument` found by code search (search was flagged incomplete by GitHub).
- Direct dependencies in `app/build.gradle.kts` contain no ads, analytics, crash reporting or network client.
- No accounts, no sync, no user-facing import or export. `ImportLegacyMeasurementsUseCase` is an internal migration.
- Species: cat and dog (`SpeciesType`, onboarding radio group, seeded ranges for both).

## Unknown / must verify before publishing the policy
1. Merged manifest (`./gradlew :app:processReleaseManifest`) and `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`: confirm no INTERNET-using or tracking SDK is pulled in transitively.
2. Runtime check with the network off and a traffic capture on a debug build.
3. Whether a `notes` UI exists (`NoteEntity`/`NoteDao` exist; no screen found).
4. Whether the photo can be changed or removed after onboarding.
5. Files from PR #40 not read: `HealthParams` changes, layouts and resource files.

## Release risks found
- English UI still contains Russian text: metric names in `DatabaseSeeder`/`HealthParams`/`MetricRegistry`, several toasts in `QuickAddBottomSheet`, `BulkEntryFragment`, `HistoryListActivity`, `HomeFragment`, `android:label="История"`, nav graph labels, `item_actions.xml`. `check_localizations.py` does not detect hard-coded strings. English screenshots and the English listing depend on this.
- `HealthParams.DESCRIPTIONS` contains medical interpretations (for example anemia, infection). They conflict with the "record-keeping, not diagnosis" positioning.
- Reference ranges are one laboratory's analyzer-specific examples. Weight and temperature ranges are app baselines.
- Release build has minify disabled (TODO in Gradle). Out of scope here.

## Questions for the developer
- Is there a notes screen planned for 1.0?
- Should a "delete all data" action be added before release (separate task)?
