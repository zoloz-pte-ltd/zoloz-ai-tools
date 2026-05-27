# ZOLOZ GitHub Repositories

## Repository Overview

| Repository | URL | Language | Purpose |
|------------|-----|----------|---------|
| zoloz-api-sdk | https://github.com/zoloz-pte-ltd/zoloz-api-sdk | Java | Gateway communication SDK (signing, encryption) |
| zoloz-integration-examples | https://github.com/zoloz-pte-ltd/zoloz-integration-examples | Java | Server-side integration examples for all products |
| zoloz-demo-android | https://github.com/zoloz-pte-ltd/zoloz-demo-android | Android (Java/Kotlin) | Android demo app |
| zoloz-demo-ios | https://github.com/zoloz-pte-ltd/zoloz-demo-ios | iOS (ObjC/Swift) | iOS demo app |
| zoloz-demo-harmonyOS | https://github.com/zoloz-pte-ltd/zoloz-demo-harmonyOS | ArkTS | HarmonyOS demo app |

## Server-Side Examples Structure

`zoloz-integration-examples` contains:

### Basic Examples
| Path | Description |
|------|-------------|
| `basic/realid-native` | Real ID via native mobile SDK |
| `basic/realid-h5` | Real ID via mobile web (H5) |
| `basic/connect-native` | Connect via native mobile SDK |
| `basic/connect-h5` | Connect via mobile web (H5) |
| `basic/facecapture-native` | Face Capture via native SDK |
| `basic/facecapture-h5` | Face Capture via H5 |
| `basic/facecompare-api` | Face Compare API (pure API mode) |
| `basic/idrecognize-native` | ID Recognition via native SDK |
| `basic/idrecognize-h5` | ID Recognition via H5 |
| `basic/idrecognize-api` | ID Recognition API (pure API mode) |
| `basic/nfc-native` | NFC Reader via native SDK |
| `basic/privacydelete-api` | Privacy Delete API |

### Advanced Examples
| Path | Description |
|------|-------------|
| `advanced/nativeconnect-demo` | Full service for Connect (native) — end-to-end |
| `advanced/webekyc-demo` | Full service for eKYC (H5) — end-to-end |

## How to Guide Users with GitHub Examples

### For server-side integration:

1. **Recommend zoloz-api-sdk first** — it's the foundation that handles gateway signing/encryption
2. **Point to the matching basic example** based on their product + integration mode
3. **For complex scenarios**, point to advanced examples (nativeconnect-demo or webekyc-demo)

### For mobile client:

1. **Recommend the matching demo app** (Android/iOS/HarmonyOS)
2. The demo apps require a backend server — point them to zoloz-integration-examples for that
3. Key integration points in the demo:
   - Getting `metaInfo` via `ZLZFacade.getMetaInfo()`
   - Launching SDK with `clientCfg` from server
   - Handling `ZLZResponse` callback

### Typical integration steps to walk users through:

1. Set up the backend:
   - Add zoloz-api-sdk Maven dependency
   - Configure `OpenApiClient` with credentials (clientId, merchant private key, ZOLOZ public key)
   - Implement Initialize API endpoint
   - Implement Checkresult API endpoint

2. Set up the client:
   - Add ZOLOZ SDK dependency (Maven/CocoaPods/ohpm depending on platform)
   - Call your backend's Initialize endpoint to get `clientCfg`
   - Pass `clientCfg` to `ZLZFacade.start()` along with `metaInfo`
   - Handle the callback result

3. Test end-to-end:
   - Use ZOLOZ Demo App to verify server setup
   - Check results in ZOLOZ Portal > Case Search
