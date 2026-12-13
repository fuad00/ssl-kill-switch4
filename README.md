# SSL Kill Switch 4 (Discontinued on GitHub)

> [!IMPORTANT]
> **This GitHub repository is archived and read-only.** Development and support on GitHub have ended. No further updates or releases will be published here.
>
> Project repository on [Codeberg](https://codeberg.org/fuad/ssl-kill-switch4).

The original README is preserved below for historical reference.

---

Next Generation of the iOS/macOS tweak **SSL Kill Switch** — with much, *much* more support.

This is a blackbox tool to disable SSL certificate validation — including certificate pinning — inside iOS and macOS Apps, for authorized security testing and research.

It descends from [nabla-c0d3/ssl-kill-switch2](https://github.com/nabla-c0d3/ssl-kill-switch2) and
[NyaMisty/ssl-kill-switch3](https://github.com/NyaMisty/ssl-kill-switch3), and folds in the best fixes
and features from across that project's pull requests and forks (see [Credits](#credits)).

## Features

Carried over from SSL Kill Switch 3:

- **Fishhook support** (iOS 15+, ARM64/ARM64e) — hook in the non-jailbreak era
- **Rootless / Roothide support** (iOS 15+) for modern jailbreaks (Dopamine etc.)
- Hooks `SecIsInternalRelease` so `AppleServerAuthenticationNoPinning` can be set
  (see <https://vtky.github.io/2021/01/05/apple-globalpreferences>)
- Disables the `SecTrustEvaluate` family of functions
- Disables `[NSURLSessionDelegate URLSession:didReceiveChallenge:completionHandler:]`
- Low-level TLS hooks across iOS versions: SecureTransport (iOS 8–9),
  `tls_helper_create_peer_trust` (iOS 10–11), BoringSSL `SSL_(CTX_)set_custom_verify` (iOS 12–13+)
- Third-party pinning bypasses from [sensepost/objection](https://github.com/sensepost/objection):
  **AFNetworking**, **TrustKit**, **Cordova** `SSLCertificateChecker-PhoneGap-Plugin`, and **CocoaSPDY**

New in SSL Kill Switch 4 (consolidated from upstream PRs & forks):

- **Fixed AFNetworking `policyWithPinningMode` hooks** that could crash — the hooks now use the correct
  `id` return type and `NSUInteger` pinning mode, and call the correct original implementation.
  *(from PR #30 by [@P4nda0s](https://github.com/P4nda0s))*
- **New `SecTrustGetTrustResult` hook** — forces a cached-trust lookup to report `kSecTrustResultProceed`,
  catching apps that read the trust result without re-evaluating.
  *(from the [@0x13f8](https://github.com/0x13f8) fork)*
- **Greatly expanded injection filter** (`SSLKillSwitch2.plist`) covering `com.apple.Security` and a
  broad set of Apple system services — far wider coverage for Unity games and system daemons.
  *(from PR #17 by [@rxbit](https://github.com/rxbit) and the [@yushizhuo](https://github.com/yushizhuo) fork)*
- **AirDrop excluded by default** (`com.apple.sharingd`) to avoid breaking it while hooking broadly.
  *(from the [@profiles](https://github.com/profiles) fork)*
- **Modernized CI** — `actions/checkout@v4`, `actions/cache@v4`, `actions/upload-artifact@v4` with
  de-duplicated artifact names, `softprops/action-gh-release@v2`, and the deprecated `::set-output`
  replaced with `$GITHUB_OUTPUT`.

## Usage

1. Grab a build from the [Releases](../../releases) page, or build it yourself.
   A nightly build is also produced by GitHub CI.
2. **Rootless jailbreak** (e.g. Dopamine): install the `+rootless` deb via Sileo (or `dpkg -i`),
   respring, then toggle it in **Settings**.
3. **Roothide jailbreak**: install the `+roothide` deb, respring, then toggle it in **Settings**.
4. **Rootful jailbreak** (e.g. checkra1n): install the `+rootful` deb via Sileo (or `dpkg -i`),
   respring, then toggle it in **Settings**.
5. **Not jailbroken**: use a signing tool such as *Sideloadly* or *ESign* to inject the **dylib**
   into the IPA and install it.

Then enable **Disable Certificate Validation** in the SSL Kill Switch 4 settings pane. Use the
**Excluded BundleIDs** field (comma-separated) to skip specific apps, and **Log Level** to control logging.

## Building

**Theos** is required. **macOS** is also required for rootless/roothide builds.

Fetch submodules first (the ARM64e-capable [fishhook](https://github.com/jevinskie/fishhook)):

```bash
git submodule update --init --recursive
```

Substrate (jailbreak) builds:

```bash
# Rootful
make package
# Rootless
make package ROOTLESS=1
# Roothide
make package ROOTHIDE=1
ls packages
```

Fishhook (non-jailbreak) builds:

```bash
# Debug
make FISHHOOK=1
ls .theos/obj/debug/SSLKillSwitch2.dylib
# Release
make FISHHOOK=1 FINALPACKAGE=1
ls .theos/obj/SSLKillSwitch2.dylib
```

## Credits

SSL Kill Switch 4 is an aggregation of community work. Thanks to:

- [Alban Diquet (nabla-c0d3)](https://github.com/nabla-c0d3) — original SSL Kill Switch / SSL Kill Switch 2
- [NyaMisty](https://github.com/NyaMisty) — SSL Kill Switch 3 (fishhook, rootless/roothide, Security & objection bypasses)
- [@P4nda0s](https://github.com/P4nda0s) — AFNetworking `policyWithPinningMode` crash fix (PR #30)
- [@rxbit](https://github.com/rxbit) — `com.apple.Security` injection filter entry (PR #17)
- [@0x13f8](https://github.com/0x13f8) — `SecTrustGetTrustResult` hook
- [@yushizhuo](https://github.com/yushizhuo) — expanded Apple system-service injection filter
- [@profiles](https://github.com/profiles) — modern CI actions and AirDrop-ignore default
- [sensepost/objection](https://github.com/sensepost/objection) — third-party pinning bypass techniques

## License

MIT. See [LICENSE](LICENSE). Original source headers and upstream copyright notices are retained.
