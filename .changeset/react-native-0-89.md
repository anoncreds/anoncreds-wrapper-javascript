---
'@hyperledger/anoncreds-react-native': patch
---

fix(react-native): build on Android with React Native 0.89, which failed because `folly/folly-config.h` was not found. The native module now compiles with React Native's Folly flags.
