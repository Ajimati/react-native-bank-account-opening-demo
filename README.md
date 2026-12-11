# Bank Account Opening Liveness Check on React Native TypeScript

Add passive liveness and face matching to a bank or fintech account-opening flow.

Start here if you need bank account opening liveness check in a React Native (TypeScript) app. It wires the FaceOnLive SDK into a simple capture flow you can extend.

## Where this fits

Account opening rules differ by country and by institution. Keep the liveness decision on the server and store only the outcome your compliance team needs, not raw images.

## Key features

- Digital account opening for banks and neobanks
- Passive liveness with no extra user actions
- Audit-friendly match scores for compliance review
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative), written in TypeScript
- Includes starter TypeScript source files for the app

## What you need

- Node.js LTS
- React Native CLI or Expo tooling
- An Android or iOS test device
- The FaceOnLive React Native module

## Getting started

1. Download the SDK files from [Face-Recognition-SDK-ReactNative releases](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative).
4. Open the project in VS Code and run it on a test device.

Tip: Test on a real device or a development build, since camera access is unreliable in some simulators.

## What's inside

```
react-native-bank-account-opening-demo/
├── README.md
├── .gitignore
├── App.tsx
├── src/verifyApi.ts
└── package.json
```

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Thanks for looking. The backend layer is intentionally small so you can swap in your own service code.
