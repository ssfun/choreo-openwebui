# Open WebUI Dockerfile for Choreo

# Version

v0.14.3

# Releases


### Added

- **Chat controls.** When the machine and working directory labels don’t fit beside the message box, you can find both controls in the “+” menu. Choosing a setting under Tool Permissions returns you to that menu.
- **Large canvas edits.** The assistant can add or remove large groups of canvas elements more quickly while Open WebUI continues to handle other requests.
- **Accessibility improvements.** Screen readers announce how long ago each sidebar chat was updated, distinguish note pages from their action buttons and identify new activity, unsaved changes and loading states. Accessibility Mode keeps group message avatars from overlapping, enlarges the Back and Expand buttons in the automation editor and improves contrast for green and yellow text in light mode.
- **General improvements.** Various improvements were implemented across the application to enhance performance, stability, and security.
- **Translation updates.** Updated the Latin-script Uzbek translation.

### Fixed

- **Security Advisory**: This release contains **security fixes**. We **strongly recommend updating** all deployments **as soon as possible** to have the latest security fixes in place. These fixes are **not listed in this changelog**; we will publish the security advisories for them immediately following CVE assignment. [Advisories](https://github.com/open-webui/open-webui/security)
- **Streaming over HTTP.** Replies stream as they arrive when you use Open WebUI over plain HTTP with WebSockets turned off. The page also stays connected when it falls back to HTTP polling. [#36702](https://github.com/open-webui/open-webui/pull/36702), [#36701](https://github.com/open-webui/open-webui/issues/36701)
- **Returning to a chat.** If your session expires while you have a chat open, signing back in returns you to that conversation. [#36706](https://github.com/open-webui/open-webui/pull/36706), [#36705](https://github.com/open-webui/open-webui/issues/36705)
- **Quick page reloads.** If you interrupt a session renewal by closing or reloading a tab, you stay signed in across tabs when Open WebUI loads again within 30 seconds. [#36746](https://github.com/open-webui/open-webui/pull/36746), [#36735](https://github.com/open-webui/open-webui/issues/36735)
- **Sign-in across tabs.** After you sign out and back in, other tabs in the same browser leave the sign-in page automatically. [#36753](https://github.com/open-webui/open-webui/pull/36753), [#36748](https://github.com/open-webui/open-webui/issues/36748)
- **Blank pages over HTTP.** When you use plain HTTP, closing or reloading a tab during session renewal no longer leaves new tabs blank for up to 15 seconds. [#36704](https://github.com/open-webui/open-webui/pull/36704), [#36703](https://github.com/open-webui/open-webui/issues/36703)
- **Retrying SSO confirmation.** If sign-in fails or you close the provider’s window, choose “Continue with SSO” again to confirm your identity without restarting the action. [#36758](https://github.com/open-webui/open-webui/pull/36758), [#36755](https://github.com/open-webui/open-webui/issues/36755)
- **Markdown and code previews.** The Preview tab now renders Markdown and highlights code in files uploaded through the API with “process=false”. The Content tab still shows “No content” because text extraction was skipped. [#36731](https://github.com/open-webui/open-webui/pull/36731), [#36716](https://github.com/open-webui/open-webui/issues/36716)
- **Qdrant strict mode.** With strict mode enabled in Qdrant, the assistant can search knowledge bases and find folder memories again. Open WebUI adds missing indexes to existing collections on the first filtered search. [#36739](https://github.com/open-webui/open-webui/pull/36739), [#36529](https://github.com/open-webui/open-webui/discussions/36529)
- **Channel member names.** Long names in a channel’s member list now end in an ellipsis so you can see each person’s role without scrolling sideways. [#36710](https://github.com/open-webui/open-webui/pull/36710), [#36709](https://github.com/open-webui/open-webui/issues/36709)
- **Published calendars.** Calendar apps can now check a published iCal link for updates and skip the download if nothing has changed. [#36761](https://github.com/open-webui/open-webui/pull/36761), [#36760](https://github.com/open-webui/open-webui/issues/36760)
- **Model image filenames.** When Open WebUI copies a model image, voice avatar or animation for the model owner, the new file’s extension matches its format. [#36749](https://github.com/open-webui/open-webui/pull/36749)
- **API client sessions.** New sign-ins from scripts and tools that receive only an access token now disappear from the active sessions list when the token expires, after 15 minutes by default. [#36738](https://github.com/open-webui/open-webui/pull/36738), [#36734](https://github.com/open-webui/open-webui/issues/36734)

### Changed

- **Canvas tool limits.** Open WebUI limits each canvas tool request to two seconds of processing and 5,000 new elements. For larger edits, ask the assistant to work in batches. Paths are limited to 100,000 characters and 20,000 points, and Mermaid subgraphs can nest up to 20 levels deep. [#36759](https://github.com/open-webui/open-webui/pull/36759)
- **OAuth and MFA cookies.** Open WebUI now marks OAuth and multi-factor authentication cookies as Secure on HTTPS connections even when “WEBUI_AUTH_COOKIE_SECURE” is off. [#36728](https://github.com/open-webui/open-webui/pull/36728)
