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
  <a href="docs/concepts/start-here/quickstart.md"><strong>Send your first email</strong></a> ·
  <a href="#run-locally"><strong>Run locally</strong></a> ·
  <a href="https://corbie.sh/docs/"><strong>Read the docs</strong></a>
</p>

<p align="center">
  <sub>Pre-release · Interfaces may change · <a href="LICENSE">AGPL-3.0</a></sub>
</p>

## How mail moves through Corbie

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/flow-dark.webp">
  <img src=".github/readme/flow-light.webp" width="100%" alt="Corbie routes mail according to workspace settings. Outcomes include S3 archiving, event streaming, auto-replies (shown active), and delivery to recipients.">
</picture>

- **Send from your app.** Use your existing SMTP client on port 587. Corbie signs mail with DKIM,
  manages IP warmup and throttling, and handles bounces, complaints, and suppressions.
- **Receive mail for your domain.** Point your MX records at Corbie. An inbound listener on port 25
  runs your routing script for each recipient.
- **Follow each delivery.** Pull accepted messages and delivery attempts from a durable
  [event stream](docs/concepts/webhooks-and-events/client-notification-stream.md). Signed links
  let your app fetch the original `.eml`, including attachments.

## Route an incoming invoice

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
