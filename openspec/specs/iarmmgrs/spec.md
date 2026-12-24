# iarmmgrs Specification

## Purpose

The iarmmgrs component is a set of RDK middleware daemons (SysMgr, DSMgr, MFRMgr, DISKMgr, DeviceUpdateMgr) that register on the IARM Bus. They expose platform state, device settings, manufacturer functions, disk events and device-update coordination to peer processes through RPC calls and broadcast events.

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
