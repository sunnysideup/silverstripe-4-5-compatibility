# Changelog

## [Unreleased] — from a26cabb to 55a57ad (2026-11-29)

### Changed
- The module now requires Silverstripe CMS 5 (`^5.0`). Support for CMS 4 has been dropped from the version constraint.

### Fixed
- The `orderBy` extension on data lists now uses the `getOwner()` accessor instead of reading the `owner` property directly. This is the supported approach in Silverstripe 5 and avoids breakage from direct property access.

### Dependencies
- `silverstripe/cms`: constraint changed from `^4.0 || ^5.0` to `^5.0`. This is a MAJOR-version restriction, not an upgrade of an installed package. No lock file delta was supplied.

### ⚠️ Review carefully
- Sites still running Silverstripe CMS 4 can no longer install this module version. Confirm every deployment target is on CMS 5 first.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
