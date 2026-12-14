<p align="center">
  <a href="https://corbie.sh/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.webp">
      <img src=".github/readme/hero-light.webp" width="100%" alt="Corbie — An open source alternative to Amazon SES.">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Send and receive email over SMTP. Route each message with Lua.</strong><br>
  Your app can pull incoming mail and delivery events even behind a firewall.
</p>

<p align="center">
  <a href="docs/concepts/start-here/quickstart.md"><img src=".github/readme/send.svg" alt="Send your first email"></a>
  <a href="#run-locally"><img src=".github/readme/local.svg" alt="Run locally"></a>
  <a href="https://corbie.sh/docs/"><img src=".github/readme/docs.svg" alt="Read the docs"></a>
</p>

<p align="center">
  <sub>Pre-release · Interfaces may change · <a href="LICENSE">AGPL-3.0</a></sub>
</p>

## How mail moves through Corbie

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/flow-dark.webp">
  <img src=".github/readme/flow-light.webp" width="100%" alt="Corbie routes mail according to workspace settings. Outcomes include S3 archiving, event streaming, auto-replies (shown active), and delivery to recipients.">
</picture>

<p align="center">
  Submit mail from your app on port 587 or receive it for your domain on port 25.<br>
  Corbie handles DKIM signing, IP warmup, throttling, bounces, complaints, and suppressions.
</p>

## Route an incoming invoice

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/scripts-dark.webp">
  <img src=".github/readme/scripts-light.webp" width="100%" alt="Jev classifies invoice #4821 as billing mail. The script forwards a copy to the billing team and archives the original.">
</picture>

<p align="center">
  A vendor sends an invoice to a shared inbox. A <a href="docs/concepts/routing-and-actions/routing-scripts.md">routing script</a> asks an external classifier, Jev,<br>
  what kind of mail arrived, then forwards a copy to Finance and saves one in S3.
</p>

<details>
<summary><strong>Try a simpler Lua script that routes by recipient address</strong></summary>

Suppose your finance team wants a copy of every invoice in S3 while continuing to use its usual
mailbox. This inbound script archives mail addressed to `billing@example.com` and relays all mail
to your existing server.

```lua
local deps = { storage = { "invoices" }, relay = { "mailhub" } }

function handle(mail, corbie)
  if mail.envelope.rcpt == "billing@example.com" then
    corbie.archive:s3{ ref = "invoices", key = mail.message.ref .. ".eml" }
  end
  return corbie.relay:smtp{ ref = "mailhub" }
end
```

Replace `invoices` and `mailhub` with the names of your workspace’s storage integration and SMTP
relay. The [routing guide](docs/concepts/routing-and-actions/routing-scripts.md) shows how to use
authentication results, spam verdicts, or a decision from your own service in the same script.

</details>

## What happens when delivery has to wait?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/attempts-dark.webp">
  <img src=".github/readme/attempts-light.webp" width="100%" alt="Corbie queues a message with a 250 reply. The receiving server returns 451 on the first attempt and 250 on retry.">
</picture>

<p align="center">
  The first <code>250</code> tells your app that Corbie has queued the message.<br>
  If the receiving server replies <code>451</code>, Corbie retries. The second <code>250</code> means that server accepted it.
</p>

### Follow each attempt

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/stream-dark.webp">
  <img src=".github/readme/stream-light.webp" width="100%" alt="A queue of received, delivered, and deferred events waits for an app that has acknowledged 1,041 events.">
</picture>

<p align="center">
  Your worker pulls events over a <a href="docs/concepts/webhooks-and-events/client-notification-stream.md">WebSocket</a> and acknowledges each one after processing it.<br>
  If the worker stops mid-task, Corbie can redeliver the event within 24 hours.<br>
  Signed links let your app fetch the original <code>.eml</code>, including attachments.
</p>

### Spot delivery trends

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/analytics-dark.webp">
  <img src=".github/readme/analytics-light.webp" width="100%" alt="Example week with 11,764 deliveries and 312 deferrals. Deliveries peak on Friday and deferrals on Saturday.">
</picture>

<p align="center">
  Deferrals peaked on Saturday. Was one provider responsible?<br>
  Use the <a href="docs/concepts/deliverability/analytics.md">mail analytics API</a> to break down deferrals by recipient domain or SMTP response code.
</p>

## Run locally

You need the Go toolchain pinned in [`go.mod`](go.mod), `make`, and Docker or Podman for the
integration tests and images. `make generate` installs the remaining pinned tools it needs.

```sh
make generate   # generated code and the routing-script sandbox; needed after a fresh checkout
make build      # builds bin/corbie
make test       # unit tests with the race detector
```

`make dev-up` runs the whole platform on a local k3d cluster, with a simulated outside world for DNS
and delivery. [`deploy/local/README.md`](deploy/local/README.md) lists what it needs and how to use
it. `make help` lists every target.

### Under the hood

Each workspace has its own domains, listeners, credentials, scripts, and sender reputation.
The [control-plane API](openapi/) manages these resources.

Every service is a subcommand of one binary, `corbie`: the control plane, the MTA, submission, the
edge agent, and the workers that turn outcomes into events, archive copies, and feedback. They
share PostgreSQL for configuration, NATS JetStream for the mail spool and events, ClickHouse for the
mail ledger, and OpenBao for secrets.

[`ARCHITECTURE.md`](ARCHITECTURE.md) is the map of the code: what each package does and which way
dependencies point. [`docs/design/delivery.md`](docs/design/delivery.md) describes the mail path.

<details>
<summary><strong>Container images and signature verification</strong></summary>

Each commit to `main` publishes `ghcr.io/synqronlabs/corbie:main` for linux/amd64 and linux/arm64,
and each release tags that image with its version (`v0.3.0`, …) and `latest`. Images carry an
SBOM and provenance and are signed by [`.github/workflows/image.yml`](.github/workflows/image.yml).
Verify an image before running it:

```sh
cosign verify ghcr.io/synqronlabs/corbie:<tag> \
  --certificate-identity-regexp '^https://github.com/synqronlabs/corbie/\.github/workflows/image\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

</details>

## Explore the project

| I want to… | Start here |
| --- | --- |
| Integrate an app | [Official SDKs](docs/README.md) · [Sending guides](docs/guides/README.md) |
| Write a routing script | [Facts, effects, helpers, and limits](docs/reference/routing-scripts.md) |
| Understand delivery | [SMTP extensions](docs/concepts/sending-and-receiving/smtp-extensions.md) · [Deliverability](docs/concepts/deliverability/README.md) |
| Contribute a change | [Contributing](CONTRIBUTING.md) · [Code conventions](docs/style.md) |

Report vulnerabilities privately through the [security policy](SECURITY.md).

Corbie is licensed under the [GNU Affero General Public License, version 3](LICENSE).
