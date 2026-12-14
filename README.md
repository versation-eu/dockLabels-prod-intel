# DockLabels Changelog

---

## v0.9.4 -- 14 December 2026

### App Changes

- **Unlimited offline use for licensed users:** Removed the old 30-day offline lockout - once activated, the app keeps working indefinitely even without internet access.
- **Better first-launch experience:**
  - Short Name Mode now properly starts enabled on brand-new installs.
  - While waiting for macOS Accessibility permission, the menu bar icon now appears right away (with an option to open Settings or quit) and properly triggers the macOS permission prompt.
  - Translated the Accessibility prompt, pending-permission menu item, and expired-trial activation window into all 5 languages (English, German, Italian, Spanish, French).
- **Live Light/Dark theme switching:** Labels set to Auto theme now update immediately when macOS switches between Light and Dark mode.
- **More reliable licensing and trial handling:**
  - Automatically cleans up spaces and capitalization in pasted license keys and fixes cursor/editing glitches in the license field.
  - Properly handles deactivated, revoked, or refunded keys, and fixes a bug where entering a license after the trial expired could leave the app partially uninitialized.
  - Fixed date calculations on non-English / non-Gregorian macOS calendars and ensured the earliest trial start date is always kept.
- **Intel Mac update fix:** Fixed the Intel release packaging (`DockLabels.app` instead of `DockLabels-Intel.app`) and made the in-app updater more resilient when installing updates on Intel Macs.
- **Crash prevention:** Replaced unsafe force-casts in the Dock reader with safe checks.

### Cloudflare Workers & Backend

- **Trial worker:**
  - Fixed an off-by-one bug in the 14-day trial day counter so days are calculated cleanly by calendar date.
- **Licensing worker:**
  - Secured the Gumroad refund/dispute webhook.
  - Improved error handling so temporary Gumroad outages are not treated as invalid keys.

---

## v0.9.3 -- 13 November 2026

### Important
- **Intel Macs still on 0.9.2**: the in-app update button downloads the Apple Silicon build, which will not run on an Intel Mac. Download the Intel build directly instead: https://github.com/versation-eu/dockLabels-prod-intel/releases/latest/download/DockLabels.zip (0.9.3 and later choose the right build automatically).

### New
- **Additional UI languages**: German, Italian, Spanish, French.
- **Match label background width with icons**: Matches the icon artwork for short app names. Thanks to Geoff for this idea. Experimental.
- **Per-app show?/short? labels possible**: more control.
- **Slightly more structured settings window.**

### Fixed
- **Multi-monitor support**: labels could disappear/clip during Dock jumping to/from a secondary display.
- **Auto Settings height**: keeps the Dock "active app" dot visible.
- **Custom-label fields**: cut/copy/paste support. 30-character limit.
- **Vertical Offset dead zone**: labels react from the slider's low end.
- **Possible crash fixed**: inside Color.toHex().
- **Trial date mismatch.**
- **Settings window**: stop updating its app list even when closed.

---

## v0.9.2 -- 07 May 2026

### Performance & Memory
- **Fixed massive memory leak**: NSVisualEffectView `.behindWindow` removed. Replaced with lightweight semi-transparent CALayer backgrounds
- **CF memory leaks fixed**: AXUIElementCopyAttributeValue retain counts now consumed via `takeRetainedValue()`
- **CGFontStrike / layer backing store explosion eliminated**: font sizes rounded to 0.5-step increments during Dock zoom
- Polling reduced from 144Hz to 60Hz
- Title/text caching at 5-second intervals, instant refresh on settings change

### Visual
- **Labels now have semi-transparent backgrounds**: clean look. Theme-aware light/dark.
- Font size slider updates labels in real-time during drag (no more waiting for slider to stop)
- Vertical offset slider: instant visual feedback

### Fixes
- CFArray leak in `getDockIconsCached()`: one CFArray leaked every tick at 60Hz
- Settings refresh gated on window visibility (was refreshing while hidden)
- Dock position detection cached for 5s to reduce AX overhead

---

## v0.9.1 -- 19 April 2026

### Licensing & Backend
- **Gumroad Integration** - License keys verified against Gumroad API
- **Device Limit** - 3 devices per license
- **WAF Rate Limiting** - Cloudflare WAF handles rate limiting (2 req/10s per IP)

### App Changes
- **Trial Mode** - 14-day free trial with modeless activation window when expired
- **Soft Hyphen Fix** - German "Systemeinstellungen" now correctly shortens to "Einstell." (handles U+00AD soft hyphen)
- **Settings UI** - "Deactivate and Quit" button, improved layout with bugs/feedback row
- **Unified Short Names** - 84 redundant entries removed from dictionary (where long name = short name)
- **Added More Languages** - to handle short mode

### Build System
- **Dual Architecture Scripts** - Separate builds for Intel (x86_64) and Apple Silicon (arm64)
- **Notarized Builds** - Both architectures signed with Developer ID and notarized

---
