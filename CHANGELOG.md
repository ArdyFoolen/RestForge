# Changelog

All notable changes to this project will be documented in this file.

## [1.8.1] - 2026-12-06

### Changed

* Added lock to refresh session.

## [1.8.0] - 2026-11-26

### Added

* Added route POST /clientlog to receive error logs from the mobile app.
* Client logs are stored in the logs collection with type `MobileError`, including app version, context and stack trace.
* Added optional `error_mail_to` configuration setting. When set, an email is sent for every client log received.
* Added `ClientLogController`.

### Changed

* Client log fields are truncated (message 2000, context 200, app version 50, stack 8000 characters).

## [1.7.1] - 2026-11-14

### Added

* Added /download route that serves the mobile app download page (DownloadApk.html).
* Added routes for the download page logo and icon files, including /favicon.ico.
* Added favicon and app icon links to the download page.

## [1.7.0] - 2026-11-14

### Added

* Added DownloadApk.html, a page to sign in and download the mobile app APK from an emailed link.
* Added login throttling per username and per IP address with exponentially increasing lock times.
* Added 429 Too Many Requests response with a Retry-After header for locked logins.
* Added the throttle storage collection for login attempt counters.

### Changed

* Login now verifies a dummy hash for unknown users so responses take the same time as for known users.
* Dashboard sizes now include the MobileApp, throttle and Config storage folders.

### Fixed

* Blocked direct URL access to the Storage and src folders and other internal files through .htaccess.

## [1.6.0] - 2026-11-13

### Added

* Added route /mobile to upload/download mobile app APK file.
* Added mobileapp.upload permission and developer role.
* Return MobileAppVersion, MobileAppBuild and ApkFileSize from mobile and normal config request.

## [1.5.6] - 2026-09-29

### Added

* Added route /config/mobile to retrieve config settings for the mobile app.

## [1.5.5] - 2026-09-26

### Changed

* Fixed session dates to be ISO 8601 format.

## [1.5.4] - 2026-09-26

### Changed

* Fixed not was not included as operator for matching.

## [1.5.3] - 2026-09-26

### Changed

* Fixed session dates to be ISO 8601 format.

## [1.5.2] - 2026-09-13

### Added

* Added session id to whoami.

## [1.5.1] - 2026-08-19

### Changed

* For calendar export only export Direct source tenants.

## [1.5.0] - 2026-08-19

### Added

* Added a route to export calendar events in .ics format.
* Added a route to sync Airbnb calendar events from an .ics feed.

## [1.4.0] - 2026-08-16

### Added

* Added a config route for listing and updating application secrets that should not be committed to GitHub.
* The encryption key is excluded from this route and remains managed separately.

### Fixed

* Initial owner add restriction to have it change its password

## [1.3.5] - 2026-08-09

### Fixed

* Owner role removed obsolete CHANGE_PASSWORD permission

## [1.3.4] - 2026-08-09

### Added

* Added role READER to allow only read access on items

### Changed

* Removed permission USER_PASSWORD_CHANGE, anyone who is authenticated should be able to change its password

## [1.3.3] - 2026-07-23

### Changed

* On POST user password is not required but optional.
* If password not in request body it will be added from default Config setting.

## [1.3.2] - 2026-07-23

### Added

* Reset password route now requires change password.

## [1.3.1] - 2026-07-22

### Changed

* Not allowed to reset own password. Use change password instead.
* Updated index.html and ReadMe.md with 1.3.0 changes

## [1.3.0] - 2026-07-22

### Added

* Added user restrictions
* Added password change required restriction
* Added route-level restriction handling
* Restrictions now override permissions

### Fixed

* Fix All permissions must be allowed in any Role NOT only in first Role.

## [1.2.5] - 2026-07-20

### Changed

* .htaccess changed rule order.

## [1.2.4] - 2026-07-20

### Added

* Added route to delete array of sessions.

### Fixed

* Check if enabled is set.


## [1.2.3] - 2026-07-17

### Added

* Added refresh password for admins to change the password.

### Changed

* Not allowed to disable one self.
* Always create an enabled user.
* Allow users to change their own password.

### Fixed

* Only allow update of password through password route.

## [1.2.2] - 2026-07-16

### Changed

* Changed route of Version to be in api/v1.

## [1.2.1] - 2026-07-12

### Added

* Added session to storage in dashboard.
* Updated README.md

## [1.2.0] - 2026-07-12

### Added

* Added refresh token authentication with rotating refresh tokens.
* Added session-based authentication model.
* Added refresh token reuse detection to help identify compromised sessions.
* Added automatic session invalidation when refresh token reuse is detected.
* Added refresh token expiration.
* Added refresh token hashing before storage.
* Added `POST /auth/refresh` endpoint.
* Added `POST /auth/logout` endpoint.
* Added session management endpoints:

  * `GET /sessions`
  * `GET /sessions/{id}`
  * `PUT /sessions/{id}`
  * `DELETE /sessions/{id}`

### Changed

* Refresh tokens are now rotated on every successful refresh.
* Session management now supports refresh token families.
* `Response::success()` now accepts an optional HTTP status code.

### Fixed

* Improved authentication and session validation during token refresh.
* Improved handling of revoked and expired refresh tokens.

## [1.1.3] - 2026-07-05

### Fixed
* Check in Dashboard if directory exists.

## [1.1.2] - 2026-07-05

### Fixed
* Use same caps for folder names.

## [1.1.1] - 2026-07-02

### Fixed
* Use DIRECTORY_SEPARATOR to correctly use path names.

## [1.1.0] - 2026-07-02

### Changed
* Removed the public folder from the project structure.
* Dashboard now calculates system storage correctly for the new layout.

### Fixed
* Correct system size calculation by combining the project root (non-recursive) with the 'src' directory (recursively).

## [1.0.5] - 2026-07-02

### Changed
* Changed Version.

## [1.0.4] - 2026-07-02

### Changed
* Changed total storage to 1GB.

## [1.0.3] - 2026-07-02

### Added
* Redirect to HTTPS.

## [1.0.2] - 2026-07-02

### Added
* Initial CHANGELOG documentation.

## [1.0.1] - 2026-07-02

### Added
* Initial README documentation.
* Installation instructions.
* Query language documentation.
* Authentication and authorization documentation.

## [1.0.0] - 2026-07-02

### Added
* Initial public release.
* Routing.
* Middleware.
* JWT authentication.
* Role-based authorization.
* User management.
* JSON storage.
* CRUD operations.
* Validation and sanitization.
* Query language.
* Sorting and pagination.
* Dashboard.
* Logging.
* HTML API documentation.
