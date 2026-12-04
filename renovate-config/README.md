# Renovate Configuration

This includes Renovate configuration presets for dependency management:

## Using the Base Preset

Add to your project's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>konfidence-project/.github//renovate-config/presets/base.json5"
  ]
}
```

## Features Included

- **Auto-merge**: Hermit minor and patch updates retain platform auto-merge with squash merging
- **Release cooldown**: Helm chart and Helm-values image updates wait at least seven days after release
- **Semantic commits**: All updates use conventional commit format
- **Smart grouping**: Related updates are grouped together
- **Security focused**: Vulnerability updates are prioritized

## Release-age Policy

Routine updates from `helmv3` and `helm-values` use a seven-day
`minimumReleaseAge` with strict release filtering. Releases still inside the
cooldown are not selected for update PRs. Missing release timestamps do not
silently bypass the delay: those versions remain pending. Inspect the dependency
dashboard and datasource metadata if an update is unexpectedly held back.

The Hermit datasource does not supply release timestamps, so Hermit is deliberately
excluded from this cooldown. Its existing minor/patch auto-merge rules are unchanged.
The preset does not override Renovate's vulnerability-alert release-age exemption.
Existing review requirements, required checks, and merge protections still apply.

## Preset Structure

The configuration is organized into presets for different purposes:

- **base.json5**: Main preset with all standard configurations
- Additional presets can be added for specific use cases

## Customization

You can extend or override the base preset in your project:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>konfidence-project/.github//renovate-config/presets/base.json5"
  ],
  "schedule": ["after 10pm every weekday"],
  "timezone": "Europe/Berlin"
}
```

## Common Overrides

### Disable Auto-merge
```json
{
  "packageRules": [
    {
      "matchPackagePatterns": ["*"],
      "automerge": false
    }
  ]
}
```

### Add Custom Schedule
```json
{
  "schedule": ["before 3am on Monday"]
}
```

### Group Specific Dependencies
```json
{
  "packageRules": [
    {
      "matchPackageNames": ["@types/node", "typescript"],
      "groupName": "typescript dependencies"
    }
  ]
}
```