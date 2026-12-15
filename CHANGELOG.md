# Change Log
Breaking changes and additions to Onfleet SDK will be documented in this file.

## [0.14.4]

Breaking changes to API

### Changed

- `ResetPasswordResponse.INVALID_CREDENTIALS` is removed. Every reset password server error now maps to `INTERNAL_ERROR`, so code that matches on `INVALID_CREDENTIALS` must drop that branch

### Fixed

- A location fix without a measured speed is sent with speed -1 instead of 0 on every path (WebSocket, HTTP, batch upload, the task start location and the completion trail), so the server reads it as unknown rather than stationary. A measured speed, including 0, is sent as is
- When location tracking starts, the cached last-known fix is sent only when it is under 30 seconds old (was 2 minutes), so a stale fix no longer becomes the first trail point or the base of the first ETA
- A vehicle change, task start, task completion or duty change no longer writes an outdated task list over a refresh, so a newly assigned task no longer disappears until the next refresh

## [0.14.3]

Breaking changes to API

### Added Features

- Bulk pickup: the organization's reason list for marking a whole pickup task "Not ready for pickup" from one package

### Added

- `Organization.bptPackageCompletionReasons` (`List<PackageCompletionReason>?`): the organization's bulk pickup package completion reasons

### Changed

- `Organization` takes `bptPackageCompletionReasons` as its 11th constructor parameter, so code that constructs `Organization` directly must pass it (`null` when not used)

### Fixed

- A completion carries the task's location trail, every fix recorded while the task was active, when the organization enables it
- The offline location buffer keeps the newest 8,192 fixes (was 4,096), so a long offline drive no longer loses fixes from the middle of the route
- Queued, online and undo-enabled completions wait for pending batch locations, so they count in the server's distance calculation
- A model refresh that was in flight at a task start or completion no longer undoes it
- Completion responses without metrics are accepted, so a completion with every package not ready succeeds
- The FCM push token is no longer written to log lines

## [0.14.2]

Breaking changes to API

### Added Features

- Task start rejections are classified: a start Onfleet refuses because the dispatcher deleted or reassigned the task, or because a task it depends on is not completed, now reports its own result and sync status

### Added

- `StartTaskResponse.DISPATCHER_CHANGED_ERROR`: the dispatcher deleted the task or reassigned it to another driver
- `SyncStatus.SyncStatusStartDispatcherChangedError` (id, taskShortId, routeId, timestamp): a queued start refused because of a dispatcher change
- `SyncStatus.SyncStatusStartPrerequisiteNotCompletedError` (id, taskShortId, routeId, timestamp): a queued start refused because a task it depends on is not completed

### Changed

- `SyncStatus` is sealed and `StartTaskResponse` gained a value, so an exhaustive `when` over either without an `else` branch must add the new cases

### Fixed

- Batch location uploads carry `accuracy` and `elevation`, matching the HTTP and WebSocket paths
- Task, driver and route flows re-emit after a process restart once the persisted sync queue loads, so a queued start shows as started
- The completion's `firstLocationInMs` is no longer reported as 0 after a race at task start

## [0.14.1]

Breaking changes to API

### Added Features

- Dispatcher override of the completion geofence: when dispatch approves completing a task outside the delivery area, the grant reaches the task and arrives as its own push notification

### Added

- Task now exposes `allowCompletionOutsideGeofence` (Boolean)
- OnfleetFcmNotification adds `GeofenceOverrideGranted`

### Changed

- Task public constructor signature expanded with `allowCompletionOutsideGeofence` (callers passing positional args must update)
- An exhaustive `when` over `OnfleetFcmNotification` must handle `GeofenceOverrideGranted`

### Fixed

- After two minutes or more without a location update, the completion geofence check keeps the buffered fixes until a fresh one arrives, instead of relying on the single most accurate, possibly stale, fix
- Task start and completion carry the device timestamps, so completions synced after offline work get an accurate task duration

## [0.14.0]

Breaking changes to API

### Added Features

- Driver roles and hub assignments (driver profile now carries its role and hubs)
- On-duty geofence enforcement configuration
- Camera attachment requirement on pick-up / drop-off task failure

### Added

- Role enum added (`Role`: `DRIVER`, `ORGANIZER`, `ALL`)
- Hub model added (`Hub`: id, name, location)
- Driver now exposes `role` (Role) and `hubs` (List<Hub>)
- OnDutyGeofenceConfig model added (`OnDutyGeofenceConfig`: requirementLevel, radiusMeters)
- Organization now exposes `onDutyGeofence` (OnDutyGeofenceConfig) settings
- Organization now exposes `cameraAttachmentOnPickUpFailure` and `cameraAttachmentOnDropOffFailure` (OrganizationRequirement) failure requirements

### Changed

- Driver/Organization public constructor signatures expanded with the fields above (callers passing positional args must update)

## [0.13.0]

Breaking changes to API

### Added Features

- PIN verification requirement on task completion
- Geofence enforcement (warn / block) on task completion
- Bulk pick-up task linking (BULK_PICK_UP child tasks)
- Encrypted media file handling on CoreManager

### Added

- PinVerification model added (`PinVerification` with hash + salt)
- Task now exposes `pinVerification` (PinVerification)
- Requirements now exposes `pin` (RequirementState) completion requirement
- TaskCompletionDetails now exposes `pinVerified`
- GeofenceConfig model added (`GeofenceConfig`: requirementLevel, radiusMeters, taskTypes)
- GeofenceRequirementLevel enum added (`OFF`, `WARN`, `BLOCK`)
- GeofenceAttempt model added (`GeofenceAttempt`: type, location, timestamp)
- GeofenceAttemptType enum added (`WARN`, `BLOCK`, with `fromCode()`)
- Organization now exposes `geofence` (GeofenceConfig) settings
- CompletedTask now exposes `geofenceAttempts` and `completedWithGeofenceWarning`
- TaskCompletionDetails now exposes `geofenceAttempts`, `completedWithGeofenceWarning`, `location`
- SyncStatus complete-error variants now carry `geofenceAttempts`
- BulkTask model added (`BulkTask`: taskType, taskId, shortId, orderId, linkedTaskRecipient, linkedTaskDestination)
- Task now exposes `bulkTasks` (List<BulkTask>)
- CoreManager has new media file methods: `saveMediaFile()`, `openMediaFileForPreview()`, `encryptInputStreamToFile()`, `deleteMediaFile()`, `isEncryptedMediaFile()`

### Changed

- Task/CompletedTask/Organization/Requirements/TaskCompletionDetails public constructor signatures expanded with the fields above (callers passing positional args must update)

## [0.12.0]

Breaking changes to API

### Added Features

- **Custom fields** ([Custom Fields](https://support.onfleet.com/hc/en-us/articles/21799942217748-Custom-Fields))
- **Route plans** ([Route Plans](https://support.onfleet.com/hc/en-us/articles/25492148360596-Route-Plans))
- **Self-assign tasks** ([Self-Assign Tasks & Routes](https://support.onfleet.com/hc/en-us/articles/360041740172-Self-Assign-Tasks-Routes))
- **End-of-route task types** ([End Route / Return to Hub](https://support.onfleet.com/hc/en-us/articles/34992206461716-End-Route-Return-to-Hub))
- **Route load & bulk pick-up task types**
- **Hidden requirement state**
- **Custom task completion requirements** ([Proof of Delivery](https://support.onfleet.com/hc/en-us/articles/10348848090644-Proof-of-Delivery))
- **Custom completion reasons** ([Custom Task Completion Reasons](https://support.onfleet.com/hc/en-us/articles/9382652814228-Custom-Task-Completion-Reasons))
- **Age attestation** ([Complete a Task](https://support.onfleet.com/hc/en-us/articles/10373142665364-Complete-a-Task#h_01GGAK84GT77TGWRK5GHTH065X))
- **Order short id**
- **Completed-task PII setting** ([Remove PII from Driver Task History](https://support.onfleet.com/hc/en-us/articles/38159626547348-Remove-Personally-Identifiable-Information-PII-from-Driver-Task-History))

### Added

- CompletedTask has custom field support in the public model (`getCustomFields()`)
- Custom field checklist variant added: `CustomField.CustomFieldChecklist`
- Route model added (`Route`) to support route plans
- TasksManager has new `getRoutes()` method
- TasksManager has new `selfAssignRoutes()` method
- TasksManager has new `getSelfAssignableTasks()` method (task list split)
- Task and CompletedTask now expose `TaskType` in public API
- Requirements model for task completion added (`Requirements`, `RequirementState`)
- Task completion CustomRequirements added
- Package completion reasons exposed (`PackageCompletionReason`)
- Task object has a new field isRecipientNumberActive related to the offline mode
- Task object has a new field attestationAge
- Task object has orderShortId
- Organization object has a new settings completedTaskPIIEnabled
- Organization object has a new settings warnWhenStartTaskOnDifferentRoute

### Changed

- CompletedTask attachments are now of type `CompletedTaskAttachment` (previous attachment helper methods moved accordingly)
- Task/CompletedTask signatures expanded with requirements and task-type payloads (`Requirements`, `TaskType`, `CustomRequirements`)
- TasksManager task assignment changed: `selfAssignTask()` renamed/split into `selfAssignTasks()` and `selfAssignRoutes()`
- Sync type enum removed (`SyncType`) and sync payloads now use updated sync status/data semantics
- Account deletion response enum removed (`DeleteAccountResponse`)
- Android minimum supported SDK increased from 24 to 26 (consumer apps must target `minSdk >= 26`)
- CompletedTask isPickupTask has been removed. Use type (TaskType) instead
- CompletedTask metadata type is renamed to Metadata
- Task isPickupTask has been removed. Use type (TaskType) instead
- Task recipientMetadata type is renamed to Metadata
- Task metadata type is renamed to Metadata
- DriverManager getDriver() is now nullable instead of throwing exception
- SessionManager getOrganization() is now nullable instead of throwing exception

## [0.11.1]

No changes. Only a proguard fix to avoid dependency conflicts on the obfuscated classes.

## [0.11.0]

Breaking changes to API

### Added

- CompletedTask has successReason property that supports [custom reasons](https://support.onfleet.com/hc/en-us/articles/9382652814228)
- CompletedTasksResponseStatus is added
- Organization contains an id, completionFailureReasons and completionSuccessReasons for the custom reasons support
- TaskCompletionDetails adds successNotes to track separately failure and success notes
- TaskCompletionReason added for the custom reasons support
- SDK now uses Google Play Integrity. Please enable that for your app in Play Store: https://developer.android.com/google/play/integrity/setup#apps-on-google-play

### Changed

- CompletedTasksResponse changes from enum to an object that returns a list of tasks and status
- Task removes isSameOrgAsCreator and adds a dependencies list of ids that should be completed before the task
- TaskCompletionDetails removes failureReason and adds completionStatusReason for the custom reasons support
- TasksManager selfAssignTask function now takes a list of ids to be self assigned
- TasksManager getCompletedTasksFlow now returns the new CompletedTasksResponse and tasks are fetched during subscription to the flow
- TasksManager refreshCompletedTasks doesn't return CompletedTasksResponse and is used only to force refresh the tasks

### Fixed

## [0.10.5]

### Added

- added preventStartTaskOutOfOrder to Organization

### Changed

- enforceTaskOrder renamed to warnStartTaskOutOfOrder in Organization

### Fixed

## [0.10.3]

### Added

### Changed

### Fixed
