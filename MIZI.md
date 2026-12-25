# Mizi

Mizi is a fork of [Shizuku](https://github.com/RikkaApps/Shizuku) by RikkaApps,
licensed under Apache License 2.0 (see LICENSE). The original Shizuku name,
application id, permissions and launcher icon are not used, as required by the
license terms noted in the upstream README.

- Application id: `com.mizi`
- Permissions: `com.mizi.permission.*`
- Provider authority: `com.mizi.mizi`

## Extra modules in Mizi

- **Mizi Tools** screen (home card + Settings): service status (UID, API
  version, SELinux context), permission check/request, stop service,
  copy ADB/internal start commands, shortcuts to pairing, terminal (rish)
  and app management.
- **Color themes**: 8 accent themes (Mizi Red, Ocean, Violet, Forest,
  Sunset, Sakura, Teal, Graphite) in Mizi Tools and Settings, on top of the
  existing light/dark/black night modes.
- **ADB & service logs**: starter output from wireless ADB and root starts,
  pairing results and service events are recorded with timestamps and can be
  viewed, copied, shared or cleared in Mizi Tools.
- **Diagnostic report**: share/copy status + logs in one text.
- New Mizi logo (cat-ear M) and red branding.

Note: apps that look for the original Shizuku package will not detect Mizi;
they need to support the Mizi package/permissions to use it.
