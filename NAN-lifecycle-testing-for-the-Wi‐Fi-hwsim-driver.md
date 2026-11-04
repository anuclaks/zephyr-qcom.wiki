## Summary

Add a dedicated NAN-management mode to the `hwsim` Wi-Fi driver and a matching
`WIFI_TYPE_NAN` interface role in the `wifi_nm`/hostap integration layer, so
that NAN's start/cluster-join/stop lifecycle can be exercised end-to-end on
`native_sim` through the real `net_mgmt` and HostAP control paths, with no
hardware and no RF simulation. The change is three commits: one in HostAP's
`wifi_nm` glue, one in the `hwsim` driver, and one adding the test suite that
exercises both.

## Background

Zephyr's NAN support (`CONFIG_WIFI_NM_WPA_SUPPLICANT_NAN`) lets wpa_supplicant
run the NAN Discovery Engine on an interface. Some drivers expose NAN
management on a **separate** net_if from the station interface rather than
multiplexing it onto the STA interface. There was no way to register that
second interface with wpa_supplicant as a NAN-management interface, and no
driver in-tree modeled this split-interface shape, so the path was untested.

## Proposed change

```
          net_if (STA)                 net_if (NAN)
               |                            |
       WIFI_TYPE_STA                WIFI_TYPE_NAN
               |                            |
               +------------+---------------+
                            |
                        wifi_nm
                            |
            add_interface() / get_iface_caps()
                            |
              +-------------+--------------+
              |                            |
     ctrl_iface "interface_add"   nan_add_handler() (eloop)
     (existing STA path)          wpa_supplicant_add_iface()
                                  with wpa_interface.nan_mgmt=true
```

1. **`modules: hostap: add dedicated NAN management interface`**
   PR - https://github.com/zephyrproject-rtos/zephyr/pull/124072

2. **`drivers: wifi: hwsim: add NAN management interface support`**
   Add a dedicated `hwsim` driver-ops table for devicetree nodes marked
   `nan-management`. These nodes model only the NAN start/cluster-join/stop
   lifecycle: they report `WIFI_TYPE_NAN`, advertise
   `WPA_DRIVER_FLAGS2_SUPPORT_NAN` and
   `WPA_DRIVER_FLAGS_NAN_SUPPORT_SYNC_CONFIG`, and simulate an asynchronous
   cluster notification with an eloop timer
   (`CONFIG_WIFI_HWSIM_NAN_CLUSTER_EVENT_DELAY_MS` after a validated start).
   They do not join the frame-relay medium and do not implement discovery,
   synchronization, data paths, or pairing.
   Commit: https://github.com/zephyrproject-rtos/zephyr/commit/61cd4dd72e845fd4ad8a07deac0cb5d45594870e

3. **`tests: drivers: wifi: add hwsim NAN lifecycle tests`**
   A `native_sim` ZTEST suite with one STA and one dedicated NAN-management
   `hwsim` interface, driving the real `net_mgmt`/HostAP control path.
   Commit: https://github.com/zephyrproject-rtos/zephyr/commit/d1c7da166f68adf46ba8f201cb210afc0d236150

## New Kconfig

- `WIFI_NM_WPA_SUPPLICANT_NAN_MGMT_IFACE` (hostap, default `n`): registers a
  driver-provided, dedicated net_if for NAN management with
  `nan_mgmt=true`, instead of running the NAN Discovery Engine on the
  station interface. Depends on `WIFI_NM_WPA_SUPPLICANT_NAN`.
- `WIFI_HWSIM_NAN` (hwsim, menuconfig, depends on the Kconfig above): enables
  the dedicated NAN management nodes marked `nan-management` in devicetree.
- `WIFI_HWSIM_NAN_CLUSTER_EVENT_DELAY_MS` (default 1, range 1-1000): delay
  between an accepted NAN start and the modeled cluster event. Stop or
  interface removal cancels a pending notification.

Both default to off/not-selected, so the change is opt-in and inert for every
existing board and driver.

## Why a real driver op was missing

`wifi_nm`'s dispatch was already generic over `WIFI_TYPE_MAX`, so the gap
wasn't in the NM layer — it was that no in-tree driver exposed a second net_if
dedicated to NAN management, and the ctrl_iface interface-add path cannot
reach `wpa_supplicant_add_iface()` for the `zephyr` driver backend (no
`if_add` callback). Without a driver that reports `WIFI_TYPE_NAN` on a
distinct net_if, the new `add_interface()` branch and the eloop-posted
`nan_add_handler()` path had no exerciser; `hwsim` is extended here
specifically to close that gap under test.

## Test coverage

| Test | What it checks |
|---|---|
| `test_registration_and_sta_isolation` | Separate NAN/STA roles and identity; NAN start/stop leaves STA status unchanged; STA rejects/ignores NAN requests |
| `test_start_cluster_stop_restart` | Duplicate start rejected, repeated stop tolerated, fresh cluster event consumed after restart |
| `test_stop_cancels_pending_cluster` | Stop before the delayed notification prevents that cluster ID from ever reaching status |
| `test_remove_cancels_pending_cluster` | Interface removal cancels a pending cluster event; requests fail while absent; registration and NAN start work again after re-adding |
| `test_invalid_management_requests` | Malformed requests (`NULL`, empty name/value, invalid op) are rejected without blocking a subsequent valid start |
| `test_rejected_configuration_preserves_valid_config` | HostAP rejects invalid `master_pref`/`cluster_id` settings while keeping the previously accepted configuration |
| `test_failed_start_recovery` | A driver-refused start (unsupported dual-band) delivers no stray cluster event and a retry with supported settings succeeds |
| `test_sta_reregistration_preserves_nan` | STA interface down/up churn does not disturb an active NAN context or its cluster |


## Message sequence chart

The chart below traces `test_start_cluster_stop_restart` across every layer
the test actually exercises: the `net_mgmt` request, HostAP's NAN command
dispatch, the hostap-side driver wrapper (`driver_zephyr.c`), the new
`hwsim` NAN ops (`wifi_hwsim_supp.c`), the eloop timer that models the
cluster event, and the `NAN_STATUS` string the test polls.

```mermaid
sequenceDiagram
    participant Test as Test<br/>(ztest main.c)
    participant NM as net_mgmt /<br/>wifi_nm
    participant NAN as wpa_supplicant<br/>NAN ctx (nan.c)
    participant Drv as driver_zephyr.c /<br/>wifi_hwsim_supp.c
    participant Eloop as HostAP eloop<br/>(timer)
    participant Status as NAN_STATUS string<br/>(nmi=/cluster_id=)

    Note over NM,Eloop: One-time setup on admin-up - nan_add_handler() &rarr; wpa_supplicant_add_iface()<br/>&rarr; wpa_supplicant_driver_init() &rarr; wpa_drv_zep_get_mac_addr() &rarr; wpas_nan_init() sets nan.nmi_addr

    Test->>NM: net_mgmt(NET_REQUEST_WIFI_NAN, NAN_OP_START)
    NM->>NAN: NAN_START ctrl command
    NAN->>Drv: wpa_drv_zep_nan_start()
    Drv->>Eloop: eloop_register_timeout(CLUSTER_EVENT_DELAY_MS, hwsim_nan_cluster_join)
    Drv-->>NAN: return 0 (OK)
    NAN-->>NM: return 0 (OK)
    NM-->>Test: NAN_START returns OK

    Note over Eloop: delay elapses - CONFIG_WIFI_HWSIM_NAN_CLUSTER_EVENT_DELAY_MS (200ms in test prj.conf)
    Eloop->>Drv: timeout fires, calls hwsim_nan_cluster_join()
    Drv->>NAN: wpa_supplicant_event(EVENT_NAN_CLUSTER_JOIN) reports cluster formed
    Note over NAN: nan.c updates nan_started=1, cluster_id = locally-generated cluster MAC

    Test->>NM: poll via net_mgmt(NET_REQUEST_WIFI_NAN, NAN_OP_STATUS)
    NM->>NAN: NAN_STATUS ctrl command
    NAN->>Status: writes nan_started, nmi and cluster_id fields
    Status-->>NAN: status string
    NAN-->>NM: status string
    NM-->>Test: match confirms cluster join observed

    Test->>NM: net_mgmt(NET_REQUEST_WIFI_NAN, NAN_OP_STOP)
    NM->>NAN: NAN_STOP ctrl command
    NAN->>Drv: wpa_drv_zep_nan_stop()
    Drv-->>Eloop: eloop_cancel_timeout() (if still pending)
    Note over NAN: nan_started=0, subsequent NAN_STATUS no longer reports a cluster_id
```

