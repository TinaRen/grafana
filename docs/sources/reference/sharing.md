+++
title = "Sharing"
keywords = ["grafana", "dashboard", "documentation", "sharing"]
type = "docs"
[menu.docs]
parent = "dashboard_features"
weight = 6
+++

# Sharing features
Grafana provides a number of ways to share a dashboard or a specific panel to other users within your
organization. It also provides ways to publish interactive snapshots that can be accessed by external partners.

## Share dashboard
Share a dashboard via the share icon in the top nav. This opens the share dialog where you
can get a link to the current dashboard with the current selected time range and template variables. If you have
made changes to the dashboard, make sure those are saved before sending the link.

### Dashboard snapshot

A dashboard snapshot is an instant way to share an interactive dashboard publicly. When created, we <strong>strip sensitive data</strong> like queries
(metric, template and annotation) and panel links, leaving only the visible metric data and series names embedded into your dashboard. Dashboard
snapshots can be accessed by anyone who has the link and can reach the URL.

![](/img/docs/v2/dashboard_snapshot_dialog.png)

### Publish snapshots
You can publish snapshots to you local instance or to [snapshot.raintank.io](http://snapshot.raintank.io). The later is a free service
that is provided by [Raintank](http://raintank.io) that allows you to publish dashboard snapshots to an external grafana instance.
The same rules still apply, anyone with the link can view it. You can set an expiration time if you want the snapshot to be removed
after a certain time period.

## Share Panel
Click a panel title to open the panel menu, then click share in the panel menu to open the Share Panel dialog. Here you
have access to a link that will take you to exactly this panel with the current time range and selected template variables.
The link includes the dashboard `orgId`, the current `from` and `to` values when **Current time range** is enabled,
and any selected template variables when **Template variables** is enabled. Panel links also add `panelId` and
`fullscreen` so that the link opens the dashboard focused on the selected panel.

The **Theme** option can force the shared link to use `dark` or `light`. Leave it set to `current` if you want the
viewer to use their selected theme.

### Direct link rendered image

Panel sharing also includes a **Direct link rendered image** link. This creates a server-side PNG render URL by changing
the panel URL from `/dashboard/` to `/render/dashboard-solo/`. The render URL keeps the selected time range, `orgId`,
template variables, theme, and `panelId`, but removes dashboard-only view state such as `fullscreen` and `edit`.
By default the generated image URL asks Grafana to render the panel at `1000` pixels wide and `500` pixels high and
passes the browser timezone offset with the `tz` query parameter.

Grafana serves rendered images through the `/render/*` route. That route requires a signed-in user, then launches
PhantomJS locally to render the dashboard-solo page and return an `image/png` response. The backend also accepts
`width`, `height`, `timeout`, and `tz` query parameters; if `timeout` is not supplied it defaults to `30` seconds for
the API request and falls back to `15` seconds if the value cannot be parsed by the renderer.

Rendered images are useful for chat, email, or runbook links where an image is easier to consume than an interactive
dashboard. If rendering fails, check these common causes:

- On OSX and Windows, ensure that a PhantomJS executable exists under `vendor/phantomjs` (`phantomjs.exe` on Windows).
  For Linux, Grafana includes a PhantomJS binary.
- Ensure that required font packages, such as `libfontconfig`, are installed. Missing fonts can cause rendered images
  to miss text.
- The renderer calls the local Grafana server using the configured protocol and HTTP port. If `http_addr` is set, the
  renderer uses that address; otherwise it uses `localhost`.

### Embed Panel
You can embed a panel using an iframe on another web site. This tab will show you the html that you need to use.

Example:

```html
<iframe src="http://snapshot.raintank.io/dashboard/solo/snapshot/UtvRYDv650fHOV2jV5QlAQhLnNOhB5ZN?panelId=4&fullscreen&from=1427385145990&to=1427388745990" width="650" height="300" frameborder="0"></iframe>
```

Below there should be an interactive Grafana graph embedded in an iframe:
<iframe src="https://snapshot.raintank.io/dashboard-solo/snapshot/4IKyWYNEQll1B9FXcN3RIgx4M2VGgU8d?panelId=4&fullscreen" width="650" height="300" frameborder="0"></iframe>
