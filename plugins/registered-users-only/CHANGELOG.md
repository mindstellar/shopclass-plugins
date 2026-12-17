# Changelog

## 2.1.2

### Changed

- Tested up to Shopclass 7.2.

## 2.1.1

### Changed

- Marked as working on shop sites as well as classifieds sites.

## 2.1.0

### Fixed

- A page cached by nginx before the site was closed kept being served to signed-out visitors (fully purged on Shopclass 6.4.2 and later).
- A seller's public profile was open to signed-out visitors; it now follows the browsing setting.

### Changed

- The redirect to the registration page may be cached for 30 seconds, and its notice no longer needs a cookie.
- Activating, deactivating and saving settings purge the page cache when core supports it.

## 2.0.1

### Changed

- Tested up to Shopclass 6.4.

## 2.0.0

First Shopclass release, rewritten from the Osclass plugin (0.9.3, 2013).

### Fixed

- **Password recovery and account activation were unreachable.** Only the login and
  registration pages were let through, so a signed-out visitor following a reset link or
  an activation email was redirected to the registration form instead, with no way back
  into their account. The whole sign-in flow is now permanently open.
- **The sitemap, the feeds and the ajax endpoints were redirected too.** Sending a crawler
  or an XHR to the registration page does not gate anything, it breaks the route. They are
  now exempt.
- The guard function was called `login_necessary()`, an unprefixed name in the global
  namespace. Everything this plugin defines is now prefixed.

### New

- Settings screen: static pages, the contact form, browsing and search, and individual
  listings can each be left open. Static pages and the contact form default to open,
  because the terms and privacy notice usually have to be readable without an account.
- The always-public set is filterable through `registered_users_only_always_public`.
