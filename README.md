# iOS Strong Password AutoFill drops the text style of the unfocused secure field

Minimal reproducer for React Native 0.89.1 (community template, New Architecture). Only `App.tsx` was changed.

## Run

```sh
npm install
npx react-native spm update # generates the iOS package files, needed once after cloning
npm run ios
```

## Steps

1. Tap the "Password" field and wait for the "Use Strong Password?" panel (about 10 seconds on a fresh simulator).
2. Tap "Fill Strong Password".
3. Compare the two password fields.

**Expected:** both keep `textAlign: 'center'`, `fontSize: 18` and `color: 'purple'`.

**Actual:** "Confirm password" is left-aligned with the system text style. On iOS 27.2 iOS draws AutoFilled dots dark in both fields, so compare alignment and size there.

Reproduced on iPhone 17 simulators with iOS 26.2 and iOS 27.2. The email field is needed: without a username field, iOS did not offer a strong password.
