# Changelog

## [Unreleased] — from a6dafb3 to a98b2b8 (2026-11-29)

### Changed
- The module now depends on the `5.x-dev` branches of `sunnysideup/ecommerce` and `sunnysideup/ecommerce_security` instead of accepting any version, aligning it with Silverstripe 5.
- The MaxMind account ID is now explicitly cast to an integer before connecting to minFraud, avoiding type errors from config values stored as strings.
- Device details records now work out the visitor's IP address using the ecommerce module's own IP lookup (when available), falling back to the request's IP. This should be more accurate behind proxies.
- `composer.json` was reformatted (2-space indentation, file mode change); no functional effect.

### Security
- The order's session ID is no longer stored in device detail logs or sent to MaxMind. Instead, a stable one-way hashed identifier (HMAC-SHA256, derived per order) is used, because the raw session ID grants access to the order.

### Dependencies
- `sunnysideup/ecommerce`: `*` -> `5.x-dev`
- `sunnysideup/ecommerce_security`: `*` -> `5.x-dev`

### ⚠️ Review carefully
- Session IDs are now hashed using a key built from the `SS_DEFAULT_ADMIN_PASSWORD` environment variable. If that variable is unset or changes, the identifiers change, so they will not match earlier ones sent to MaxMind. Existing logs keep their old raw session IDs; they are not migrated or scrubbed.
- Fraud-check data sent to MaxMind (an external service) has changed: the `session_id` value is different, and the IP address source has changed. Check that fraud scoring still behaves as expected.
- Dependencies are pinned to dev branches (`5.x-dev`), with `minimum-stability` of `dev`. Installs may pick up unreleased code. `composer.json` still allows `silverstripe/recipe-cms` `^4.0`, which may conflict with the SS5-only ecommerce branches.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
