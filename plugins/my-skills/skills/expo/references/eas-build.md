# EAS Build Reference

## Build Profiles

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "ios": { "simulator": true }
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview"
    },
    "production": {
      "autoIncrement": true,
      "channel": "production"
    }
  }
}
```

## Common Commands

```bash
# Build for simulator (fast, no signing needed)
eas build --profile development --platform ios --local

# Build for device
eas build --profile development --platform ios

# Production build
eas build --profile production --platform all

# Check build status
eas build:list

# Download build artifact
eas build:download --id <build-id>
```

## OTA Updates with EAS Update

```bash
# Publish update to a channel
eas update --channel production --message "Fix crash on login"

# Preview channel for staging
eas update --channel preview --message "New feature"
```

```tsx
// app.json
{
  "expo": {
    "updates": {
      "url": "https://u.expo.dev/<project-id>"
    },
    "runtimeVersion": {
      "policy": "appVersion"
    }
  }
}
```

## Secrets

```bash
# Add secret to EAS (available during build)
eas secret:create --scope project --name API_SECRET --value "..."

# List secrets
eas secret:list
```
