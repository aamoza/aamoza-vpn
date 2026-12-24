# Aamoza VPN

A branded Android build based on the independently maintained Shir o Khorshid Psiphon client.

## Build

Run **Actions → Build Aamoza VPN → Run workflow**. The workflow checks out the upstream Android source, builds the Psiphon tunnel-core AAR, applies Aamoza branding, creates an Android release APK, and uploads it as a workflow artifact.

## Important network configuration

This repository does not contain private Psiphon server-list signing keys, live server-list endpoints, server-entry verification keys, or a Conduit compartment configuration. The workflow deliberately does not invent these credentials. The APK build is therefore a reproducible branded client build, but it is not configured with a live server network and must not be represented as a working VPN until legitimate network configuration is supplied.

No third-party server credentials or private signing keys are committed here.

## Upstream and license

The Android client is based on [Shir o Khorshid](https://github.com/shirokhorshid/shirokhorshid-android), itself based on the [Psiphon Android client](https://github.com/Psiphon-Inc/psiphon-android). The upstream project is GPL-3.0; this derivative retains GPL-3.0 obligations. See [LICENSE](https://github.com/shirokhorshid/shirokhorshid-android/blob/master/LICENSE).

Aamoza VPN is an independent project and is not affiliated with or endorsed by Psiphon Inc.
