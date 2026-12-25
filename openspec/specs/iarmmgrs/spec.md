# iarmmgrs Specification

## Purpose

The iarmmgrs component is a set of RDK middleware daemons (SysMgr, DSMgr, MFRMgr, DISKMgr, DeviceUpdateMgr) that register on the IARM Bus. They expose platform state, device settings, manufacturer functions, disk events and device-update coordination to peer processes through RPC calls and broadcast events.

## Description

Each manager is a separate daemon (see `conf/*.service`) that registers a well-known name on the IARM Bus, exposes RPC calls and broadcast events to peers, and logs through the RDK logger. The `receiver`, `rdmmgr` and `maintenance` directories contain interface headers only.

## Requirements

### Requirement: Common manager lifecycle
Each manager daemon SHALL initialize itself on the IARM Bus under its well-known name, connect to the bus, and register its events and RPC calls before serving peers. On shutdown it SHALL disconnect from the bus and release its resources.

#### Scenario: Successful start
- **WHEN** a manager daemon starts and the IARM Bus daemon is reachable
- **THEN** the manager registers its bus name, events and calls and enters its steady-state loop

#### Scenario: Bus initialization failure
- **WHEN** the bus initialization or connection step fails during start
- **THEN** the manager reports the failure to its caller (`IARM_RESULT_INVALID_STATE` or the underlying error) and does not enter its steady-state loop

#### Scenario: Orderly stop
- **WHEN** a manager is stopped after a successful start
- **THEN** it disconnects from the IARM Bus and terminates its bus session

### Requirement: Well-known bus names
The managers SHALL register the bus names `SYSMgr` (SysMgr), `DSMgr` (DSMgr), `MFRLib` (MFRMgr), `DISKMgr` (DISKMgr) and `DeviceUpdateManager` (DeviceUpdateMgr).

#### Scenario: Peer addresses a manager
- **WHEN** a peer process calls an RPC or subscribes to an event using a manager's bus name
- **THEN** the call or subscription is served by that manager's daemon

### Requirement: Steady-state heartbeat
SysMgr, DISKMgr and MFRMgr SHALL log a heartbeat message every 300 seconds while running.

#### Scenario: Idle daemon
- **WHEN** a manager runs for 300 seconds with no peer traffic
- **THEN** it logs a heartbeat message

### Requirement: Service readiness signalling
When built with systemd notification enabled, SysMgr and MFRMgr SHALL send a systemd ready notification once start-up completes, and SysMgr SHALL write a PID file under the configured PID path when one is defined.

#### Scenario: Notify-type service start
- **WHEN** SysMgr completes start-up in a build with systemd notification enabled
- **THEN** it sends `READY=1` with its main PID to systemd

### Requirement: Configurable logging
Each manager SHALL log through the RDK logger under its own module (`LOG.RDK.SYSMGR`, `LOG.RDK.DSMGR`, `LOG.RDK.DISKMGR`) when the RDK logger is enabled, and to standard output otherwise.

#### Scenario: Logger disabled
- **WHEN** a manager is built or run without the RDK logger
- **THEN** its log messages are written to standard output

### Requirement: System state query
SysMgr SHALL return the full cached system-state snapshot to peers that call `GetSystemStates`. The snapshot SHALL include, for each tracked subsystem, its state, error flag and payload.

#### Scenario: Query before any update
- **WHEN** a peer calls `GetSystemStates` before any subsystem has reported a state
- **THEN** SysMgr returns the snapshot with all states zeroed except HDCP enabled, which defaults to 1

#### Scenario: Query after update
- **WHEN** a peer calls `GetSystemStates` after a subsystem reported a state change
- **THEN** the snapshot contains the most recently reported state, error and payload for that subsystem

### Requirement: System state updates
SysMgr SHALL subscribe to `IARM_BUS_SYSMGR_EVENT_SYSTEMSTATE` events from other components and SHALL update its cached state for the reported state identifier.

#### Scenario: Subsystem reports a state
- **WHEN** a component broadcasts a system-state event with a known state identifier, state value and payload
- **THEN** SysMgr stores that state, error and payload so later `GetSystemStates` calls return them

### Requirement: Serial number state sourcing
When built to use the manufacturer library for serial numbers, SysMgr SHALL obtain the STB serial number from MFRMgr on first request and cache it in the system-state snapshot.

#### Scenario: Serial number unavailable
- **WHEN** the serial number call to MFRMgr fails
- **THEN** SysMgr marks the serial-number state with an error and does not retry on the same request

### Requirement: HDCP profile persistence
SysMgr SHALL persist the HDCP profile as the presence (profile 1) or absence (profile 0) of the file `/opt/.hdcp_profile_1`. `GetHDCPProfile` SHALL return 1 when the file exists and 0 otherwise.

#### Scenario: Set profile 1
- **WHEN** a peer calls `SetHDCPProfile` with 1 and the current profile is 0
- **THEN** SysMgr creates `/opt/.hdcp_profile_1`, broadcasts `IARM_BUS_SYSMGR_EVENT_HDCP_PROFILE_UPDATE` with profile 1, and returns success

#### Scenario: Set profile 0
- **WHEN** a peer calls `SetHDCPProfile` with 0 and the current profile is 1
- **THEN** SysMgr removes `/opt/.hdcp_profile_1`, broadcasts the update event with profile 0, and returns success

#### Scenario: Unchanged or invalid profile
- **WHEN** a peer calls `SetHDCPProfile` with the current profile value or a value other than 0 or 1
- **THEN** SysMgr makes no change, broadcasts no event, and returns `IARM_RESULT_INVALID_STATE`

### Requirement: Key code logging preference
SysMgr SHALL keep an in-memory key-code logging preference that defaults to enabled. `SetKeyCodeLoggingPref` SHALL broadcast `IARM_BUS_SYSMGR_EVENT_KEYCODE_LOGGING_CHANGED` only when the value changes. The preference is not persisted across restarts.

#### Scenario: Preference changed
- **WHEN** a peer sets the preference to a value different from the current one
- **THEN** SysMgr stores it and broadcasts the changed event with the new value

#### Scenario: Preference unchanged
- **WHEN** a peer sets the preference to its current value
- **THEN** SysMgr broadcasts no event

#### Scenario: Preference read after restart
- **WHEN** SysMgr has restarted and a peer calls `GetKeyCodeLoggingPref`
- **THEN** it returns 1 (enabled)

### Requirement: DSMgr plugin-owned mode
When built with the DeviceSettings plugin enabled, DSMgr SHALL NOT control audio, video or power hardware and SHALL NOT register IARM calls or events. It SHALL only keep its process or service alive, and its systemd unit SHALL be a no-op that creates `/tmp/dsmgr.ready`.

#### Scenario: Plugin build start
- **WHEN** DSMgr starts in a build with the DeviceSettings plugin enabled
- **THEN** it creates its main loop, performs no hardware control, and returns success

### Requirement: DSMgr RPC interface
In the legacy (non-plugin) build, DSMgr SHALL register the calls `SetStandbyVideoState`, `GetStandbyVideoState`, `SetAvPortState`, `SetLEDStatus` and `SetRebootConfig`, and SHALL register the events `HDMI_HOTPLUG` and `HDCP_STATUS`.

#### Scenario: Peer sets standby video state
- **WHEN** a peer calls `SetStandbyVideoState` for a video port
- **THEN** DSMgr records the per-port standby setting in memory and applies it on later standby transitions

### Requirement: Resolution applied on display events
In the legacy build, DSMgr SHALL apply the video port resolution after boot once tune-ready is reported, on HDMI connect, and on HDCP authentication success.

#### Scenario: HDMI connected
- **WHEN** an HDMI hot-plug event reports the display connected
- **THEN** DSMgr clears the video background color and applies the resolution

#### Scenario: HDCP authenticated
- **WHEN** an HDCP status event reports authenticated
- **THEN** DSMgr cancels any pending delayed hot-plug resolution handler, applies the resolution, and reports the HDCP state to SysMgr as a system-state event

#### Scenario: HDCP authentication failure
- **WHEN** an HDCP status event reports authentication failure
- **THEN** DSMgr records that HDCP is not authenticated and reports the state to SysMgr

### Requirement: HDMI disconnect delay
When HDMI is disconnected and a component video port is present, DSMgr SHALL wait 5 seconds before applying the component-port resolution.

#### Scenario: Quick reconnect
- **WHEN** HDMI is reconnected before the 5 second delay elapses
- **THEN** the delayed component-port resolution is not applied

### Requirement: EDID-based resolution selection
For an HDMI port with a readable EDID in HDMI (not DVI) mode, DSMgr SHALL select the persisted resolution if the display supports it. Otherwise it SHALL try the same resolution at the alternate frame rate, then walk a fallback list, then use the platform default.

#### Scenario: Persisted resolution supported
- **WHEN** the persisted resolution is in the display's EDID-supported list
- **THEN** DSMgr applies it

#### Scenario: Persisted resolution unsupported
- **WHEN** the persisted resolution is not supported by the display
- **THEN** DSMgr tries the alternate frame-rate variant, then the fallback list (2160p, 1080p, 1080i, 720p, plus 576p on EU platforms, then 480p), then the platform default

#### Scenario: DVI display
- **WHEN** the connected display is not an HDMI device or its EDID cannot be read
- **THEN** DSMgr does not set a resolution on that port

### Requirement: Regional frame rates
DSMgr SHALL treat a platform as non-EU unless `/etc/device.properties` identifies an EU device. EU platforms SHALL use 50 Hz progressive and 25 Hz interlaced rates, and non-EU platforms SHALL use 60 Hz.

#### Scenario: EU platform
- **WHEN** the platform is detected as EU and a resolution variant is chosen
- **THEN** the 50 Hz or 25 Hz variant is used

### Requirement: Forced 4K disable
When forced 4K disable is set and the persisted resolution is 2160p, DSMgr SHALL apply the default resolution instead.

#### Scenario: 4K disabled
- **WHEN** forced 4K disable is true and the persisted resolution is 2160p
- **THEN** DSMgr applies the platform default resolution

### Requirement: Non-HDMI port resolution
For component, composite and RF ports, DSMgr SHALL apply the persisted resolution if the platform supports it and the platform default otherwise, without EDID negotiation.

#### Scenario: Persisted resolution unsupported on component
- **WHEN** the persisted resolution is not in the platform list for a component port
- **THEN** DSMgr applies the platform default

### Requirement: Event serialization
DSMgr SHALL queue incoming IARM events (up to 256) for processing on a worker thread rather than handling them in the bus callback.

#### Scenario: Queue full
- **WHEN** 256 events are already queued and another arrives
- **THEN** the new event is dropped and an error is logged

### Requirement: Power-state-driven AV and LED control
In the legacy build, DSMgr SHALL connect to the PowerController, retrying until it succeeds, and SHALL apply AV port and LED state on every power state change. In the ON state all video and audio ports SHALL be enabled. In other states audio ports SHALL be disabled and video ports SHALL follow their standby settings. The power LED SHALL be on in the ON state; in other states it SHALL be on for the TV profile and off otherwise.

#### Scenario: Connection not yet available
- **WHEN** the PowerController is not reachable at start-up
- **THEN** DSMgr keeps retrying the connection in the background about every 300 milliseconds

#### Scenario: Transition to standby on STB profile
- **WHEN** the power state changes from ON to a standby state on an STB profile
- **THEN** DSMgr disables audio ports, applies per-port standby video settings, and turns the power LED off

#### Scenario: Transition to standby on TV profile
- **WHEN** the power state changes from ON to a standby state on a TV profile
- **THEN** the power LED remains on

#### Scenario: Return to ON
- **WHEN** the power state changes to ON
- **THEN** DSMgr enables all video and audio ports and turns the power LED on

### Requirement: Product profile handling
DSMgr SHALL read the platform profile (`TV` or `STB`) from `RDK_PROFILE` in `/etc/device.properties` and SHALL use the matching product-traits behavior (TV or STB, EU or non-EU variant) for post-reboot power state and bootloader LED patterns.

#### Scenario: Post-reboot power state
- **WHEN** DSMgr determines the preferred post-reboot power state
- **THEN** TV and EU profiles prefer standby, and non-EU STB profiles restore the previous power state

#### Scenario: Profile unreadable
- **WHEN** the profile cannot be read from `/etc/device.properties`
- **THEN** DSMgr falls back to applying LED and AV port state directly without the product-traits behavior

### Requirement: Bootloader pattern retry
When DSMgr sets a bootloader pattern through MFRMgr and MFRMgr is not ready, DSMgr SHALL retry every 5 seconds for up to 60 seconds.

#### Scenario: MFRMgr not ready
- **WHEN** the set-bootloader-pattern call fails because MFRMgr is not registered yet
- **THEN** DSMgr retries every 5 seconds until it succeeds or 60 seconds have elapsed

### Requirement: Serialized manufacturer data access
MFRMgr SHALL return manufacturer data of a requested type through `GetSerializedData` and SHALL accept new data through `SetSerializedData`, resolving the vendor library function at call time.

#### Scenario: Valid request
- **WHEN** a peer requests a supported serialized data type
- **THEN** MFRMgr returns the data and its length from the vendor library

#### Scenario: Vendor library or symbol missing
- **WHEN** the vendor library cannot be loaded or lacks the required function
- **THEN** MFRMgr returns `IARM_RESULT_INVALID_STATE`

### Requirement: Flash and recovery operations
MFRMgr SHALL expose `DeletePDRI`, `ScrubAllBanks`, `MirrorImage`, `SetFSRflag`, `GetFSRflag`, `SetBootloaderPattern`, `SetBlSplashScreen`, `ClearBlSplashScreen`, `GetSecureTime` and `SetSecureTime`, each delegating to the vendor library.

#### Scenario: Operation succeeds
- **WHEN** a peer invokes one of these calls and the vendor function succeeds
- **THEN** MFRMgr returns `IARM_RESULT_SUCCESS`

#### Scenario: Operation unsupported
- **WHEN** the vendor library does not provide the function
- **THEN** MFRMgr returns `IARM_RESULT_INVALID_STATE`

### Requirement: Image write and verify
MFRMgr SHALL perform image write and image validation as one asynchronous operation at a time, report progress by broadcasting `IARM_BUS_MFRMGR_EVENT_STATUS_UPDATE` at the requested interval, and end the operation on a completed or aborted status.

#### Scenario: Concurrent operation rejected
- **WHEN** a write or validate call arrives while another is verifying or flashing
- **THEN** MFRMgr returns `IARM_RESULT_INVALID_STATE` without starting a second operation

#### Scenario: Progress reporting
- **WHEN** an image write is running
- **THEN** MFRMgr broadcasts status-update events carrying the upgrade status, error information and caller callback data

#### Scenario: Operation finishes
- **WHEN** the vendor library reports completed or aborted
- **THEN** MFRMgr broadcasts the final status and allows a new operation to start

### Requirement: Thermal and clock management
When built with temperature and clock support, MFRMgr SHALL expose calls to read the SoC and WiFi temperature with a thermal state (normal, high, critical), get and set high and critical thresholds, list the normal, scaled and minimal CPU frequencies, and get and set the CPU clock.

#### Scenario: Temperature read
- **WHEN** a peer calls `GetTemperature`
- **THEN** MFRMgr returns the thermal state, SoC temperature and WiFi temperature

#### Scenario: Thresholds set
- **WHEN** a peer sets the high and critical thresholds
- **THEN** MFRMgr passes them to the vendor library and logs the change

### Requirement: WiFi credential access
When built with MFR WiFi support, MFRMgr SHALL expose calls to erase all stored WiFi data and to get or set WiFi credentials (SSID, password, security mode).

#### Scenario: Erase WiFi data
- **WHEN** a peer calls the erase call and the vendor function succeeds
- **THEN** MFRMgr returns success

### Requirement: DISKMgr event registration
DISKMgr SHALL register the disk events `HWDISK` and `EXTHDD` on the IARM Bus. It SHALL NOT expose any RPC calls.

#### Scenario: Disk event definitions
- **WHEN** a peer subscribes to a disk event
- **THEN** it receives payloads carrying the event type (ON, OFF or PAIR), status, model, model number, serial number, device path and mount path

### Requirement: DISKMgr graceful shutdown
DISKMgr SHALL stop its main loop when it receives SIGTERM or SIGINT, disconnect from the bus and exit.

#### Scenario: SIGTERM received
- **WHEN** DISKMgr receives SIGTERM
- **THEN** its loop ends after the current heartbeat interval and it disconnects from the IARM Bus

### Requirement: Device update configuration
DeviceUpdateMgr SHALL load its JSON configuration from the first of `/opt/deviceUpdateConfig.json`, `/mnt/nfs/env/deviceUpdateConfig.json`, `/etc/deviceUpdateConfig.json` and `./deviceUpdateConfig.json` that exists, and SHALL NOT run when none exists.

#### Scenario: No configuration file
- **WHEN** none of the configuration paths exist
- **THEN** DeviceUpdateMgr logs that no folders are available to watch and does not start watching

#### Scenario: Missing optional key
- **WHEN** a configuration key is absent
- **THEN** DeviceUpdateMgr logs a warning and uses its default for that key

### Requirement: Update package discovery and announcement
DeviceUpdateMgr SHALL scan each folder named in `deviceFoldersToWatch` under the configured server update path for update packages and SHALL broadcast an `ANNOUNCE` event for each package after the configured announce delay. When `oneAnnouncePerRun` is set, it SHALL announce each package once per run.

#### Scenario: New package found
- **WHEN** a watched folder contains an update package
- **THEN** DeviceUpdateMgr broadcasts `ANNOUNCE` carrying the image path and version

#### Scenario: Periodic recheck
- **WHEN** `recheckForUpdatesMin` is greater than 0
- **THEN** DeviceUpdateMgr rescans the watched folders at that interval

### Requirement: Update acceptance
DeviceUpdateMgr SHALL accept an `AcceptUpdate` call for a device and image path and SHALL return a unique update session ID with the configured interactive download and interactive load flags.

#### Scenario: Update accepted
- **WHEN** a proxy calls `AcceptUpdate`
- **THEN** DeviceUpdateMgr returns a new session ID and records the update as in progress

### Requirement: Download and load coordination
DeviceUpdateMgr SHALL, on `READY_TO_DOWNLOAD`, broadcast `DOWNLOAD_INITIATE`; track `DOWNLOAD_STATUS` percentages per session; at 100% broadcast `LOAD_INITIATE` with delay parameters from configuration; and complete the session on `LOAD_STATUS` end.

#### Scenario: Immediate load
- **WHEN** `loadImageImmediately` is true and a download reaches 100%
- **THEN** `LOAD_INITIATE` carries zero load delay

#### Scenario: Deferred load
- **WHEN** `loadImageImmediately` is false and a download reaches 100%
- **THEN** `LOAD_INITIATE` carries the configured delay parameters, including the earliest hour from `loadBeforeHour`

#### Scenario: Load ends
- **WHEN** a `LOAD_STATUS` end event arrives for a session
- **THEN** DeviceUpdateMgr marks the session complete and removes it

### Requirement: Update error handling
DeviceUpdateMgr SHALL record the error code and message for a session when an `ERROR` event arrives for it, and SHALL NOT expire sessions on its own.

#### Scenario: Proxy reports an error
- **WHEN** an `ERROR` event arrives for an in-progress session
- **THEN** the error code and message are stored on that session

### Requirement: Interface-only manager headers
The `receiver`, `rdmmgr` and `maintenance` headers SHALL define bus names and event or call contracts only, and iarmmgrs SHALL NOT implement those managers.

#### Scenario: Peer consumes the contract
- **WHEN** another component uses the `XRE_native_receiver`, `RDMMgr` or `MaintenanceMGR` bus names
- **THEN** the behavior is provided by that component and not by iarmmgrs


### Requirement: DSMgr event worker lifecycle
DSMgr SHALL start one event worker thread during start-up. The worker SHALL remove queued IARM events in arrival order, pass each to the event processor, and free it. On stop, DSMgr SHALL signal the worker, wait for it to exit, and discard any events still queued.

#### Scenario: Event dequeued
- **WHEN** an event is in the queue and the worker is idle
- **THEN** the worker removes it, processes it outside the bus callback, and frees its data

#### Scenario: Stop with pending events
- **WHEN** DSMgr stops while events are still queued
- **THEN** the worker discards the pending events, frees them, and exits

#### Scenario: Worker creation fails
- **WHEN** the worker thread cannot be created
- **THEN** DSMgr logs an error and reports the failure to its caller

### Requirement: DSMgr resolution worker thread
In the legacy build, DSMgr SHALL run a thread that waits for a signal from an HDMI hot-plug or tune-ready event. On each wake-up it SHALL remove any pending delayed hot-plug handler. It SHALL act only when tune-ready is set. On an HDMI connected event it SHALL apply the video port resolution only if HDCP is authenticated, and then apply the audio mode. On an HDMI disconnected event it SHALL clear the HDCP-authenticated flag.

#### Scenario: Connected and authenticated
- **WHEN** HDMI is connected, tune-ready is set and HDCP is authenticated
- **THEN** the thread applies the video port resolution and then the audio mode

#### Scenario: Connected without HDCP authentication
- **WHEN** HDMI is connected and tune-ready is set but HDCP is not authenticated
- **THEN** the thread applies the audio mode and does not apply the video port resolution

#### Scenario: Tune-ready not set
- **WHEN** the thread is woken before tune-ready is reported
- **THEN** it applies neither resolution nor audio mode

### Requirement: Video port handle lookup
DSMgr SHALL obtain the handle for the HDMI, component, composite (BB) and RF video ports from the device-settings HAL by port type with index 0.

#### Scenario: HDMI handle
- **WHEN** DSMgr checks whether HDMI is connected or applies the HDMI resolution
- **THEN** it requests the handle of the HDMI video port at index 0 from the HAL

### Requirement: Power event queueing and dispatch
DSMgr SHALL handle PowerController power-state callbacks by queuing the current and new state and signalling a dedicated handler thread, and SHALL perform no hardware work in the callback. For each queued pair the handler thread SHALL call the product-traits power-state-change configuration when a product profile is available, and otherwise set the LED state and AV ports directly.

#### Scenario: Callback received
- **WHEN** PowerController reports a power-state change
- **THEN** the callback queues the state pair, signals the handler thread, and returns

#### Scenario: No product profile
- **WHEN** the handler thread dequeues a state pair and no product profile was initialised
- **THEN** DSMgr sets the LED state (unless LED sync at boot is disabled by build) and the AV ports for the new state

### Requirement: Power state initialisation after connection
After PowerController connects, DSMgr SHALL register its power-state callback, read the current power state and the power state before reboot (defaulting to standby if that read fails), and apply the post-reboot configuration through the product profile when one exists. Without a product profile it SHALL set the LED state (unless LED sync at boot is disabled by build) and the AV ports directly.

#### Scenario: Connection established
- **WHEN** the connection retry thread connects to PowerController
- **THEN** DSMgr registers the callback, fetches the power states, applies the configuration and stops retrying

#### Scenario: Connection thread creation
- **WHEN** DSMgr starts the PowerController connection
- **THEN** it runs the retry in a detached thread and logs an error if the thread cannot be created or detached

### Requirement: Power state mapping for SetAvPortState
`SetAvPortState` SHALL map the requested PWRMgr power state (off, standby, on, standby light sleep, standby deep sleep) to the PowerController power state, apply the AV ports only when the state is known, and set the result to 0. A null parameter SHALL be ignored and return success.

#### Scenario: Known state
- **WHEN** a peer calls `SetAvPortState` with the PWRMgr on state
- **THEN** DSMgr applies the AV ports for the PowerController on state and returns success

#### Scenario: Unknown state
- **WHEN** a peer calls `SetAvPortState` with a state outside the five mapped values
- **THEN** DSMgr logs an error, changes no port, and returns success

### Requirement: Product profile selection
At start-up DSMgr SHALL initialise the product profile as `default-tv` when the platform profile is TV, and as `default-stb-eu` for any other profile result. The profile ids `default-stb`, `default-tv`, `default-stb-eu` and `default-tv-eu` SHALL be the only ones accepted by the product-traits initialiser, and the selected profile SHALL be held as a single shared instance.

#### Scenario: TV platform
- **WHEN** the platform profile is TV
- **THEN** the `default-tv` controller is created and used for power-state changes

#### Scenario: Unsupported profile id
- **WHEN** the initialiser is called with an id that is not one of the four supported ids
- **THEN** it returns false and creates no controller

### Requirement: Product traits defaults
The product-traits base SHALL start with safe defaults: multi-colour LED support off, silent reboot support on, preferred power mode on reboot set to the last known state, and LED colours 0. For an STB the LED SHALL default to off in standby and on in the ON state. For a TV the LED SHALL default to on in both. The TV-EU and STB-EU variants SHALL set the preferred power mode on reboot to light sleep.

#### Scenario: STB defaults
- **WHEN** a controller is created for an STB device type
- **THEN** its LED is enabled in the ON state and disabled in standby

#### Scenario: EU variant created
- **WHEN** a `default-tv-eu` or `default-stb-eu` controller is created
- **THEN** its preferred power mode on reboot is light sleep

### Requirement: Power state change configuration per profile
On a power-state change, the TV profiles (`default-tv`, `default-tv-eu`) SHALL set the bootloader pattern to normal in the ON state and to silent-LED-on otherwise, and then synchronise the display ports. The STB profiles SHALL synchronise the power LED and then the display ports. The `default-tv` profile SHALL also mark the first power transition as complete, which cancels reboot-reason polling.

#### Scenario: TV leaves ON
- **WHEN** a TV profile receives a change to a standby state
- **THEN** it sets the silent-LED-on bootloader pattern and synchronises the display ports

#### Scenario: STB power change
- **WHEN** an STB profile receives any power-state change
- **THEN** it synchronises the power LED and then the display ports

### Requirement: Reboot configuration hooks
For every profile the pre-reboot configuration SHALL do nothing and return true. For the pre-maintenance-reboot configuration, the TV-EU and STB-EU profiles SHALL set the silent bootloader pattern when the current state is not ON. The `default-tv` profile SHALL set the silent-LED-on pattern in the same case. The `default-stb` profile SHALL do nothing.

#### Scenario: EU maintenance reboot from standby
- **WHEN** a maintenance reboot starts while an EU profile is in a standby state
- **THEN** the silent bootloader pattern is set

#### Scenario: Maintenance reboot from ON
- **WHEN** a maintenance reboot starts while the device is ON
- **THEN** no bootloader pattern is set

### Requirement: TV post-reboot configuration
For the TV profiles (`default-tv`, `default-tv-eu`) the post-reboot configuration SHALL keep the display ports on when the last known power state was ON and the target state is standby, and SHALL otherwise synchronise the display ports to the target state. It SHALL then set the bootloader pattern fault-tolerantly to silent-LED-on for the three standby states and to normal for the ON state.

#### Scenario: Reboot from ON into standby
- **WHEN** a TV profile boots with last known state ON and target state standby
- **THEN** the display ports stay on and the silent-LED-on bootloader pattern is set

#### Scenario: Reboot into ON
- **WHEN** a TV profile boots with target state ON
- **THEN** the display ports are on and the normal bootloader pattern is set

### Requirement: TV post-reboot LED and power state
The `default-tv` profile SHALL synchronise the power LED after a reboot, while `default-tv-eu` SHALL leave the LED unchanged to keep the boot pattern. Both TV profiles SHALL prefer the standby state after a reboot.

#### Scenario: TV-EU LED
- **WHEN** the `default-tv-eu` profile applies its post-reboot configuration
- **THEN** it does not change the LED

#### Scenario: Preferred state
- **WHEN** a TV profile is asked for its preferred post-reboot power state
- **THEN** it returns standby

### Requirement: STB post-reboot configuration
The `default-stb` profile SHALL synchronise the power LED and the display ports with the target power state after a reboot.

#### Scenario: STB boots into standby
- **WHEN** the `default-stb` profile boots with target state standby
- **THEN** its LED and display ports are set to match the standby state

### Requirement: Reboot type detection helpers
The product-traits module SHALL provide a reboot-type check that reports unavailable until the flag file `/tmp/Update_rebootInfo_invoked` exists, reports a hard reboot when `/opt/secure/reboot/previousreboot.info` contains the reason `POWER_ON_RESET`, and reports a soft reboot otherwise. It SHALL also provide a check for the flag file `/opt/force_display_on_after_reboot`.

#### Scenario: Information not yet available
- **WHEN** the flag file does not exist
- **THEN** the reboot type is reported as unavailable

#### Scenario: Hard reboot detected
- **WHEN** the flag file exists and the reboot information contains `"reason":"POWER_ON_RESET"`
- **THEN** the reboot type is hard

#### Scenario: Force display flag
- **WHEN** `/opt/force_display_on_after_reboot` exists
- **THEN** the force-display check returns true

### Requirement: Reboot type retry and display synchronisation
The product-traits module SHALL provide a retry callback that repeats every 2 seconds for up to 2 minutes while the reboot type is unavailable and then applies the display configuration for the detected type once. The display configuration for a detected reboot type SHALL apply only before the first power transition, using standby for a hard reboot and ON otherwise.

#### Scenario: Retry limit reached
- **WHEN** the reboot type is still unavailable after 2 minutes
- **THEN** polling stops without changing the display ports

#### Scenario: Hard reboot before first transition
- **WHEN** a TV profile receives a hard reboot type before its first power transition
- **THEN** it synchronises the display ports to standby

#### Scenario: After first transition
- **WHEN** a reboot type arrives after the first power transition
- **THEN** the display ports are left unchanged

### Requirement: Fixed-size string validation
MFRMgr and DSMgr SHALL reject IARM calls whose fixed-size string fields are not NUL-terminated within their buffers, returning `IARM_RESULT_INVALID_PARAM`. The checked fields SHALL include the write-image, validate-image and mirror-image names, paths, caller module name and callback data, the WiFi SSID and password, the splash-screen image path, and the port name of the standby video calls.

#### Scenario: Unterminated image name
- **WHEN** a peer calls a write or validate image call with a name that has no terminating NUL in its buffer
- **THEN** MFRMgr returns `IARM_RESULT_INVALID_PARAM` and starts no operation

#### Scenario: Unterminated standby port name
- **WHEN** a peer calls `SetStandbyVideoState` or `GetStandbyVideoState` with an unterminated port field
- **THEN** DSMgr rejects the call

### Requirement: Legacy common MFR server
The legacy MFR sources under `mfr/common` SHALL provide `mfrMgrMain` and a server that starts with `MFRLib_Start`, initialises the MFR library, registers the bus name `MFRLib` and the `init` call, and on `init` registers the calls for shutdown, serialized data, write image, image write progress, PDRI deletion, bank scrubbing, reboot, cable card type, host firmware info, boot image name, path configuration and DFAST2 data, plus the status-update event.

#### Scenario: Start with vendor library
- **WHEN** `MFRLib_Start` runs and the vendor `mfr_init` is found and succeeds
- **THEN** the server initialises the IARM Bus, connects, and registers the `init` call

#### Scenario: Server init
- **WHEN** the `init` call runs for the first time
- **THEN** the server registers the remaining calls and the status-update event, initialises the crypto library from the serial-number data it reads, and marks itself initialised

#### Scenario: Process lifecycle
- **WHEN** `mfrMgrMain` starts
- **THEN** it initialises the logger, runs `MFRLib_Start`, signals systemd readiness when enabled, and runs `MFRLib_Loop` and `MFRLib_Stop` in turn

### Requirement: Legacy common MFR call handling
Each legacy MFR server call SHALL resolve its vendor function at call time with `dlopen` and `dlsym` and SHALL release the library handle after each lookup. A call SHALL return `IARM_RESULT_INVALID_STATE` when the vendor library or function is unavailable, and the init, reboot, image-write-progress set and serialized-data get calls SHALL also return it while an image write is in progress.

#### Scenario: Vendor function missing
- **WHEN** a registered call runs and its vendor function cannot be resolved
- **THEN** the call returns `IARM_RESULT_INVALID_STATE`

#### Scenario: Call during image write
- **WHEN** init, reboot, image-write-progress set or serialized-data get arrives while a write is in progress
- **THEN** the server returns `IARM_RESULT_INVALID_STATE`

### Requirement: Legacy MFR serialized data and crypto
In the legacy MFR server, `GetSerializedData` SHALL accept only an empty crypto name or the fixed name `mfrCrypto_Encrypt`, SHALL resolve the encrypt function from `libmfrcrypto.so` using a fixed symbol name, and SHALL copy at most the size of the output buffer. `SetSerializedData` SHALL bound its input length by the buffer size. The crypto library SHALL encrypt data with AES in CBC mode using a key derived from the device serial number, and SHALL pad input to the AES block size.

#### Scenario: Unsupported crypto name
- **WHEN** a caller passes a crypto name other than empty or `mfrCrypto_Encrypt`
- **THEN** the server returns `IARM_RESULT_INVALID_PARAM` without resolving any symbol

#### Scenario: Oversized data
- **WHEN** the vendor data is longer than the output buffer
- **THEN** only the buffer size is copied and returned as the length

#### Scenario: Crypto init without serial number
- **WHEN** the crypto library is initialised with a null or empty serial number
- **THEN** it returns an invalid-parameter error

### Requirement: Legacy MFR image write handling
In the legacy MFR server, `WriteImage` SHALL accept one write at a time, validate that the image name and path are NUL-terminated, start the vendor write with the requested interval, and wait until the vendor reports completed or aborted. It SHALL return success only for completed, and `IARM_RESULT_IPCCORE_FAIL` for aborted. `GetImageWriteProgress` and `SetImageWriteProgress` SHALL validate the image name field.

#### Scenario: Write completes
- **WHEN** the vendor reports completed for an accepted write
- **THEN** the call returns success and a new write is allowed

#### Scenario: Write aborted
- **WHEN** the vendor reports aborted
- **THEN** the call returns `IARM_RESULT_IPCCORE_FAIL` and a new write is allowed

#### Scenario: Second write while active
- **WHEN** a write call arrives while another write is in progress
- **THEN** the server returns `IARM_RESULT_INVALID_STATE`

### Requirement: Legacy MFR client
The legacy MFR client SHALL implement the `mfr*` API by forwarding each call to the `MFRLib` bus name with the matching parameter structure. It SHALL return `mfrERR_NONE` when the call succeeds and `mfrERR_GENERAL` when the call fails or a string cannot be copied into the parameter. For `mfrWriteImage` it SHALL remember the caller's notify callback after a successful call and invoke it for each `IARM_BUS_MFRMGR_EVENT_STATUS_UPDATE` event from `MFRLib`.

#### Scenario: Call succeeds
- **WHEN** a client function is called and the RPC returns success
- **THEN** it returns `mfrERR_NONE`

#### Scenario: String too long
- **WHEN** a name or path does not fit into the parameter structure
- **THEN** the client returns `mfrERR_GENERAL` without making the call

#### Scenario: Progress notification
- **WHEN** a status-update event arrives from `MFRLib` after a successful write call
- **THEN** the stored callback is invoked with the reported status and callback data

### Requirement: Device update JSON configuration parsing
DeviceUpdateMgr SHALL parse its configuration JSON into a map of key to value, where a value is a string, a boolean or a list of values. A JSON number SHALL be stored as a string. A string equal to `true` or `false` SHALL be stored as a boolean. A null SHALL create an empty value, and nested arrays SHALL be preserved.

#### Scenario: String array
- **WHEN** the configuration contains an array of strings such as `deviceFoldersToWatch`
- **THEN** the parser returns a list value holding each string in order

#### Scenario: Boolean text
- **WHEN** a value is the string `"true"`
- **THEN** it is stored as the boolean true

#### Scenario: Number value
- **WHEN** a value is a JSON number
- **THEN** it is stored as its text

### Requirement: Update package metadata extraction
For each `.tgz` or `.tar.gz` file in a watched folder, DeviceUpdateMgr SHALL remove and recreate its temporary folder, extract the archive into it, and list the extracted entries. For each `.xml` entry it SHALL read at most 10 MB and extract the text of the tags `image:softwareVersion`, `image:type` and `image:productName`. The package SHALL be announced only when the software version tag is present.

#### Scenario: Valid package
- **WHEN** an archive contains an XML file with an `image:softwareVersion` tag
- **THEN** DeviceUpdateMgr broadcasts `ANNOUNCE` with the archive path, version, image type and product name

#### Scenario: Oversized or empty metadata
- **WHEN** the XML file is empty or larger than 10 MB
- **THEN** the package is not announced

#### Scenario: Extraction fails
- **WHEN** creating the temporary folder or extracting the archive fails
- **THEN** DeviceUpdateMgr logs the failure and skips that package

### Requirement: Update session map protection
DeviceUpdateMgr SHALL access its in-progress update sessions only while holding the session map lock. Lookups SHALL return no session for an unknown ID.

#### Scenario: Unknown session
- **WHEN** an event refers to a session ID that is not in the map
- **THEN** the handler receives no session and makes no change

### Requirement: Device update helper utilities
DeviceUpdateMgr SHALL provide a file-exists check, a folder-exists check and a directory listing that returns the entry names of a folder, and SHALL return an empty list when the folder cannot be opened.

#### Scenario: Folder cannot be opened
- **WHEN** the directory listing is requested for a folder that does not exist
- **THEN** an empty list is returned

### Requirement: Service hardening
Each manager's systemd unit (`sysmgr`, `dsmgr`, `mfrmgr`, `diskmgr`, `deviceupdatemgr`) SHALL set `NoNewPrivileges=true`, `ProtectSystem=full`, `ProtectHome=true`, `RestrictSUIDSGID=true` and `LockPersonality=true`.

#### Scenario: Unit file checked
- **WHEN** a unit file in `conf/` is inspected
- **THEN** it contains all five settings

## Architecture / Design

- Common lifecycle per manager: `<Name>_Start`, `<Name>_Loop`, `<Name>_Stop`, driven from a `main()` in each manager directory.
- DSMgr has two builds: a plugin-owned build that performs no hardware control and a legacy build that drives video, audio and LED hardware from IARM events and PowerController state.
- MFRMgr and DSMgr delegate hardware work to vendor libraries resolved at call time.
- DSMgr reports HDCP state to SysMgr as system-state events; DSMgr sets bootloader patterns through MFRMgr.
- Each manager is an independent process with its own bus identity, so one manager can restart without restarting the others.
- DSMgr uses a GLib main loop, a resolution thread, an event worker thread and a power event handler thread; event callbacks only queue work and signal a thread.
- SysMgr holds the system-state structure in memory under a mutex; DSMgr keeps HDMI connection, HDCP and tune-ready state in module-level variables.

```mermaid
flowchart LR
    subgraph Peers["Peer processes"]
        APPS["Middleware and apps"]
        PWR["WPEFramework PowerController"]
    end
    BUS(("IARM Bus daemon"))
    subgraph IARMMGRS["iarmmgrs daemons"]
        SYS["SysMgr (SYSMgr)"]
        DSM["DSMgr (DSMgr)"]
        MFR["MFRMgr (MFRLib)"]
        DISK["DISKMgr (DISKMgr)"]
        DU["DeviceUpdateMgr (DeviceUpdateManager)"]
    end
    subgraph Vendor["Vendor layer"]
        DSHAL["Device Settings HAL"]
        MFRLIB["MFR library (dlopen)"]
    end
    APPS <-->|RPC and events| BUS
    SYS <--> BUS
    DSM <--> BUS
    MFR <--> BUS
    DISK <--> BUS
    DU <--> BUS
    PWR -->|power state callbacks| DSM
    DSM -->|DS APIs| DSHAL
    DSM -->|set bootloader pattern| MFR
    DSM -->|system-state events| SYS
    MFR -->|dlsym| MFRLIB
```

### Component to code mapping

| Component | Role | Code |
|---|---|---|
| SysMgr | System-state store, HDCP profile, key-code logging preference | `sysmgr/` |
| DSMgr core | Event queue, resolution selection, audio mode, EDID handling | `dsmgr/dsMgr.c`, `dsmgr/dsMgrMain.c` |
| DSMgr power listener | PowerController connection, AV port and LED state, standby video RPC | `dsmgr/dsMgrPwrEventListener.c` |
| DSMgr product traits | TV and STB (EU and non-EU) LED, display and bootloader behaviour | `dsmgr/dsMgrProductTraitsHandler.cpp` |
| Profile detection | TV or STB profile from `/etc/device.properties` | `utils/rdkProfile.c` |
| MFRMgr | Manufacturer library bridge (autotools build) | `mfr/mfrMgr.c`, `mfr/mfrMgrMain.c` |
| Legacy common MFR | Server, client and crypto library, built by its own Makefiles | `mfr/common/` |
| DISKMgr | Disk event registration and shutdown handling | `disk/` |
| DeviceUpdateMgr | Package discovery, announcement and update session tracking | `deviceUpdateMgr/` |
| Interface-only managers | Bus names and contracts for receiver, RDM and maintenance | `receiver/include`, `rdmmgr/include`, `maintenance/include` |

## External Interfaces

- Bus names: `SYSMgr`, `DSMgr`, `MFRLib`, `DISKMgr`, `DeviceUpdateManager`; contract-only names `XRE_native_receiver`, `RDMMgr`, `MaintenanceMGR`.
- SysMgr: calls `GetSystemStates`, `SetHDCPProfile`, `GetHDCPProfile`, `SetKeyCodeLoggingPref`, `GetKeyCodeLoggingPref`; events `IARM_BUS_SYSMGR_EVENT_SYSTEMSTATE`, `IARM_BUS_SYSMGR_EVENT_HDCP_PROFILE_UPDATE`, `IARM_BUS_SYSMGR_EVENT_KEYCODE_LOGGING_CHANGED`.
- DSMgr: calls `SetStandbyVideoState`, `GetStandbyVideoState`, `SetAvPortState`, `SetLEDStatus`, `SetRebootConfig`; events `HDMI_HOTPLUG`, `HDCP_STATUS`.
- MFRMgr: calls listed in the flash, serialized data, thermal and WiFi requirements; event `IARM_BUS_MFRMGR_EVENT_STATUS_UPDATE`.
- DISKMgr: events `HWDISK`, `EXTHDD`; no RPC calls.
- DeviceUpdateMgr: call `AcceptUpdate`; events `ANNOUNCE`, `READY_TO_DOWNLOAD`, `DOWNLOAD_INITIATE`, `DOWNLOAD_STATUS`, `LOAD_INITIATE`, `LOAD_STATUS`, `ERROR`.
- Files: `/opt/.hdcp_profile_1`, `/etc/device.properties`, `/tmp/dsmgr.ready`, `deviceUpdateConfig.json` search paths.

### Interface details

| Manager | Interface | Direction | Payload type (header) |
|---|---|---|---|
| SysMgr | `GetSystemStates` | call, out | `IARM_Bus_SYSMgr_GetSystemStates_Param_t` (`sysmgr/include/sysMgr.h`) |
| SysMgr | `SetHDCPProfile`, `GetHDCPProfile` | call, in and out | `IARM_BUS_SYSMGR_HDCPProfileInfo_Param_t` |
| SysMgr | `SetKeyCodeLoggingPref`, `GetKeyCodeLoggingPref` | call, in and out | `IARM_BUS_SYSMGR_KEYCodeLoggingInfo_Param_t` |
| SysMgr | `IARM_BUS_SYSMGR_EVENT_SYSTEMSTATE` and the other SysMgr events | event, in and out | `IARM_Bus_SYSMgr_EventData_t`, state ids in `IARM_Bus_SYSMgr_SystemState_t` |
| SysMgr | `IARM_BUS_SYSMGR_EVENT_XUPNP_DATA_REQUEST`, `IMAGE_DNLD`, `EISS_FILTER_STATUS`, `USB_MOUNT_CHANGED`, `DEVICE_UPDATE_RECEIVED` | event | `IARM_Bus_SYSMgr_EventData_t` |
| DSMgr | `SetStandbyVideoState`, `GetStandbyVideoState` | call | per-port standby parameter with a fixed-size port name field |
| DSMgr | `SetAvPortState` | call, in | `dsMgrAVPortStateParam_t` (`avPortPowerState`, `result`) |
| DSMgr | `SetLEDStatus`, `SetRebootConfig` | call, in | parameters declared in `dsmgr/dsMgrInternal.h` |
| MFRMgr | serialized data get and set | call | `IARM_Bus_MFRLib_GetSerializedData_Param_t`, `IARM_Bus_MFRLib_SetSerializedData_Param_t` |
| MFRMgr | write, validate and mirror image | call, event | `IARM_Bus_MFRLib_WriteImage_Param_t`, status update event data |
| MFRMgr | temperature and CPU clock | call | `IARM_Bus_MFRLib_ThermalSoCTemp_Param_t`, `IARM_Bus_MFRLib_ThermalSoCFreq_Param_t` |
| MFRMgr | WiFi erase and credentials | call | `IARM_BUS_MFRLIB_API_WIFI_Credentials_Param_t` |
| MFRMgr | bootloader pattern and splash screen | call | `IARM_Bus_MFRLib_SetBLPattern_Param_t`, `IARM_Bus_MFRLib_SetBLSplashScreen_Param_t` |
| MFRMgr | FSR flag | call | `IARM_Bus_MFRLib_FsrFlag_Param_t` (bool) |
| DISKMgr | `HWDISK`, `EXTHDD` | event | `IARM_BUS_DISKMgr_EventData_t` (event ids in `IARM_Bus_DISKMgr_EventId_t`) |
| DeviceUpdateMgr | `AcceptUpdate` | call | `IARM_Bus_DeviceUpdate_AcceptUpdate_Param_t` |
| DeviceUpdateMgr | `ANNOUNCE` | event, out | `IARM_Bus_DeviceUpdate_Announce_t` |
| DeviceUpdateMgr | `READY_TO_DOWNLOAD` | event, in | `IARM_Bus_DeviceUpdate_ReadyToDownload_t` |
| DeviceUpdateMgr | `DOWNLOAD_INITIATE`, `DOWNLOAD_STATUS` | event | `IARM_Bus_DeviceUpdate_DownloadInitiate_t`, `IARM_Bus_DeviceUpdate_DownloadStatus_t` |
| DeviceUpdateMgr | `LOAD_INITIATE`, `LOAD_STATUS` | event | `IARM_Bus_DeviceUpdate_LoadInitiate_t`, `IARM_Bus_DeviceUpdate_LoadStatus_t` |
| DeviceUpdateMgr | `ERROR` | event, in | `IARM_Bus_Device_Update_Error_t` |
| Legacy MFR server | init, shutdown, reboot, cable card type, host firmware info, boot image name, path configuration, DFAST2 data, image write progress | call | declared in `mfr/common/include/mfrMgr.h` |
| Result codes | all calls | return | `IARM_RESULT_SUCCESS`, `IARM_RESULT_INVALID_STATE`, `IARM_RESULT_INVALID_PARAM`, `IARM_RESULT_IPCCORE_FAIL` |

- Each call and event name is a string constant in the header listed above, and the payload structures are defined in the same header; this spec does not duplicate field layouts.
- Configuration inputs: `/etc/device.properties` (profile, region), `/opt/ddcDelay` (DDC retry count), `deviceUpdateConfig.json` (watched folders, delays, temporary path), `/etc/debug.ini` overridden by `/opt/debug.ini`.
- Build-time switches that change the interface: `MFR_TEMP_CLOCK_READ` (thermal and clock calls), `ENABLE_MFR_WIFI` (WiFi calls), `ENABLE_SD_NOTIFY` (systemd readiness), `ENABLE_EU_RESOLUTION` (EU fallback list), the DeviceSettings plugin build (DSMgr without calls).

## Performance

No latency or throughput targets are defined. The following timing and size limits are fixed in code and covered by the requirements:

| Limit | Value | Where |
|---|---|---|
| Heartbeat log interval | 300 s | SysMgr, DISKMgr, MFRMgr |
| HDMI disconnect delay before component resolution | 5 s | DSMgr |
| PowerController connect retry | about 300 ms | DSMgr power listener |
| Bootloader pattern retry | every 5 s, up to 60 s | DSMgr via MFRMgr |
| DSMgr event queue | 256 events, then drop | DSMgr |
| Reboot-type check retry | every 2 s, up to 2 min | DSMgr product traits |
| DDC retry iterations | 5 by default, configurable in `/opt/ddcDelay` | DSMgr |
| Update metadata size | at most 10 MB per XML file | DeviceUpdateMgr |
| Concurrent image operations | 1 | MFRMgr |

- Resource validation: the L1 tests run under valgrind with leak checking and descriptor tracking in CI (`.github/workflows/L1-tests.yml`).
- No benchmark or timing test exists for these limits.

## Security

### Controls

| Control | Where | Requirement |
|---|---|---|
| NUL-termination checks on fixed-size string fields | `mfr/mfrMgr.c`, `mfr/common/rpc/srv/mfrSrv.c`, `dsmgr/dsMgrPwrEventListener.c` | Fixed-size string validation |
| Fixed crypto symbol names, never caller supplied | `mfr/common/rpc/srv/mfrSrv.c` | Legacy MFR serialized data and crypto |
| Buffer length bounds on serialized data | `mfr/common/rpc/srv/mfrSrv.c` | Legacy MFR serialized data and crypto |
| Bounded string copies with the safec functions | MFR client and server, device update | Covered Code files |
| Metadata size limit of 10 MB | `deviceUpdateMgr/deviceUpdateMgrMain.cpp` | Update package metadata extraction |
| systemd sandboxing of every manager | `conf/*.service` | Service hardening |
| Profile file read with path validation and bounds checks (see the header comment) | `utils/rdkProfile.c` | Product profile handling |

### Threat model

| Threat | Asset | Mitigation |
|---|---|---|
| A peer sends an unterminated string in an IARM call | Manager memory | NUL-termination checks reject the call |
| A peer selects an arbitrary library symbol through the crypto name | Vendor and crypto libraries | Only the fixed name `mfrCrypto_Encrypt` is accepted |
| A peer sends oversized serialized data | Manager memory | Length bounded by the buffer size |
| A compromised manager gains privileges | Host | `NoNewPrivileges`, `RestrictSUIDSGID`, `ProtectSystem`, `ProtectHome`, `LockPersonality` |
| A malformed or oversized update package or metadata file | DeviceUpdateMgr | 10 MB limit, version tag required before announcing |
| Concurrent image writes corrupting flash | Flash banks | One write or verify at a time |

### Residual risks

- `processDeviceFile` builds shell commands (`rm -rf`, `mkdir`, `tar`) from the package path and temporary path and runs them with `system()`.
- `mfr/common/cryptolib/mfrCrypto.c` contains fixed key material used to derive the AES key.
- See Open Queries for follow-up.

### Validation

- `unit_tests/L1Tests/security/test_mfr_security_guards.sh` checks the MFR guards.
- `unit_tests/L1Tests/security/test_standby_port_guard.sh` checks the two standby video handlers.
- `unit_tests/L1Tests/security/test_service_hardening.sh` checks the five unit files.
- All three are listed in `TESTS` of `unit_tests/L1Tests/Makefile.am`.

## Versioning & Compatibility

- Release scheme: dotted `major.minor.patch` tags (for example `1.2.3`, `1.2.4`), with `CHANGELOG.md` generated by `auto-changelog`.
- Contract: bus names, call names, event names and payload structures in the public headers (`sysmgr/include/sysMgr.h`, `mfr/include/mfrMgr.h`, `disk/include/diskMgr.h`, `deviceUpdateMgr/include/deviceUpdateMgr.h`) are what peers compile against.
- Build variants: the compile flags under External Interfaces select which calls exist; DSMgr has a plugin build and a legacy build.
- Vendor compatibility: MFRMgr resolves vendor functions at call time and returns `IARM_RESULT_INVALID_STATE` when a function is missing, so a vendor library may omit optional functions.
- Configuration compatibility: a missing key in `deviceUpdateConfig.json` falls back to a default with a warning; the HDCP profile is stored as the presence of `/opt/.hdcp_profile_1`.
- Migration: no migration or upgrade procedure is defined; see Open Queries.

## Conformance Testing & Validation

- Scenarios in the requirements above define the validation criteria.
- Test and tooling code in the repository: `unit_tests/` (L1 tests and mocks), `test/`, `mfr/test_mfr/`, `mfr/common/test_mfr_client/`, `stubs/`.

### L1 tests

| Test directory | Tests | Requirement groups |
|---|---|---|
| `unit_tests/L1Tests/sysmgr` | 66 | Common manager lifecycle, system state, HDCP profile, key code logging |
| `unit_tests/L1Tests/dsmgr` | 140 | DSMgr start and stop, event handling, resolution selection, power state and standby video |
| `unit_tests/L1Tests/mfr` | 84 | MFRMgr requirements, input validation |
| `unit_tests/L1Tests/disk` | 9 | DISKMgr requirements |
| `unit_tests/L1Tests/deviceUpdateMgr` | 61 | DeviceUpdateMgr configuration, discovery, acceptance, event handling and metadata extraction |
| `unit_tests/L1Tests/utils` | 15 | Product profile handling (`rdkProfile`) |
| `unit_tests/L1Tests/security` | 3 shell tests | Fixed-size string validation, Service hardening, Legacy MFR crypto guards |

### Running the tests

1. Run `autoreconf -if`.
2. Run `./configure --enable-l1tests TESTFRAMEWORK_DIR=<path to entservices-testframework>`.
3. Run `make -C unit_tests/L1Tests`.
4. In `unit_tests/L1Tests`, run `./run_L1Tests` and the three scripts under `security/`.
5. An exit code of 0 for each means the tests passed.
6. For coverage, build with `-fprofile-arcs -ftest-coverage` and `LDFLAGS=--coverage`, then run `lcov` and `genhtml`.

### Results tracking

- `.github/workflows/L1-tests.yml` runs on pushes and pull requests to `develop` and `main`. It builds, runs the tests with and without valgrind, generates an lcov report, and uploads the JSON results, the valgrind log and the coverage report as artifacts.

## Covered Code

- sysmgr/sysMgr.c:
    - SYSMgr_Start
    - SYSMgr_Loop
    - SYSMgr_Stop
    - _GetSystemStates
    - _sysEventHandler
    - GetSerialNumber
    - CheckHdcpProfile
    - _SetHDCPProfile
    - _GetHDCPProfile
    - getKeyCodeLoggingPref
    - setKeyCodeLoggingPref
    - _GetKeyCodeLoggingPref
    - _SetKeyCodeLoggingPref
- sysmgr/sysMgrMain.c:
    - main
    - logCallback
- sysmgr/include/sysMgr.h
- dsmgr/dsMgr.c:
    - DSMgr_Start
    - DSMgr_Loop
    - DSMgr_Stop
    - _EventHandler
    - _ProcessEvent
    - startEventWorker
    - stopEventWorker
    - _SysModeChange
    - _SetVideoPortResolution
    - _SetResolution
    - _SetResolutionHandler
    - getFallBackResolution
    - isResolutionSupported
    - parseResolution
    - isEUPlatform
    - setupPlatformConfig
    - getSecondaryResolution
    - isHDMIConnected
    - setBGColor
    - _setAudioMode
    - _setEASAudioMode
    - heartbeatMsg
    - dumpHdmiEdidInfo
    - dumpEdidOnChecksumDiff
    - getVideoPortHandle
    - freeEventItem
    - _EventWorkerThreadFunc
    - _DSMgrResnThreadFunc
- dsmgr/dsMgrMain.c:
    - main
    - logCallback
    - dslogCallback
- dsmgr/dsMgrPwrEventListener.c:
    - initPwrEventListner
    - dsMgrPwrCtrlEstablishConnection
    - dsMgrPwrControllerFetchNinitStateValues
    - _PwrEventHandler
    - dsMgrHandlePwrEventData
    - dsMgrInitPwrControllerEvt
    - dsMgrDeinitPwrControllerEvt
    - _SetAVPortsPowerState
    - configureVideoPort
    - configureAudioPort
    - get_video_port_standby_setting
    - _SetStandbyVideoState
    - _GetStandbyVideoState
    - _SetAvPortState
    - _SetLEDStatus
    - _SetLEDState
    - _SetRebootConfig
    - dsMgrPwrRetryEstablishConnThread
    - dsMgrPwrMgrToPowerControllerPowerState
    - dsMgrPwrEventHandlingThreadFunc
- dsmgr/dsMgrProductTraitsHandler.cpp:
    - ux_controller::set_bootloader_pattern
    - ux_controller::_set_bootloader_pattern
    - ux_controller::_set_bootloader_pattern_async
    - ux_controller::set_bootloader_pattern_fault_tolerant
    - ux_controller::initialize_safe_defaults
    - ux_controller::sync_power_led_with_power_state
    - ux_controller::sync_display_ports_with_power_state
    - ux_controller::initialize_ux_controller
    - ux_controller_tv_eu::applyPowerStateChangeConfig
    - ux_controller_tv_eu::applyPostRebootConfig
    - ux_controller_tv_eu::getPreferredPostRebootPowerState
    - ux_controller_stb_eu::applyPowerStateChangeConfig
    - ux_controller_stb_eu::applyPostRebootConfig
    - ux_controller_stb_eu::getPreferredPostRebootPowerState
    - ux_controller_tv::applyPowerStateChangeConfig
    - ux_controller_tv::applyPostRebootConfig
    - ux_controller_tv::getPreferredPostRebootPowerState
    - ux_controller_tv::sync_display_ports_with_reboot_reason
    - ux_controller_stb::applyPowerStateChangeConfig
    - ux_controller_stb::applyPostRebootConfig
    - ux_controller_stb::getPreferredPostRebootPowerState
    - getRebootType
    - reboot_reason_cb
    - doForceDisplayOnPostReboot
    - ux_controller::ux_controller
    - ux_controller::get_instance
    - ux_controller_tv_eu::ux_controller_tv_eu
    - ux_controller_tv_eu::applyPreRebootConfig
    - ux_controller_tv_eu::applyPreMaintenanceRebootConfig
    - ux_controller_stb_eu::ux_controller_stb_eu
    - ux_controller_stb_eu::applyPreRebootConfig
    - ux_controller_stb_eu::applyPreMaintenanceRebootConfig
    - ux_controller_tv::ux_controller_tv
    - ux_controller_tv::applyPreRebootConfig
    - ux_controller_tv::applyPreMaintenanceRebootConfig
    - ux_controller_stb::ux_controller_stb
    - ux_controller_stb::applyPreRebootConfig
    - ux_controller_stb::applyPreMaintenanceRebootConfig
- dsmgr/dsMgrProductTraitsHandler.h
- dsmgr/dsMgrPwrEventListener.h
- utils/rdkProfile.c:
    - searchRdkProfile
- mfr/mfrMgr.c:
    - MFRLib_Start
    - MFRLib_Loop
    - MFRLib_Stop
    - getSerializedData_
    - setSerializedData_
    - deletePDRI_
    - scrubAllBanks_
    - mirrorImage
    - setFSRflag_
    - getFSRflag_
    - setBootloaderPattern_
    - mfrSetBlSplashScreen_
    - mfrClearBlSplashScreen_
    - getSecureTime_
    - setSecureTime_
    - writeImage_
    - verifyImage_
    - writeImageCb
    - beginMfrOperation
    - endMfrOperation
    - isValidWriteImageParam
    - getTemperature_
    - setTemperatureThresholds_
    - getTemperatureThresholds_
    - searchCPUClockSpeeds_
    - setCPUClockSpeed_
    - getCPUClockSpeed_
    - mfrWifiEraseAllData_
    - mfrWifiCredentials_
    - setConfigData_
    - getConfigData_
    - isTerminatedString
- mfr/mfrMgrMain.c:
    - main
    - logCallback
- mfr/include/mfrMgr.h
- disk/diskMgr.c:
    - DISKMgr_Start
    - DISKMgr_Loop
    - DISKMgr_Stop
    - signal_handler
- disk/diskMgrMain.c:
    - main
    - logCallback
- disk/include/diskMgr.h
- deviceUpdateMgr/deviceUpdateMgrMain.cpp:
    - main
    - deviceUpdateStart
    - deviceUpdateRun
    - deviceUpdateStop
    - loadConfig
    - processDeviceFolder
    - processDeviceFile
    - getEventData
    - AcceptUpdate
    - _deviceUpdateEventHandler
    - sendDownLoadInit
    - sendLoadInit
    - logCallback
    - getXMLTagText
    - getUpdateInProgress
    - withUpdateInProgress
- deviceUpdateMgr/jsonParser.cpp:
    - JSONParser::parse
    - parse_null
    - parse_boolean
    - parse_number
    - parse_string
    - parse_map_key
    - parse_start_map
    - parse_end_map
    - parse_start_array
    - parse_end_array
    - JSONParser::JSONParser
    - JSONParser::~JSONParser
- deviceUpdateMgr/utils.cpp:
    - _fileExists
    - _folderExists
    - getdir
- deviceUpdateMgr/include/deviceUpdateMgr.h
- receiver/include/receiverMgr.h
- rdmmgr/include/rdmMgr.h
- maintenance/include/maintenanceMGR.h
- conf/sysmgr.service
- conf/dsmgr.service
- conf/mfrmgr.service
- conf/diskmgr.service
- conf/deviceupdatemgr.service
- mfr/common/cryptolib/mfrCrypto.c:
    - mfr_create_key
    - mfrCrypto_init
    - mfrCrypto_term
    - mfrCrypto_Encrypt
    - mfrCrypto_Decrypt
- mfr/common/mfrMgr.c:
    - MFRLib_Start
    - MFRLib_Stop
    - MFRLib_Loop
- mfr/common/mfrMgrMain.c:
    - logCallback
    - main
- mfr/common/rpc/cli/mfrCli.c:
    - _eventHandler
    - mfr_init
    - mfr_shutdown
    - mfrGetSerializedData
    - mfrSetSerializedData
    - mfrWriteImage
    - mfrSetImageWriteProgress
    - mfrGetImageWriteProgress
    - mfrDeletePDRI
    - mfrScrubAllBanks
    - mfrReboot
    - mfrSetCableCardType
    - mfrSetHostFirmwareInfo
    - mfrGetBootImageName
    - mfrGetPathConfiguration
    - mfrGetDFAST2Data
- mfr/common/rpc/srv/mfrSrv.c:
    - isTerminatedString
    - isValidWriteImageParam
    - isWriteImageActive
    - find_func
    - mfrMgr_start
    - _mfr_init
    - _mfrGetSerializedData
    - _mfrSetSerializedData
    - writeImageCb
    - _mfrWriteImage
    - _mfrGetImageWriteProgress
    - _mfrSetImageWriteProgress
    - _mfrDeletePDRI
    - _mfrScrubAllBanks
    - _mfr_shutdown
    - _mfrReboot
    - _mfrSetCableCardType
    - _mfrSetHostFirmwareInfo
    - _mfrGetBootImageName
    - _mfrGetPathConfiguration
    - _mfrGetDFAST2Data
- deviceUpdateMgr/jsonParser.h:
    - JSONParser::newKey
    - JSONParser::newString
    - JSONParser::newNull
    - JSONParser::newBool
    - JSONParser::newArray
    - JSONParser::endArray
- mfr/common/include/mfrApi.h
- mfr/common/include/mfrCrypto.h
- mfr/common/include/mfrMgr.h
- mfr/common/include/mfrTypes.h
- mfr/mfrMgrInternal.h
- mfr/include/mfrTypes.h
- dsmgr/dsMgrInternal.h
- disk/diskMgrInternal.h
- sysmgr/sysMgrInternal.h
- deviceUpdateMgr/include/deviceUpdateMgrInternal.h

---

## Open Queries

- `## Purpose` is used instead of the template `## Overview` because the OpenSpec CLI requires that heading.
- `mfr/common/` is a legacy MFR variant built by its own Makefiles and is not part of the autotools build (`Makefile.am` builds `mfr`). It is unclear whether it is still shipped.
- `mfr/common/rpc/cli/mfrCli.c`: `mfr_init` registers the status-update event handler only after the RPC fails, because the success path returns first. Is this intended?
- `dsmgr/dsMgrPwrEventListener.c`: any platform profile other than TV initialises `default-stb-eu`, so the `default-stb` and `default-tv-eu` profiles are never selected at runtime. The scenario "Post-reboot power state" under Product profile handling, which mentions non-EU STB behaviour, may not be reachable.
- `dsmgr/dsMgrProductTraitsHandler.cpp`: `reboot_reason_cb`, `getRebootType` and `doForceDisplayOnPostReboot` are defined but not called in this file; confirm whether another unit uses them.
- `deviceUpdateMgr/deviceUpdateMgrMain.cpp`: `processDeviceFile` runs `rm -rf`, `mkdir` and `tar` through `system()` with a path built from configuration and the file name. Should it use direct calls?
- `mfr/common/cryptolib/mfrCrypto.c` embeds fixed key material. Is it a placeholder?
- `configure.ac` declares version 1.0 while the git tags and `CHANGELOG.md` show 1.2.4. Which one is authoritative?
- No migration or upgrade path, latency or throughput target, or recorded test result is defined.
- Covered Code lists functions by name from a pattern scan; plugin-build and legacy-build variants of `DSMgr_Start`, `DSMgr_Loop` and `DSMgr_Stop` share names in `dsmgr/dsMgr.c`.
- Test code under `test/` and `mfr/test_mfr/` is not mapped to individual requirements, and no L1 test directory targets `mfr/common/` or the product-traits classes by name.

## References

- `openspec/changes/add-iarmmgrs-spec/` (active change, no artifacts yet)
- `.github/skills/openspec-templater/spec_template.md`
- `README.md` (component design, interaction diagrams, configuration)
- `CHANGELOG.md`
- `.github/workflows/L1-tests.yml`

## Change History

- [2026-12-24] - openspec-templater - Restructured to match spec template.
- [2026-12-25] - openspec-coverage follow-up - Added requirements for previously uncovered code, filled architecture, interface, performance, security, versioning and conformance sections, and extended Covered Code to all production methods.
