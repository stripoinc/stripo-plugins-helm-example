# Migration Guide

This document is designed to assist you in migrating your Stripo environment to the latest release version.

## Update as of December 29, 2026

Applies from Stripo Plugin V1 release 1.212.0.

### Key Changes

Protection against SSRF (server-side request forgery) is now **on by default**. When a service calls a URL that comes from the plugin configuration, an API request, or an email, it connects only to public addresses. The address is checked at the moment of connection, and again after every redirect that the service follows.

- `stripo.ssrf.use-safe-client` now defaults to `true`. You do not need to set it. 
- `stripo.ssrf.allowed-hosts` now accepts masks such as `*.example.com`. Earlier releases accept only exact hostnames.
- Hosts that resolve to a private, loopback, or link-local address are blocked. This includes Kubernetes service names such as `http://my-service:8080`. If your API is on an internal host, list the host or a mask as described below. Otherwise the calls stop working after the upgrade.
- `stripo-plugin-proxy-service` does not load images larger than 20 MB, and `stripo-timer-api` does not load images larger than 10 MB. To change the limit, set `stripo.ssrf.max-response-size-bytes` (in bytes).
- `stripo-plugin-documents-service` accepts an Azure storage connection string only with an `https` endpoint on an official Azure Blob host: `*.blob.core.windows.net`, `*.blob.core.usgovcloudapi.net`, or `*.blob.core.chinacloudapi.cn`. `imageGallery.azureBaseDownloadUrl` is not affected.

Other changes in this release:

- Every tab of the image gallery must have a `key` (`imageGallery.tabs[].key`). The key names the folder of the tab. A tab without a key no longer falls back to the root folder of the library. 
- `stripe-html-gen-service` starts when its Redis URL is empty. In V2 **2.90.2**–**2.90.4** and V1 **1.211.0** it failed at startup with `URI must not be empty`, unless `htmlgen.outbound-fetch.rate-limit-enabled` was `false`. Without Redis, the request limit for data feeds and link previews is off, and the service logs a warning about it.

### Action Required

**Nothing to do** if all the URLs below are on public hosts, you do not use a custom Azure Blob endpoint, and every image gallery tab has a `key`.

**If you left `stripo.ssrf.use-safe-client` off on purpose**, note that the upgrade turns it on. List your internal hosts before the upgrade. If you are not ready, set `stripo.ssrf.use-safe-client=false` explicitly in each service from the table below.

1. **Before the upgrade, find the URLs that use internal hosts** and add each host to the service that calls it:

   | What the service calls | Service |
   | --- | --- |
   | `permissionsApi.url`, `editorPermissionsApi.url`, `counterWebhookApi.url` | `stripo-plugin-api-gateway` |
   | `autoSaveApi.url` | `stripo-plugin-drafts-service` |
   | `imageGallery.api.url` and the image URLs it returns; images uploaded by link; a custom Azure Blob endpoint | `stripo-plugin-documents-service` |
   | The image shown after a countdown timer expires | `stripo-timer-api` |
   | Images of an email, to read their dimensions | `stripe-html-cleaner-service` |

   The plugin configuration is in the `plugins` table of the `stripo-plugin-details-service` database:

   ```sql
   SELECT plugin_id,
          config::jsonb #>> '{permissionsApi,url}'       AS permissions_api,
          config::jsonb #>> '{editorPermissionsApi,url}' AS editor_permissions_api,
          config::jsonb #>> '{counterWebhookApi,url}'    AS counter_webhook_api,
          config::jsonb #>> '{autoSaveApi,url}'          AS auto_save_api,
          config::jsonb #>> '{imageGallery,api,url}'     AS image_storage_api
   FROM plugins;
   ```

2. **Add the hosts to `stripo.ssrf.allowed-hosts`** in the `application.properties` block of `charts/<service>.yaml`, separated by commas:

   ```properties
   stripo.ssrf.allowed-hosts=api.internal.example.com,my-service,*.images.example.com
   ```

   Each item is an exact hostname or a mask:

   | Item | Allows | Does not allow |
   | --- | --- | --- |
   | `images.example.com` | `images.example.com` | `a.images.example.com` |
   | `*.example.com` | `images.example.com`, `a.b.example.com` | `example.com`, `myexample.com` |

   To allow a domain together with its subdomains, list both: `example.com,*.example.com`. The asterisk works only at the beginning, followed by a dot. Items such as `*`, `cdn*.example.com`, or `a.*.example.com` allow nothing.

> List only hosts that you control: the address check is off for them. Use a mask only for a domain where you control all subdomains. Write hostnames without the protocol, port, or path. Use hostnames, not IP addresses.

3. **Find image gallery tabs without a key** in the `stripo-plugin-details-service` database:

   ```sql
   SELECT plugin_id, tab
   FROM plugins,
        jsonb_array_elements(
            CASE WHEN jsonb_typeof(config::jsonb #> '{imageGallery,tabs}') = 'array'
                 THEN config::jsonb #> '{imageGallery,tabs}'
            END) AS tab
   WHERE COALESCE(TRIM(tab ->> 'key'), '') = '';
   ```

   If the query returns rows, set a unique `key` for each of these tabs before the upgrade. Files that were uploaded without a key stay in the root of the library and do not appear in the new folder. If you need them there, move them in your storage.

4. **If you set `htmlgen.outbound-fetch.rate-limit-enabled=false` only because `stripe-html-gen-service` did not start without Redis**, you can remove it after the upgrade.

### How to Check

When a service starts, it writes one line that shows whether the protection is on:

```text
SSRF protection: client=SAFE, stripo.ssrf.use-safe-client=true, allowedHosts=[*.images.example.com, api.internal.example.com]
```

- `client=SAFE`: the protection is on. `client=LEGACY` (a warning): it is off, because `stripo.ssrf.use-safe-client` is `false`.
- `allowedHosts` is the list that the service has read. Check that it contains your hosts and masks.
- These services write the line: `stripo-plugin-api-gateway`, `stripo-plugin-documents-service`, `stripo-plugin-drafts-service`, `stripo-plugin-proxy-service`, `stripo-timer-api`, `stripe-html-cleaner-service`, and `ai-service`. The other services do not write it: they have no such switch, or do not call such URLs.

To check a service:

```shell
kubectl logs deploy/stripo-timer-api -n <namespace> | grep "SSRF protection: client="
```

Then open the editor, save an email, and upload an image. If a call is blocked, the logs of the service contain `SSRF Protection:`, followed by the host or the reason.

If you cannot list the hosts right away, you can temporarily set `stripo.ssrf.use-safe-client=false` in the affected service. This turns the protection off for that service, so remove the property as soon as the hosts are listed.

##  Update as of December 2026

Applies from **Stripo Plugin V1 release 1.209.0**.

### Key Changes
The V1 Video block resolves TikTok links through **stripo-video-metadata-service** (TikTok no longer returns a thumbnail to the browser). Until now this service was needed only for Editor V2.
Without it, a new TikTok link in V1 shows **Video not found**. YouTube, Vimeo and other links in V1 are not affected: they are still resolved in the browser.

### Action Required

**V1-only installations**: deploy `stripo-video-metadata-service` as described in Step 15, with the image tag from the V1 1.209.0 `version.json`, and set `service.videometadata.url` in the
api-gateway. The pod needs outbound HTTPS access to www.tiktok.com.

**Installations that already run the service for V2**: nothing to do.

## Update as of December 1, 2026

Applies from **Stripo Plugin V2 release 2.86.2** and **Stripo Plugin V1 release 1.208.0**.

### Key Changes

- `stripo-plugin-api-gateway` now verifies plugin credentials through a new endpoint of `stripo-plugin-details-service`.
- `stripo-plugin-details-service` can check which internal service calls it. It only logs the result and blocks nothing. No configuration is needed.
- `resources/helm/manage_charts.sh` now upgrades `stripo-plugin-details-service` before `stripo-plugin-api-gateway`.

### Action Required

1. Upgrade `stripo-plugin-details-service` and `stripo-plugin-api-gateway` to the same release: **the details service first, then the gateway**. A gateway from this release does not work with an older details service: the plugin token request (`POST /api/v1/auth`) gets `404` and the editor does not open. The new details service works with an older gateway.
2. The updated `resources/helm/manage_charts.sh` already uses this order. If you keep your own copy of the script or deploy with other tooling, move `"stripo-plugin-details-service"` above `"stripo-plugin-api-gateway"` yourself.
3. To roll back, use the reverse order: the gateway first, then the details service.

Warnings `Plugin details access would be denied once enforced, caller: anonymous` in the `stripo-plugin-details-service` logs are expected and harmless. One line is written per request.

## Update as of November 13, 2026

Applies from **Stripo Plugin V2 release 2.86.2**.

### Key Changes

- Added **browser-pool-service**: a pool of headless Chromium instances that `merge-service` uses to measure the rendered layout of an email on the server (Outlook buttons, block heights, natural image sizes). **Stripo Editor V2 only.** Optional.
- New flag `BLOCKS_PATCH_PLUGINS_ENABLED` on `merge-service` (default `false`). When it is on, changes made through `PUT /coediting/v1/email/document-state` and server-side application of Template Themes get the same automatic adjustments as edits in the editor (responsive images, Outlook buttons, block heights, font links, and others). Some adjustments need `browser-pool-service`.
- **No PostgreSQL database, no Redis, no token.** NATS only, with the same account as `merge-service`.
- Do **not** expose this service via Ingress or HTTPRoute.

### Action Required

Nothing, if you keep `BLOCKS_PATCH_PLUGINS_ENABLED` at its default (`false`).

To turn the flag on, follow [Step 16: Configure Browser Pool](https://github.com/stripoinc/stripo-plugins-helm-example/blob/main/README.md#step-16-configure-browser-pool-for-v2-only). In short:

1. Set the image tag of `browser-pool-service` from release **2.86.2** or newer, and the NATS connection, in `charts/browser-pool-service.yaml`.
2. Uncomment `"browser-pool-service"` in `resources/helm/manage_charts.sh` and deploy. Wait until its pods are ready.
3. Only then set `BLOCKS_PATCH_PLUGINS_ENABLED=true` in the `env` list of `charts/merge-service.yaml` (keep `NODE_OPTIONS` in the list) and run the script again to upgrade `merge-service`.

## Update as of October 19, 2026

Applies from **Stripo Plugin V2 release 2.82.1**. There is no separate initialization flag.

### Key Changes

- Added **stripo-video-metadata-service**. The editor asks it for the thumbnail and the title of a video link. **Stripo Editor V2 only.** Required for the Video block. This is not Play-in-email (`stripo-video-processing-service`).
- Without this service, entering a video link shows **Video not found** and the link is not saved. Pictures already stored in existing emails stay as they are.
- The customer's own YouTube Data API key is required (`video-metadata.youtube.api-key`). Stripo does not supply a shared key for a self-hosted install. While the key is empty the pod does not become ready.
- **No new PostgreSQL database.** Shared **standalone** Redis (not Cluster). The process connects to both the cache client and the rate-limit client.
- Do **not** expose this service via Ingress or HTTPRoute.
- The api-gateway image in release **2.82.1** contains the video-metadata route. Release **2.82.0** already lists `stripo-video-metadata-service`, but its api-gateway image does not forward the request. On 2.82.0 a new video link shows **Video not found**. Upgrade to **2.82.1** (or newer). Do not stay on 2.82.0.

### Action Required

Follow [Step 15: Configure Video link previews](https://github.com/stripoinc/stripo-plugins-helm-example/blob/main/README.md#step-15-configure-video-link-previews-for-v2-only). In short:

1. **Update the Helm repository** — chart `stripo-video-metadata-service` **1.0.0**:

   ```shell
   helm repo update stripo
   ```
2. **Set your YouTube Data API key** in `charts/stripo-video-metadata-service.yaml` (`video-metadata.youtube.api-key`). Set both Redis clients to your Redis. Do not add a database.
3. **Uncomment** `"stripo-video-metadata-service"` in `resources/helm/manage_charts.sh` and deploy. The line stays commented in this repo so an empty key does not stop the rest of the install.
4. **Point the api-gateway at it** and set both image tags from release **2.82.1** or newer (`stripo-plugin-api-gateway` and `stripo-video-metadata-service`). If you already installed **2.82.0**, upgrade to **2.82.1**. The 2.82.0 gateway image does not contain this route.

   ```properties
   service.videometadata.url=http://stripo-video-metadata-service:8080
   ```

   > Easy to miss: the 2.82.0 gateway ignores this property. The pods look healthy and a new video link still shows **Video not found**.
5. Restrict ingress to the api-gateway if the cluster enforces NetworkPolicy (Step 15).

## Update as of October 12, 2026

Applies from **Stripo Plugin V2 release 2.81.0**.

### Key Changes

- Added **stripo-url-validator-service** — URL Checker for Editor V2. The host application opens a mode that sends links and image URLs from the email to this service. Available in **Stripo Editor V2 only**. Optional.
- The feature has **no effect** until the service is deployed, the api-gateway has `service.urlvalidator.url`, and the host application calls `urlLinkValidationApi.openUrlLinkValidationMode()`. Existing installations are not affected until you add it.
- **No new PostgreSQL database.** Shared **standalone** Redis (not Cluster). No token issued by Stripo.
- Google Web Risk runs only when you set your own `web-risk.api-key`. Stripo does not issue this key for a self-hosted install. While the key is empty, dangerous links are reported as clean: the result looks the same as a link that passed the check, not as an unchecked one. URLs are not sent to Google.
- Do **not** expose this service via Ingress or HTTPRoute.
- Editor behavior, the `urlValidation` permission, and the JavaScript API are documented in [URL Checker](https://plugin.stripo.email/editor-configuration/url-checker).

### Action Required

**Nothing to do if you do not need the URL Checker, or if you run Stripo Editor V1 only.**

To enable it, follow [Step 14: Configure URL Checker](https://github.com/stripoinc/stripo-plugins-helm-example/blob/main/README.md#step-14-configure-url-checker-for-v2-only) in the deployment manual. In short:

1. **Update the Helm repository**:

   ```shell
   helm repo update stripo
   ```

2. **Configure** `charts/stripo-url-validator-service.yaml` — both Redis clients. Do not add a database. Set `web-risk.api-key` only if you have your own Google Web Risk key. Without a key, dangerous links are reported as clean. Example file is in this repo. Restrict ingress to the api-gateway if the cluster enforces NetworkPolicy (Step 14).
3. **Deploy the service.** It is listed in the updated `resources/helm/manage_charts.sh` but commented out by default. Uncomment `"stripo-url-validator-service"` after the values from item 2 are set.
4. **Point the api-gateway at it.** Add the property below to `charts/stripo-plugin-api-gateway.yaml`, then upgrade the gateway:

   ```properties
   service.urlvalidator.url=http://stripo-url-validator-service:8080
   ```

   > This step is easy to miss: the property defaults to an empty value, so both pods run and look healthy while the server check fails.
5. **Open the mode from the host application** with `urlLinkValidationApi.openUrlLinkValidationMode()` — only after this service is deployed. There is no initialization flag. See [URL Checker](https://plugin.stripo.email/editor-configuration/url-checker).

## Update as of September 18, 2026

Applies from **Stripo Plugin V2 release 2.78.0**.

### Key Changes

- Added **stripo-video-processing-service** — Play-in-email for the Video block: upload an MP4; the editor generates a poster frame and an animated GIF fallback (play-button overlay). Available in **Stripo Editor V2 only**. Optional.
- Helm chart **1.0.1** sets `service.mode=plugin`, `terminationGracePeriodSeconds: 360`, `DeadlineSeconds: 600`, and the ffmpeg resource floor (2 CPU / 2Gi / ephemeral-storage 1Gi–2Gi).
- The feature has **no effect** until the service is deployed, the api-gateway has `service.video.url`, and the editor is initialized with `playInEmailEnabled: true`. Existing installations are not affected until you add it.
- **No new PostgreSQL database.** Shared **standalone** Redis (not Cluster; job keys `video_job_*`) and `stripo-plugin-documents-service`.
- Upgrade the **whole 2.78.0** plugin release together. Do not mix versions or upgrade in parts.
- Do **not** expose this service via Ingress or HTTPRoute.
- Fixed limits: source MP4 up to 200 MB, result cache 24 hours, job TTL 30 minutes.

### Action Required

**Nothing to do if you do not need Play-in-email, or if you run Stripo Editor V1 only.**

To enable it, follow [Step 13: Configure Play-in-email Video Processing](https://github.com/stripoinc/stripo-plugins-helm-example/blob/main/README.md#step-13-configure-play-in-email-video-processing-for-v2-only) in the deployment manual. In short:

1. **Update the Helm repository** — chart `1.0.1` is required (grace period and plugin-mode default):

   ```shell
   helm repo update stripo
   ```
2. **Configure** `charts/stripo-video-processing-service.yaml` — Redis, `plugin.documents.url`. Do not add a database. Example file is in this repo.
3. **Deploy the service.** It is listed in the updated `resources/helm/manage_charts.sh` but commented out by default. Uncomment `"stripo-video-processing-service"` after the values from item 2 are set.
4. **Point the api-gateway at it** and allow 200 MB uploads. Add the property below to `charts/stripo-plugin-api-gateway.yaml` and set `nginx.ingress.kubernetes.io/proxy-body-size: 201m`, then upgrade the gateway:

   ```properties
   service.video.url=http://stripo-video-processing-service:8080
   ```

   > This step is easy to miss: the property defaults to an empty value, so both pods run and look healthy while Play-in-email requests fail.
5. **Enable the feature in the editor** with init parameter `playInEmailEnabled: true` — only after this service is deployed. See [Initialization Settings](https://plugin.stripo.email/editor-configuration/initialization-settings). Do not set the flag first.

## Update as of September 15, 2026

### Key Changes

- Added **stripo-calendar-link-service** — generates "Add to calendar" links (Google Calendar, Outlook, Apple/ICS, Yahoo) for date-related blocks in the email template. Available in **Stripo Editor V2 only**.
- The service is a thin proxy in front of a Stripo-hosted Calendar Link Generator and therefore requires an access token issued by the Stripo team, per customer.
- The feature has **no effect** until the service is deployed and configured. Existing installations are not affected until you add it.

### Action Required

**Nothing to do if you do not need "Add to calendar" links, or if you run Stripo Editor V1 only.**

To enable it, follow [Step 12: Configure Calendar Link Generator](https://github.com/stripoinc/stripo-plugins-helm-example/blob/main/README.md#step-12-configure-calendar-link-generator-for-v2-only) in the deployment manual. In short:

1. **Update the Helm repository** — the chart is new:

   ```shell
   helm repo update stripo
   ```
2. **Create the database** using the updated `resources/postgres/01_create_databases.sh` (or `01_create_databases_iam.sh` for Aurora PostgreSQL with IAM authentication):

   | Service                        | Database                            | User                  |
   | -------------------------------- | ------------------------------------ | --------------------- |
   | `stripo-calendar-link-service` | `stripo_plugin_local_calendar_link` | `user_calendar_link`  |
3. **Deploy the service.** It is listed in the updated `resources/helm/manage_charts.sh` but commented out by default — uncomment it only after setting the credentials from item 5, because the service does not start without `calendar-link.token`; `charts/stripo-calendar-link-service.yaml` is provided as an example.
4. **Point the api-gateway at it.** Add one property to the `configmap` section of `charts/stripo-plugin-api-gateway.yaml` and upgrade the gateway:

   ```properties
   service.calendarlink.url=http://stripo-calendar-link-service:8080
   ```

   > This step is easy to miss: the property defaults to an empty value, so both pods run and look healthy while every "Add to calendar" request fails.
5. **Request the access token from the Stripo team** and set it as `calendar-link.token` in `charts/stripo-calendar-link-service.yaml`. The service will not start without it.

## Update as of August 26, 2026

### Key Changes

- Added **AI Widgets** for Stripo Editor V2 — an assistant panel where the user configures an interactive block (scratcher, poll and similar) in a chat conversation instead of a form. The feature introduces **two new microservices**:
  - `ui-editor-widgets-registry-service` — stores widget definitions and syncs the shared widget catalog published by Stripo;
  - `convo-core-chat-server` — runs the AI conversation that generates and edits the widget content.
- Both services are internal: the editor reaches them through `stripo-plugin-api-gateway`, which checks the feature entitlement, injects the OpenAI key from the plugin configuration and issues the chat authentication token.
- The AI Assistant in the widgets panel is powered by OpenAI ChatKit, which for security reasons runs only on domains verified by OpenAI. The `firstPartyExtensions.chatkitDomainPublicKey` plugin configuration parameter carries the **domain public key** of your own OpenAI organization, so the assistant can open on the domains where you embed the editor. Unlike `openaiApiKey`, this key is **not a secret**: it is used in the browser only to verify the domain and gives no access to your OpenAI account.
- The feature is **off by default**. Existing installations are not affected until you enable it.

### Action Required

**Nothing to do if you do not need AI Widgets, or if you run Stripo Editor V1 only.** The feature is disabled by default; existing services and configurations keep working unchanged.

To enable AI Widgets, follow [Step 11: Configure AI Widgets](https://github.com/stripoinc/stripo-plugins-helm-example/blob/main/README.md#step-11-configure-ai-widgets-for-v2-only) in the deployment manual. In short:

1. **Update the Helm repository** — both charts are new:

   ```shell
   helm repo update stripo
   ```
2. **Create two databases** using the updated `resources/postgres/01_create_databases.sh` (or `01_create_databases_iam.sh` for Aurora PostgreSQL with IAM authentication):

   | Service                              | Database                                   | User                       |
   | ------------------------------------ | ------------------------------------------ | -------------------------- |
   | `ui-editor-widgets-registry-service` | `stripo_plugin_local_widgets_registry`     | `user_widgets_registry`    |
   | `convo-core-chat-server`             | `stripo_plugin_local_widgets_chat_history` | `user_widgets_chat_history` |

   Both services migrate their own schema on startup (Flyway and Alembic respectively), so the database user needs `CREATE` on the `public` schema. If you use Aurora with IAM authentication, add `user_widgets_registry` and `user_widgets_chat_history` to the `rds-db:connect` policy from the [March 06, 2026 update](#update-as-of-march-06-2026).
3. **Deploy both services.** They are already part of the updated `resources/helm/manage_charts.sh`; `charts/ui-editor-widgets-registry-service.yaml` and `charts/convo-core-chat-server.yaml` are provided as examples.
4. **Point the api-gateway at them.** Add two properties to the `configmap` section of `charts/stripo-plugin-api-gateway.yaml` and upgrade the gateway:

   ```properties
   service.widgetsregistry.url=http://ui-editor-widgets-registry-service:8080
   service.convo.url=http://convo-core-chat-server:8000
   ```

   > This step is easy to miss: both properties default to an empty value, so the pods run and look healthy while every widget request fails.
5. **Request a shared widgets API key from the Stripo team** and set it as `shared.modules.auth.client.api-key` in `charts/ui-editor-widgets-registry-service.yaml`. The widget catalog is maintained by Stripo and pulled into your installation by a background sync; without the key the panel opens with an empty list. Stripo registers your installation on their side — you do not insert anything into your own database.
6. **Generate the OpenAI domain public key** in your OpenAI organization:

   1. Open the [Domain allowlist](https://platform.openai.com/settings/organization/security/domain-allowlist) page (Settings → Security → Domain allowlist).
   2. Add every domain where the editor with the plugin is embedded, including test and staging domains.
   3. Copy the generated public key — it starts with `domain_pk_`.

   > **Warning:** without a valid key, the AI Assistant won't open in the widgets panel on your domain. Widgets already added to sent emails keep working.
7. **Enable the feature for your plugin** in the `config` JSON of the `plugins` table (`stripo-plugin-details-service` database, `stripo_plugin_local_plugin_details`):

   ```json
   {
     ...,
     "firstPartyExtensions": {
       "widgetsEnabled": true,
       "openaiApiKey": "YOUR_OPEN_AI_API_KEY",
       "chatkitDomainPublicKey": "YOUR_DOMAIN_PUBLIC_KEY"
     }
   }
   ```

   You can apply all three values with the following SQL (the `config` column stores JSON as text, so it is cast to `jsonb` and back; existing `firstPartyExtensions` keys are preserved):

   ```sql
   UPDATE plugins
   SET config = (
       config::jsonb || jsonb_build_object(
           'firstPartyExtensions',
           COALESCE(config::jsonb -> 'firstPartyExtensions', '{}'::jsonb) || jsonb_build_object(
               'widgetsEnabled', true,
               'openaiApiKey', 'YOUR_OPEN_AI_API_KEY',
               'chatkitDomainPublicKey', 'YOUR_DOMAIN_PUBLIC_KEY'
           )
       )
   )::text
   WHERE plugin_id = 'YOUR_PLUGIN_ID';
   ```

   The gateway reads the plugin configuration on every request, so the change applies without a restart.
8. **Allow long-lived streaming responses on the ingress.** The AI answer is streamed as Server-Sent Events and can take several minutes, while NGINX Ingress buffers responses and closes idle connections after 60 seconds by default. Add to the `stripo-plugin-api-gateway` ingress annotations:

   ```yaml
   nginx.ingress.kubernetes.io/proxy-buffering: "off"
   nginx.ingress.kubernetes.io/proxy-read-timeout: "310"
   ```
9. **If you host the editor static files on your own CDN**, copy the new `fpe/widgets/loader.js` bundle next to `UIEditor.js` — the editor resolves it relative to the editor script. Additionally, the chat interface loads from `https://cdn.platform.openai.com` and runs only on domains from your OpenAI domain allowlist (step 6): allow that host in your Content Security Policy and make sure every domain where the editor is embedded is in the allowlist.


## Update as of August 03, 2026

### Key Changes

- The current `coediting-core-service` release contains database schema migrations (11–19). One of them alters the large `models` table and **can take a long time** on installations with a lot of data. If the migration does not finish before the pod is restarted or killed, the service is left in a broken migration state and will not start.
- New performance tuning options for large emails: NATS large-message offload via Object Storage and server-side patch compaction frequency (see [Editor performance for large emails](#editor-performance-for-large-emails)).

### Action Required

#### Long-running schema migration in coediting-core-service

**Why this matters.** `coediting-core-service` applies schema migrations automatically at startup. Migration 11 runs `ALTER TABLE models ADD COLUMN theme_id ..., theme_version ...` plus an index — on a large `models` table this can run for a long time. If the pod is killed before the migration completes (startup/readiness timeout):

- the `ALTER` keeps running inside the database even though the pod is gone;
- `golang-migrate` leaves `schema_migrations` with `dirty = true`;
- the service will not become ready again, and **pod restarts do not heal the dirty state** — the environment stays down until you intervene manually.

**Recommended upgrade procedure (before the release):**

1. Verify the current migration state — the script assumes the previous release is fully applied:

   ```sql
   SELECT version, dirty FROM schema_migrations;
   ```

   The result must be `version = 10, dirty = 0`. If the version is lower, upgrade to the previous release first (or apply the missing migrations manually) — the script below unconditionally sets `version = 19`, so running it on an older schema would mark the skipped migrations as applied without executing them. If `dirty = 1`, resolve the dirty state first (see "Recovery: the automatic migration already failed" below).
2. Run the SQL script below manually against the `coediting-core-service` database and wait for it to complete. It contains all migrations of this release (11–19) and finishes by marking them as applied in `schema_migrations`, so the automatic migration at startup becomes a no-op.
3. Upgrade the environment as usual.

> Running the script against a live installation is safe: all added columns have defaults and do not affect running pods.

> **Important:** the migration SQL does not use `IF NOT EXISTS`. Run the manual script **either completely or not at all**, and only before the automatic migration has been attempted. If you apply the schema changes manually but do not update `schema_migrations`, the service will retry migration 11 at startup, fail with a duplicate column/index error, and end up in the dirty state described below.

> **TiDB only:** the script below uses TiDB-specific syntax (`PRIMARY KEY ... NONCLUSTERED`) and will not run on plain MySQL. It matches the TiDB migration set of `coediting-core-service` — the one used by Stripo V2 plugins installations, which run on TiDB (see [Prerequisites](../README.md#prerequisites)). Do not run it against any other database flavor.

<details>
<summary>Manual migration script (migrations 11–19, TiDB only)</summary>

```sql
-- Migration 11
CREATE TABLE themes (
    id VARCHAR(36) NOT NULL PRIMARY KEY NONCLUSTERED,
    name VARCHAR(100) NOT NULL,
    val JSON NOT NULL,
    version BIGINT NOT NULL,
    updated_at TIMESTAMP(6) NOT NULL,
    INDEX idx_themes_updated_at (updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE theme_keys (
    theme_id VARCHAR(36) NOT NULL,
    `key` VARCHAR(255) NOT NULL,
    PRIMARY KEY (theme_id, `key`) NONCLUSTERED,
    INDEX idx_theme_keys_key (`key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE models
    ADD COLUMN theme_id VARCHAR(36),
    ADD COLUMN theme_version BIGINT;

ALTER TABLE models
    ADD INDEX idx_models_theme (theme_id);


-- Migration 12
ALTER TABLE themes
    ADD COLUMN preview TEXT NULL;


-- Migration 13
CREATE TABLE template_theme_quota_locks (
    key_prefix VARCHAR(255) NOT NULL PRIMARY KEY NONCLUSTERED
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;


-- Migration 14
CREATE TABLE model_patch_revisions (
    model_id VARCHAR(255) NOT NULL PRIMARY KEY,
    revision BIGINT UNSIGNED NOT NULL DEFAULT 0
);

CREATE TABLE copilot_patch_outbox (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    operation_id VARCHAR(36) NOT NULL,
    model_id VARCHAR(255) NOT NULL,
    payload LONGBLOB NOT NULL,
    patch_originated_at TIMESTAMP(6) NOT NULL,
    created_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    available_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    lease_owner VARCHAR(255),
    lease_until TIMESTAMP(6),
    attempt_count INT NOT NULL DEFAULT 0,
    published_at TIMESTAMP(6),
    replicas_repaired_at TIMESTAMP(6),
    failed_at TIMESTAMP(6),
    failure_reason VARCHAR(1024),
    UNIQUE INDEX uq_copilot_patch_outbox_operation (operation_id),
    INDEX idx_copilot_patch_outbox_available (
        available_at,
        lease_until,
        created_at
    )
);

CREATE TABLE copilot_patch_replica_receipts (
    operation_id VARCHAR(36) NOT NULL PRIMARY KEY,
    model_id VARCHAR(255) NOT NULL,
    applied_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    completed_at TIMESTAMP(6),
    INDEX idx_copilot_patch_replica_receipts_model (model_id),
    INDEX idx_copilot_patch_replica_receipts_completed (completed_at)
);


-- Migration 15
CREATE INDEX idx_copilot_patch_outbox_model
    ON copilot_patch_outbox (model_id);


-- Migration 16
CREATE TABLE copilot_patch_replica_receipts_v2 (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    operation_id VARCHAR(36) NOT NULL,
    model_id VARCHAR(255) NOT NULL,
    applied_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    completed_at TIMESTAMP(6),
    UNIQUE INDEX uq_copilot_patch_replica_receipts_operation (operation_id),
    INDEX idx_copilot_patch_replica_receipts_model (model_id),
    INDEX idx_copilot_patch_replica_receipts_completed (completed_at)
);

INSERT INTO copilot_patch_replica_receipts_v2 (
    operation_id,
    model_id,
    applied_at,
    completed_at
)
SELECT
    operation_id,
    model_id,
    applied_at,
    completed_at
FROM copilot_patch_replica_receipts;

RENAME TABLE
    copilot_patch_replica_receipts
        TO copilot_patch_replica_receipts_common_handle,
    copilot_patch_replica_receipts_v2
        TO copilot_patch_replica_receipts;

DROP TABLE copilot_patch_replica_receipts_common_handle;


-- Migration 17
CREATE TABLE copilot_patch_commit_ledger (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    operation_id VARCHAR(36) NOT NULL,
    model_id VARCHAR(255) NOT NULL,
    expected_revision BIGINT UNSIGNED NOT NULL,
    payload_sha256 BINARY(32) NOT NULL,
    committed_at TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    UNIQUE INDEX uq_copilot_patch_commit_ledger_operation (operation_id),
    INDEX idx_copilot_patch_commit_ledger_model (model_id)
);


-- Migration 18
CREATE INDEX idx_copilot_patch_outbox_lease_owner
    ON copilot_patch_outbox (lease_owner);


-- Migration 19
ALTER TABLE patches
    ADD COLUMN name VARCHAR(60) NULL;

CREATE TABLE patch_tags (
    model_id VARCHAR(255) NOT NULL,
    patch_id VARCHAR(36) NOT NULL,
    position INT UNSIGNED NOT NULL,
    tag VARCHAR(60) NOT NULL,
    PRIMARY KEY (model_id, patch_id, position) NONCLUSTERED,
    INDEX idx_patch_tags_model_tag (model_id, tag, patch_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;


-- Mark whole bundle as successfully applied
UPDATE schema_migrations
SET version = 19,
    dirty = FALSE;
```

</details>

**Recovery: the automatic migration already failed.**

1. **Wait for the running migration to finish inside the database.** Even if the pod was killed by a timeout, the started `ALTER TABLE` keeps running in the database. Do not restart the migration on top of it.
2. Check the service logs to find which migration failed and confirm its statements actually completed. (So far each migration file has no critical mid-file failure points — the index creation goes last — but verify against the logs for your case.)
3. In the `schema_migrations` table set `dirty` to `false` and **do not change** `version`. The library writes the version of the migration it is about to run *before* executing it, so after a failure `version` already points at the failed migration (e.g. `version = 11, dirty = TRUE`); clearing the flag marks it as applied, and the next run continues from the following one:

   ```sql
   UPDATE schema_migrations SET dirty = FALSE;
   ```

   > Only do this after confirming in step 2 that the failed migration's statements actually completed. If they did not, finish them manually first (using the corresponding part of the script above) — clearing `dirty` alone would mark a half-applied migration as applied.
4. Re-run the environment upgrade. The remaining migrations will be applied automatically.

#### Editor performance for large emails

Large emails with many accumulated (non-compacted) patches open slowly and, in the worst case, hit the NATS message size limit: `merge-service` successfully merges the patches, but its reply is too large to deliver, `coediting-core-service` waits for a 10-minute timeout, and the email keeps opening slowly with patches accumulating further. Three settings work together to prevent this:

1. **NATS `max_payload` = 32 MiB** — already covered in the deployment manual, see [Prerequisites → NATS](https://github.com/stripoinc/stripo-plugins-helm-example/blob/main/README.md#prerequisites). Remember to restart or reconnect `merge-service` and `coediting-core-service` after changing it: NATS clients cache the limit from the connection handshake.
2. **`settings.nats.maxPayloadSizeToIncludeInMsg: "31457280"`** (30 MiB) — enables offloading of oversized NATS messages through Object Storage instead of sending them inline. Set it on **both** `merge-service` **and** `coediting-core-service` (`charts/merge-service.yaml` and `charts/coediting-core-service.yaml`). Each service uses its own threshold, so the values do not have to match, but we recommend the same value on both. Each one must be greater than `0` and lower than the NATS `max_payload` (the 32 MiB / 30 MiB pair above), and both services must use the same object store bucket (they do by default). Rendered as the `NATS_MAX_PAYLOAD_SIZE_TO_INCLUDE_IN_MSG` environment variable; requires chart version 1.3.1+.
3. **`settings.numberOfPatchesToStartCompaction`** — a `coediting-core-service` setting (`charts/coediting-core-service.yaml`) that controls how many accumulated patches trigger server-side model compaction. The service default is `100`, which lets emails accumulate hundreds of non-compacted patches and makes them open for tens of seconds. Recommended value: **20** — a lower value means more frequent compaction and faster email opening. Rendered as the `NUMBER_OF_PATCHES_TO_START_COMPACTION` environment variable; requires chart version 1.3.1+.

**If problematic emails already exist** (patches accumulated while the NATS limit was being hit): temporarily increase `merge-service` memory resources, open each affected email to trigger compaction (opening an email is also a compaction trigger; re-check after ~15 minutes), then scale the resources back down.

## Update as of July 31, 2026

### Key Changes

- Added support for **AWS Aurora MySQL** as an alternative to TiDB for `coediting-core-service` (Stripo Editor V2 only).
  - The backend is selected with a single `settings.dbType` value in `charts/coediting-core-service.yaml` (`TiDB` or `AuroraMySQL`).
  - The Helm chart now mounts the Amazon RDS CA bundle automatically when Aurora is selected, so no manual Deployment patching is needed for TLS.

### Action Required

- **Nothing to do if you stay on TiDB.** Existing installations keep working unchanged. If `settings.dbType` is absent, the rendered Deployment is identical to previous chart versions. If you set it to `TiDB` explicitly, the same `TIDB_*` connection variables are rendered plus the service level `DB_READ_TARGET` and `DB_WRITE_TARGETS`, which does not change how the service behaves.
- If you want to move `coediting-core-service` to Aurora MySQL, follow [Use AWS Aurora MySQL instead of TiDB](https://github.com/stripoinc/stripo-plugins-helm-example/blob/main/README.md#use-aws-aurora-mysql-instead-of-tidb-optional) in the deployment manual. In short:
  1. Create an Aurora MySQL 8.0+ cluster with `utf8mb4` / `utf8mb4_unicode_ci` and `max_allowed_packet = 268435456`.
  2. Create the database and a user with schema-level privileges.
  3. Create the RDS CA ConfigMap in your namespace:
    ```shell
    curl -o global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
    kubectl create configmap coediting-core-service-rds-ca -n <namespace> --from-file=global-bundle.pem
    ```
  4. Set `settings.dbType` to `AuroraMySQL` and fill in the `settings.auroraMysql` block, including `tls.caBundleConfigMap`.
  5. Upgrade the service and verify that the pod has `DB_READ_TARGET=AuroraMySQL` and no `TIDB_*` variables.

  > **Important:** switching the target does not copy existing data. Templates already stored in TiDB will not be available in Aurora. Contact the Stripo team to plan the data migration before switching a live installation.

## Update as of March 06, 2026

### Key Changes

- Added support for **AWS Aurora PostgreSQL** with **IAM authentication** as an alternative to the default local PostgreSQL.
  - All plugin microservices can now connect to Aurora PostgreSQL using IAM-based authentication (no passwords required).
  - A new database initialization script `01_create_databases_iam.sh` has been added to automate the setup of databases, users, and IAM roles on Aurora.

### [Action Required](http://stripoemail.com/)

- If you want to use Aurora PostgreSQL with IAM authentication:
**Affected services** (require ConfigMap + Deployment changes):
  - `ai-service`
  - `countdowntimer`
  - `stripe-html-gen-service`
  - `stripo-plugin-custom-blocks-service`
  - `stripo-plugin-details-service`
  - `stripo-plugin-documents-service`
  - `stripo-plugin-drafts-service`
  - `stripo-plugin-image-bank-service`
  - `stripo-plugin-statistics-service`
  - `stripo-security-service`
  - `stripo-timer-api`
  1. Create an Aurora PostgreSQL cluster with **IAM authentication enabled**.
  2. Create an IAM user and attach a policy with `rds-db:connect` permission for each database user.
    Save the following JSON to `policy.json`, replacing `<region>`, `<account-id>`, and `<cluster-resource-id>` with your values:
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [{
        "Effect": "Allow",
        "Action": "rds-db:connect",
        "Resource": [
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_ai_service",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_bank_images",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_countdowntimer",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_custom_blocks",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_documents",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_drafts",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_html_gen",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_plugin_details",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_plugin_stats",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_securitydb",
          "arn:aws:rds-db:<region>:<account-id>:dbuser:<cluster-resource-id>/user_timers"
        ]
      }]
    }
    ```
    Then run:
    > **Save the `create-access-key` output** — `AccessKeyId` and `SecretAccessKey` are shown only once and are needed in step 4.
  3. Run `resources/postgres/01_create_databases_iam.sh` to create databases and IAM-enabled users.
    Prerequisites: machine with network access to Aurora and `psql` installed.
     Required environment variables:
    - `PGHOST` — Aurora cluster writer endpoint
    - `PGPASSWORD` — Aurora master password
    - `CLUSTER_RESOURCE_ID` — from step 2
    - `AWS_ACCOUNT` — AWS account ID
    - `AWS_REGION` — AWS region (optional, defaults to `eu-west-1`)
     Example:
  4. Create a Kubernetes secret with AWS credentials for IAM token generation:
    ```shell
     kubectl create secret generic aurora-db-credentials -n <namespace> \
       --from-literal=access-key-id=<AWS_ACCESS_KEY_ID> \
       --from-literal=secret-access-key=<AWS_SECRET_ACCESS_KEY>
    ```
  5. Download the Amazon RDS CA bundle and create a ConfigMap (required for SSL certificate verification by `countdowntimer`):
    ```shell
     curl -o global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
     kubectl create configmap rds-ca-bundle -n <namespace> --from-file=global-bundle.pem
    ```
    > This is the official AWS RDS root CA certificate bundle. It is used by `countdowntimer` to verify the Aurora server certificate when `DB_SSL_MODE: verify-full`.
  6. Update each service ConfigMap to point to Aurora with IAM settings.
    > **Note:** Skip `countdowntimer` here — it uses a different config format (see step 8).
    >  Database and user mapping (from `01_create_databases_iam.sh`):

    | Service                             | Database                           | Username            |
    | ----------------------------------- | ---------------------------------- | ------------------- |
    | ai-service                          | ai_service                         | user_ai_service     |
    | stripe-html-gen-service             | stripo_plugin_local_html_gen       | user_html_gen       |
    | stripo-plugin-custom-blocks-service | stripo_plugin_local_custom_blocks  | user_custom_blocks  |
    | stripo-plugin-details-service       | stripo_plugin_local_plugin_details | user_plugin_details |
    | stripo-plugin-documents-service     | stripo_plugin_local_documents      | user_documents      |
    | stripo-plugin-drafts-service        | stripo_plugin_local_drafts         | user_drafts         |
    | stripo-plugin-image-bank-service    | stripo_plugin_local_bank_images    | user_bank_images    |
    | stripo-plugin-statistics-service    | stripo_plugin_local_plugin_stats   | user_plugin_stats   |
    | stripo-security-service             | stripo_plugin_local_securitydb     | user_securitydb     |
    | stripo-timer-api                    | stripo_plugin_local_timers         | user_timers         |

    ConfigMap properties (add or replace in `application.properties`):
    ```properties
    spring.datasource.url=jdbc:postgresql://<aurora-endpoint>:5432/<database>?sslmode=require
    spring.datasource.username=<user>
    spring.datasource.password=
    stripo.aurora.enabled=true
    stripo.aurora.region=<aws-region>
    ```
    Use the table above for `<database>` and `<user>` values (e.g. for `stripe-html-gen-service`: database `stripo_plugin_local_html_gen`, user `user_html_gen`).
    > **Important:** Each property must be on its **own line**. Do not combine multiple properties on one line.
    > `spring.datasource.password` must be **empty** — the IAM token is generated at runtime.
    > If your ConfigMap contains both `application.properties` and `base.properties`, **both files must be synchronized** — `application.properties` overrides `base.properties`.
  7. Add AWS environment variables to each service Deployment (excluding `countdowntimer`):
    ```yaml
     env:
       - name: AWS_ACCESS_KEY_ID
         valueFrom:
           secretKeyRef:
             name: aurora-db-credentials
             key: access-key-id
       - name: AWS_SECRET_ACCESS_KEY
         valueFrom:
           secretKeyRef:
             name: aurora-db-credentials
             key: secret-access-key
       - name: AWS_REGION
         value: "<aws-region>"
    ```
  8. Configure `countdowntimer` — see [countdowntimer Aurora setup](#countdowntimer-aurora-setup) below.
  9. Restart all affected services and verify:
    - **Java/Spring services** — logs should contain:
    - **countdowntimer** — pod starts without errors; no `ConnectionRefusedError` or `KeyError` in logs.

### Countdowntimer Aurora Setup

The `countdowntimer` microservice requires extra steps for Aurora IAM authentication:

1. Update `config.yaml` in the ConfigMap:
  ```yaml
   DB_HOST: <aurora-endpoint>
   DB_PORT: 5432
   DB_NAME: countdowntimer
   DB_USER: user_countdowntimer
   DB_PASSWORD: unused_iam_override
   DB_USE_IAM: true
   DB_SSL_MODE: verify-full
   DB_SSL_CA_PATH: /usr/local/countdowntimer/certs/global-bundle.pem
   HOST: <your-external-hostname>
  ```
  > **Note:** `DB_PASSWORD` must be set to any non-empty value due to a known code limitation.
  > `HOST` must be set to your **external** hostname used to access the plugin (e.g., `plugins.example.com`). This is used for generating GIF image URLs.
2. Add environment variables and mount the CA bundle in the Deployment:
  ```yaml
   env:
     - name: AURORA_ENABLED
       value: "true"
     - name: AWS_REGION
       value: "<aws-region>"
     - name: AWS_ACCESS_KEY_ID
       valueFrom:
         secretKeyRef:
           name: aurora-db-credentials
           key: access-key-id
     - name: AWS_SECRET_ACCESS_KEY
       valueFrom:
         secretKeyRef:
           name: aurora-db-credentials
           key: secret-access-key

   volumeMounts:
     - name: rds-ca-bundle
       mountPath: /usr/local/countdowntimer/certs/global-bundle.pem
       subPath: global-bundle.pem

   volumes:
     - name: rds-ca-bundle
       configMap:
         name: rds-ca-bundle
  ```

## Update as of February 19, 2026

### Key Changes

- Hardened `emple-ui` security:
  - Container now runs as a non-root user (`app` user instead of `root`).
  - Changed the container port from 80 to 8080.

### Action Required

- **Update Helm repository**:

```shell
helm repo update stripo
```

- If you maintain a custom configuration for `emple-ui`, please update it as follows:
  - The container now listens on port 8080 instead of 80. Ensure the `containerPort` in your deployment is set to 8080.
  - Optionally, enforce non-root execution at the Kubernetes level by adding `securityContext.runAsNonRoot: true` to your deployment configuration.

## Update as of September 26, 2025

### Key Changes

- Hardened `countdowntimer` security. Added support to run the microservice as a non‑root user via `securityContext.runAsUser: 1000`.

### Action Required

- **Update Helm repository**:

```shell
helm repo update stripo
```

- If you maintain a custom configuration for `countdowntimer`, please update it as follows:
  - Change the `ClusterIP` service port from 80 to 8080.
  - In the `stripo-timer-api` ConfigMap, update the `timer.url` property to `http://countdowntimer:8080/api/` to match the new port.

## Update as of October 25, 2024

### Helm Charts

- **Logstash Configuration:**
  - Relocated the Logstash section from the `ENV` section to the `settings` section, providing a more organized configuration structure.
- **Kubernetes Resources:**
  - Updated the default resource requests and limits for Kubernetes to optimize performance and ensure efficient resource utilization.

## Update as of October 09, 2024

We are excited to announce significant improvements and a comprehensive refactoring of all Helm charts and related documentation.

### Key Changes

- Comprehensive refactoring of all Helm charts.
- Updated and enhanced documentation.

### Action Required

1. **Review Documentation**: Please read the updated `README.md` to understand the changes.
2. **Sync Your Deployment**: Align your deployment with the provided Helm examples.
3. **Update Helm Repository**: Execute the following command to update your Helm repository:
  ```shell
    helm repo update stripo
  ```

## Upgrade to Version 1.125.0

New settings have been added to limit the length of the `html` and `css` fields in requests to the `stripe-html-cleaner-service` via the `/compress` method:

- `email.validation.css-max-size` = 5000000
- `email.validation.html-max-size` = 9000000

## Upgrade to Version 1.104.0

The following settings have been added to restrict requests to only allowed domains in the `stripe-html-cleaner-service` via the `/compress` method:

- `app.cors.allowedOrigins` = *

## Upgrade to Version 1.97.0

Docker images have been moved to the **stripo** organization on Docker Hub.

### Action Required

1. Run `update_all.sh` to update the Helm repository.

## Upgrade to Version 1.95.0

### Action Required

1. Verify the `jwt.secret.apiKeyV3` property of the `stripo-plugin-api-gateway`. Ensure the value is at least 64 symbols.

## Upgrade to Version 1.84.0

Support for different metrics has been added on port 8081:

- Liveness probe: [http://localhost:8081/actuator/health/liveness](http://localhost:8081/actuator/health/liveness)
- Readiness probes: [http://localhost:8081/actuator/health/readiness](http://localhost:8081/actuator/health/readiness)
- Prometheus metrics: [http://localhost:8081/actuator/prometheus](http://localhost:8081/actuator/prometheus)

### Action Required

1. Run `update_all.sh` to update the Helm repository.

## Upgrade to Version 1.83.0

### Redis Service

A new microservice, **redis**, has been added to support the Rate Limits feature.

### Action Required

1. Use `redis.yaml` as an example of the service configuration and create your own configuration.
2. Run the `install_all.sh` script to deploy the microservice.

### Rate Limit Feature

Settings have been added to limit the number of requests from a single IP in the `plugin-api-gateway` settings:

- `rate.limit.publicRules` = [{"limit":10000,"durationSecond":60},{"limit":100000,"durationSecond":3600}] - rules for limiting the number of requests within specified periods. Example: 10,000 requests per minute and 100,000 requests per hour.
- `rate.limit.enabled` = true - a flag indicating whether the limitations should be applied.
- `redisson.url` = redis://redis:6379 - the path to Redis if `rate.limit.enabled=true`.
- `redisson.password` = test - the password for the Redis database.
- `redisson.authorized` = true - indicates whether authorization to Redis is required.

### Action Required

Update your config map section in `stripo-plugin-api-gateway.yaml` to enable this feature.

## Upgrade to Version 1.81.0

### AI Feature

A new microservice, **ai-service**, has been added to support the AI assistant feature.

### Action Required

1. Modify the `configmap` section of `stripo-plugin-api-gateway.yaml`.
2. Add the property: `service.ai.url=http://ai-service:8080`.
3. Use `ai-service.yaml` as an example of the service configuration and create your own configuration.
4. Run `install_all.sh` script to deploy the microservice.

To enable AI feature, modify the `stripo_plugin_local_plugin_details` database, `plugins` table, `config` cell. This cell contains JSON with the plugin configuration; you need to add:

```json
{
  ...,
  "ai": {
    "openAiApiKey": "YOUR_OPEN_AI_API_KEY",
    "textBlockAiEnabled": true,
    "smartModuleAiEnabled": true
  }
}
```

### Speed Up Microservice Startup Time

### Action Required

1. Remove the environment variables `LOGSTASH_HOST` and `LOGSTASH_PORT` from the env section in your `.yaml` files.
  This is relevant if you do not use Logstash as a logs collector.

