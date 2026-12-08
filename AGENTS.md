# MageSuite_DeferJs

## Overview

- Module: `MageSuite_DeferJs`
- Namespace: `MageSuite\DeferJs`
- Package: `creativestyle/magesuite-defer-js`
- GitLab repo: `magesuite/defer-js`
- Project: reusable MageSuite module
- Depends on: no sequence; uses `Magento_Config` (field array, serialized backend) and `Magento_Store` scope config
- Admin config: MageSuite tab, section `deferjs`
- ACL: `MageSuite_DeferJs::config_deferjs`
- Config reader: `Helper/Data.php`

## Summary

Moves every `<script>` tag of a frontend HTML response to the end of `<body>`, so scripts no longer block rendering. Scripts containing `defer-ignore` or one of the admin-configured strings stay in place, and the home page, chosen controllers and chosen URL paths can be excluded.

## Features

### 1. Script deferral (M2C-2956)

- Entry: observer `magesuite_deferjs` on `controller_front_send_response_before` (`etc/frontend/events.xml`, `shared="false"`) -> `Observer/ScriptDefer.php` -> `Service/ScriptDefer.php`
- Config: `deferjs/general/active`, `deferjs/general/ignored_strings` (field array, JSON); no `etc/config.xml`, so everything is off/empty by default
- Logic:
  - works on the final response body, after full page cache, on every frontend response with a `</body`
  - each `<script ...>...</script>` is cut out by string search and appended before the first `</body`, keeping order
  - a script is kept in place when it matches `defer-ignore` (default, MGS-2956) or any configured ignored string; MageSuite templates mark early scripts with `data-defer-ignore` (theme-creativeshop head scripts, magesuite-sentry-io, magesuite-content-constructor-frontend)
- Gotchas:
  - ignored strings are joined into one regex `/a|b/ms` without escaping: they act as regex fragments, and a `/` in an entry breaks the pattern
  - a `<script` without a closing `</script>` makes the cut-out wrong (no guard)
  - the service was rewritten from regex to string search to avoid PCRE backtrack limits on long scripts (`before_backtracklimit.html` fixture)

### 2. Exclusions by page

- Entry: `Helper/Data::isEnabled()`
- Config: `deferjs/general/home_page` (excludes `cms_index_index`), `deferjs/general/controller` (`{module}_{controller}_{action}`, missing parts filled with `index`), `deferjs/general/path` (regex on the request URI)
- Gotchas:
  - `controller` and `path` are saved by `ArraySerialized` as JSON but read with PHP `@unserialize()` in `Helper/Data::regexMatchSimple()`, which returns false for JSON: these two exclusions are silently ignored. `ignored_strings` reads correctly via `SerializerInterface`

## Known inaccuracies

- controller and path exclusions do not work (see feature 2)
- `README.md` only links to Confluence
- the ticket in commit "M2C-2956" is now MGS-2956 in Jira

## Tests

- `Test/Unit/Service/ScriptDeferTest.php`: no scripts, deferral, long scripts, configured ignored string; fixtures in `Test/Unit/Service/assets/`
- Not covered: `Helper/Data` exclusions, the observer
