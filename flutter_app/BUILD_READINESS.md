# Android signal APK build readiness

This file records the release boundary for the Android client.

## Confirmed client safeguards in this branch

- The Flutter client routes Angel One signal endpoints to the AI-TRADING signal backend over HTTPS.
- Backend access keys are read from Android secure storage; no broker credentials are embedded in Dart constants.
- Signal API failures are surfaced as errors; the client does not replace failed requests with generated market snapshots.
- The Android build workflow runs Dart analysis, Flutter tests, and APK configuration checks, including a guard against broker order-placement endpoints in the APK.

## Live-data and integration release gates

- Angel One SmartAPI credentials and authenticated live market data must be verified against the deployed backend. A successful APK build alone does not prove a live feed.
- The ILuvMarkets public site currently exposes option-chain tables through embedded Google Sheets/HTML views. No documented structured API contract, authorization terms, or stable machine-readable export has been verified. Therefore this app must not scrape those views or label them as live API data. Add an ILuvMarkets adapter only after an official/authorized structured endpoint and its schema/terms are confirmed.
- If market timestamps are absent, stale, or inconsistent, the user interface must remain WAIT / DATA REQUIRED; cached or synthetic values must never become actionable.
- This app is signal-only. It must not submit, modify, or cancel broker orders.

## Build outputs

The Android GitHub Actions workflow produces a universal release APK and an ARM64 release APK as workflow artifacts. These are build outputs, not evidence of live trading readiness. Validate installation, broker session, exchange timestamps, option-chain completeness, and paper-trading behavior on-device before relying on any signal.
