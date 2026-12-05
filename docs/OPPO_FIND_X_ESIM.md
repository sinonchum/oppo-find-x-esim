# OPPO Find X Series eSIM Architecture & Field Notes (CN01 / ColorOS 17)

This fork (`sinonchum/oppo-find-x-esim`, forked from `sidnvy/8bercue`, AGPL-3.0-only) adapts 8bercue for **OPPO Find X series** devices (starting with the mainland China CN01 firmware) so built-in eUICC profiles can be read, downloaded (including Confirmation Code flows such as Free Mobile France), enabled, disabled, renamed, and deleted **without root or unlocking the bootloader**.

## Verified Hardware & Firmware

- **Device**: OPPO Find X9 Ultra (`PMA120`, device `OP61BDL1`)
- **ROM**: `PMA120_17.0.1.200(CN01)` — Android 17 (API 37), Security Patch `2026-11-01`
- **Security State**: Bootloader locked (`ro.boot.flash.locked=1`, `ro.boot.verifiedbootstate=green`), SELinux `Enforcing`, non-root
- **Active Transport**: `HAL_AIDL` → `android.hardware.secure_element.ISecureElement/SIM2`
- **Target Chip**: Built-in eUICC (`simSlotIndex=1`, `isEmbedded=1`, `isRemovableEmbedded=0`, `cardId=0`)
- **Verified Operations**: Read-only discovery, `GetEID`, `GetProfilesInfo`, profile download & activation, coexistence with physical SIM in slot 0

## Why ADB Shell Can Access the Built-in eUICC Without Root

On ColorOS CN01, normal third-party apps are blocked at two separate layers:

1. **System LPA (`EuiccController` → `com.oplus.euicc`)**:
   - System `EuiccConnector` binds exclusively to `/product/priv-app/EuiccOplus` (`priority=1000`, holds `WRITE_EMBEDDED_SUBSCRIPTIONS`).
   - User-installed Google SIM Manager (`com.google.android.euicc`, `priority=100` in `/data/app`) cannot obtain `PRIVILEGED` status or `WRITE_EMBEDDED_SUBSCRIPTIONS` on a locked bootloader.
2. **OMAPI (`com.android.se` / `SecureElementService`)**:
   - `dumpsys secure_element` shows `SIM1` and `SIM2` have empty OMAPI `Rules` (only 4 carrier-privilege entries), so ordinary apps calling OMAPI are rejected by `AccessControlEnforcer`.

When authorized via ADB (on-device wireless ADB, computer USB ADB, or Shell-mode Shizuku), the companion runs as **`uid=2000(shell)` / `u:r:shell:s0`** and directly discovers `ISecureElement` AIDL HAL services. On the Find X9 Ultra, two real SELinux policy rules intersect cleanly:

- **Process split on Qualcomm QTI**:
  - `ISecureElement/eSE1` is served by `android.hardware.secure_element-service.qti` (`u:r:hal_secure_element_default:s0`) — **blocked** with `avc: denied { call }`.
  - `ISecureElement/SIM1` and `ISecureElement/SIM2` (built-in eUICC) are served by **`qcrilNrd`** (`u:r:rild:s0`).
- **Rule 1 (`service_manager find`)**:
  - `/system/etc/selinux/plat_sepolicy.cil` grants `(allow shell base_typeattr_1031 (service_manager (find)))`, and `base_typeattr_1031` does **not** exclude `hal_secure_element_service`.
- **Rule 2 (`binder call`)**:
  - `/vendor/etc/selinux/vendor_sepolicy.cil` includes `rild` in `binderservicedomain`:
    `(typeattributeset binderservicedomain (... rild ...))`.
  - `/system/etc/selinux/plat_sepolicy.cil` places `shell` in `appdomain` and allows `(allow appdomain binderservicedomain (binder (call transfer)))`.

Because `qcrilNrd` exposes `ISecureElement/SIM2` without re-running OMAPI ARA-M checks, the Shell companion opens the GSMA **ISD-R** logical channel (`A0000005591010FFFFFFFF8900000100`) and executes standard ES10b/ES10c APDUs via bundled `lpac 2.3.0` (`libeuicc`).

## What This Bypasses vs. Hardware/Policy Boundaries

### Bypassed (OPPO Software Layer in `com.oplus.euicc`)
- **Missing Confirmation Code UI**: `com.oplus.euicc` only registers `PROVISION_EMBEDDED_SUBSCRIPTION` and lacks `RESOLVE_CONFIRMATION_CODE`, preventing installation of carriers such as **Free Mobile (France)** (`LPA:1$...$...$$1`). This app parses the confirmation-code flag, auto-reveals the confirmation code input as you type/paste, trims accidental whitespace, and passes `-c <code>` directly to `lpac`.
- **`com.oplus.euicc.DownloadChecker` checks**: Because `EuiccOplus` is never invoked, its software checks (`CODE_PROFILE_LIMIT_REACHED`, `CODE_CAN_NOT_DOWNLOAD_FROM_NON_MAINLAND_CHINA`, `CODE_CAN_NOT_DOWNLOAD_FROM_UNKNOWN_SMDP`, `getSmdpInChinaBy`) are bypassed.

### Not Bypassed (Hardware, Modem, Operator, and OTA Boundaries)
- **Single Active eSIM (No MEP)**: `/my_product/etc/permissions/com.oplus.android-features.xml` explicitly declares `<unavailable-feature name="android.hardware.telephony.euicc.mep"/>` with `persist.radio.multisim.config=dsds`. You can store multiple profiles subject to eUICC NVM capacity and chip firmware, but only **1 physical SIM + 1 active eSIM** can be online simultaneously.
- **Operator SM-DP+ & Chip Firmware Rules**: GSMA RSP cryptographic authentication, EID allowlists, and activation-code validity remain enforced by the operator SM-DP+ server and the eUICC firmware.
- **OTA Security Patch Risk**: A future ColorOS or Android update that removes `hal_secure_element_service` from `shell`'s `service_manager find` or removes `rild` from `binderservicedomain` will close the `HAL_AIDL` route (falling back to the experimental `ITelephony` route if permitted by the ROM).

## Side-by-Side Coexistence with Upstream 8bercue

To keep upstream `dev.sid.fiveberinspector` untouched (preserving existing pairing keys and safety journals), this fork isolates its runtime footprint:

- **Application ID**: `com.sinonchum.oppofindxesim` (Java namespace remains `dev.sid.fiveberinspector` for JNI/AIDL compatibility)
- **Launcher Name**: `OPPO Find X eSIM`
- **Shell Runtime Directory**: `/data/local/tmp/oppo-find-x-esim-lpac`
- **Operation Journal Directory**: `/data/local/tmp/oppo-find-x-esim-state`
- **Legacy Unix Socket**: `oppo_find_x_esim_v1`
