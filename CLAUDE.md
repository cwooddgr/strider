# Strider

An iOS app (Worn Soles) that totals walking, hiking, and running distance from HealthKit and tracks weekly, monthly, and yearly goals. Tier 2. On-device only.

## Commands

```sh
xcodegen generate   # after changing project.yml
xcodebuild -scheme Strider -destination 'platform=iOS Simulator,name=iPhone 17' build
xcodebuild -scheme Strider -destination 'platform=iOS Simulator,name=iPhone 17' test
xcodebuild -scheme Strider -destination 'platform=iOS Simulator,name=iPhone 17' \
  -only-testing:StriderTests/DistanceAggregatorTests/testMetersToMilesConversion test
```

## Rules

- Unit tests never touch real HealthKit; they use the protocol mocks in `StriderTests/Mocks`.
- HealthKit access is read-only with minimal permissions. Deduplicate workouts by UUID.
- Store and compute in meters; display miles or kilometers by locale.
- Bucket workouts by local calendar day in the user's current time zone, and assign overnight workouts to their start date. YTD runs from Jan 1 local time to now. The calendar week start (Sunday or Monday) is a setting.
- `daysRemaining` on the Goals view counts today if there's no activity yet, to nudge a workout.
