# Changelog

## 1.0.8

- Adds .NET 11. Multi-target libraries keep their existing frameworks and add net11. Single-target libraries are net11.


## 1.0.7

- Document Android and iOS host permissions required for the plugin to work.

## 1.0.6

- Include a small Android resource so the library AAR is a valid zip (empty AAR broke project-reference sample builds)

## 1.0.4

- `AppLockPage` lock cover is defined in XAML; layout and public API are unchanged

## 1.0.0

- Application-security workflow for .NET MAUI on Android and iOS
- `AppLock.Configure` / `await AppLock.RequireAuthenticationAsync()`
- Background grace period (`LockAfter`), then lock on resume
- Face ID, Touch ID, fingerprint, and device PIN / credential
- `AppLockPage` cover so the rest of the app is not visible while locked
- Sample app and unit tests for the lock timer, single-flight prompt, and step-up gate
