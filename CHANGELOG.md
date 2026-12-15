# Changelog

All notable changes to the Email Editor widget (`stoneworx.ReactEmailEditor`) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2026-12-03

### Upgrading

-   **Studio Pro 11.12 or later is now required.** The widget is built for Mendix 11.12 (React 19). Apps on an older
    Studio Pro keep the version they have.
-   **From 1.0.x (the Marketplace release):** update the widget in Studio Pro (App > Update all widgets). Your settings
    are kept and the new properties have defaults.
-   **New widgets start with Image uploads set to Disabled.** Uploads need an Unlayer paid plan. Widgets already on a
    page keep their setting; on the free plan, set it to Disabled.
-   **Only if you used a 1.1.0 – 1.2.1 package built from this repository** (never released on the Marketplace): the
    _Write changes to attributes_ property is gone. Save through the widget's **Save Template** action instead: set it
    to the microflow or nanoflow your page's Save button ran. It receives the HTML and JSON, and the attributes are
    written before it runs.

### Added

-   **Display modes:** build an email, a web page, a pop-up or a document.
-   **More of Unlayer in Studio Pro:** project ID, height, theme, locale, editor version, embed script URL and an
    Advanced options (JSON) property for any other Unlayer option.
-   **Merge tags from a data source**, eg. Mendix email template placeholders such as `{%Name%}`.
-   **Image uploads:** Unlayer storage, an endpoint in your own app, or disabled (the default).
-   **Preview:** a Show/Hide Preview button and the device it starts on. A read-only object opens as a preview.
-   **Events:** On ready, On design loaded and On change actions, with the HTML and JSON as variables.
-   **Translatable button captions**, and the editor follows the app's language when no locale is set.
-   **Studio Pro:** a design-mode preview, checks for the configuration, settings that don't apply are hidden, and a new
    icon and tile for light and dark themes.

### Changed

-   **Built for Mendix 11.12 and React 19**, with react-email-editor 2.1.3. The editor no longer leaks an iframe on
    every page visit.
-   The desktop preview fits the editor instead of scrolling sideways.

### Removed

-   The _Write changes to attributes_ property of the 1.1.0 – 1.2.1 repository builds. Save through Save Template.

### Fixed

-   Saving never overwrites a stored design that could not be read, and never writes while the attribute is loading or
    unavailable.
-   Saving no longer reloads the design, so undo history and selection are kept.
-   An empty attribute (eg. after a pop-up rolls back a new object) no longer clears the editor.
-   Save Template and Export HTML run once on a double click, and wait until the editor is ready.
-   Invalid JSON in the attribute shows a message instead of breaking the page.

### Security

-   The Mendix session's CSRF token is only sent to an upload endpoint on the app's own origin.
-   The embed script URL must be https or a path in the app; Studio Pro warns whenever it is set.
-   The README's new Security section covers sanitizing the exported HTML before you show it.

### Unlayer plans

The editor is Unlayer's hosted service under [Unlayer's terms](https://unlayer.com/terms). We develop and test the
widget on Unlayer's free plan, which covers everything it relies on. Some properties (themes other than Modern light, a
translated editor, image uploads and paid options set through Advanced options) need an Unlayer paid plan and are not
tested by Stoneworx. See the README's "Unlayer plans" section.

## [1.2.1] - 2026-10-26

Repository build, not released on the Marketplace.

### Changed

-   Built for Mendix 11.12.6 (React 19) from the 1.2.0 source.
-   A read-only editor always opens as a preview, and the Show/Hide Preview button works per editor.

### Added

-   Tests for the preview button, the event actions and the editor options.

## [1.2.0]

Package built outside this repository and not released on the Marketplace. Its source was restored from the package on
2026-10-26.

### Added

-   Display mode, editor version and embed script URL properties.
-   A Show/Hide Preview button and the device the preview starts on.
-   On ready, On design loaded and On change actions.
-   Support for the Editability and Visibility system properties.

## [1.1.0] - 2026-09-27

Repository build for Mendix 10.24, not released on the Marketplace.

### Added

-   An optional HTML attribute, _Write changes to attributes_, project ID, height, theme, locale, advanced options
    (JSON), translatable captions, merge tags from a data source and image uploads to an own endpoint (or disabled).
-   Read-only objects open in preview mode. Toolbar buttons are disabled while the editor loads or the action cannot
    run.
-   Configuration checks in Studio Pro.

### Changed

-   react-email-editor 1.7.11 → 2.1.2. Editors are destroyed when the page closes.

### Fixed

-   The widget failed to load in Mendix 10.24 apps (`require is not defined`, and a missing widget error caused by
    boolean properties without a default).
-   Invalid JSON in the attribute is reported instead of crashing the page, and saving no longer reloads the design.
-   An empty attribute no longer clears the editor.
-   The template is never written unless it was read and the attribute is available.

## [1.0.2]

Marketplace release. This repository has no tag or package for this version.

## [1.0.1] - 2026-03-26

### Changed

-   Updated big.js, classnames, mendix and react-email-editor. The widget works in the React client.

## [1.0.0] - 2025-08-21

First release: Unlayer's drag-and-drop email editor as a Mendix pluggable widget, with JSON and HTML attributes and Save
Template and Export HTML actions.

[1.3.0]: https://github.com/StoneworxNL/email-editor-mendix/compare/emailEditorMendix-V1-0-1...v1.3.0
[1.0.1]: https://github.com/StoneworxNL/email-editor-mendix/compare/emailEditorMendix-V1-0-0...emailEditorMendix-V1-0-1
[1.0.0]: https://github.com/StoneworxNL/email-editor-mendix/releases/tag/emailEditorMendix-V1-0-0
