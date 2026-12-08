# Contributing to platform-account

This document is about working on the account platform's code, copy and tests. Read the
[project overview](./README.md) first. The [developer guide](https://a-novel-kit.github.io/stack/)
sets up the workspace and its shared commands.

Every platform shares one architecture: where code goes, how a screen is built, the server and
session rules, copy and translations, and the test suites. Read
[Platforms](https://a-novel-kit.github.io/stack/architecture/platforms) before you change this one.
The [published Storybook](https://a-novel.github.io/platform-account/) shows every screen state.

## What the platform serves

Users of every Agora app manage their account here: the public profile's username and picture, the
password, the email address and its pending change, the devices logged in, the language and the
privacy settings. The platform also serves the pages behind the authentication service's email
links, which create an account, reset a password and confirm a new email. Its shell lists the other
Agora apps.

It is the only platform that asks for a password, and every other Agora app signs people in through
it. Its server also serves each profile picture at `/profile/picture/<id>`, which the other apps load.

## Where code goes

| What you see                                           | Where it lives                                                                                                  |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| A page, as `/account`                                  | `src/routes/(app)/account/+page.svelte`, which only wires the screen                                            |
| What it renders, and its state                         | `screen.svelte` and `controller.svelte.ts` beside it                                                            |
| What it loads and the forms it submits                 | `+page.server.ts` beside it                                                                                     |
| The shell, its rail and the login dialog               | `src/routes/(app)`: its layout, screen, controller, `authentication-panel.svelte` and their helpers             |
| The dialog's form actions                              | `src/routes/(app)/(home)`, whose page redirects `/` to `/account`                                               |
| The authorization endpoint for other platforms         | `src/routes/(app)/authorize/+page.server.ts`                                                                    |
| Email-link pages                                       | `src/routes/(standalone)/ext`, whose `(short-code)` group holds their shared screen, controller and server code |
| Profile pictures                                       | `src/routes/profile/picture/[id]`                                                                               |
| The error page                                         | `src/routes/+error.svelte` and `error-screen.svelte`                                                            |
| Logout and health probes                               | `src/routes/auth/logout`, `src/routes/ping`, `src/routes/healthcheck`                                           |
| Components several routes render                       | `src/lib/ui`                                                                                                    |
| Shared pure logic: forms, return addresses, view types | `src/lib/application`                                                                                           |
| Shared browser adapters: telemetry                     | `src/lib/client`                                                                                                |
| Session, authorization, service calls, downtime        | `src/lib/server`                                                                                                |
| Configuration                                          | `src/env.ts`, `src/lib/server/runtime-config.ts`                                                                |
| Locale per request, tracing                            | `src/hooks.server.ts`, `src/instrumentation.server.ts`                                                          |
| Copy                                                   | `src/lib/i18n/locales/*/common.yaml`, under the key of the screen showing it                                    |
| A journey across pages                                 | `tests/e2e`                                                                                                     |

The account page is the worked example of a screen.

## Protected pages

`/account` is the site's one landing page: `/` redirects there with its query, and the rail lists no
Home. A protected route calls `requireAuthorization` (`src/lib/server/auth/authorization.ts`) in
each of its loads and actions. Without a session, a load redirects with 307 to the login dialog over
`/account`, and a form action with 303. A request that already names a dialog in its `auth` parameter
gets a 401 locked page under that dialog instead. The locked page shows nothing of its own, and its
dialog stays open: it has no close control, and Escape does nothing.

No page may be framed, since any page can open the login dialog. The server hook refuses framing on
every response.

## Signing other platforms in

An app sends the visitor to `/authorize` with an OAuth 2.0 authorization request
([RFC 6749](https://www.rfc-editor.org/rfc/rfc6749#section-4.1), with PKCE). The authentication
service validates the request first. The platform then logs the visitor in if needed, and sends them
back to the app with a one-time code, which the app's server exchanges with the authentication
service.

- The only external redirect is an authorization response, to a redirect URI the authentication
  service matched against its client registry.
- A request the service refuses without naming a redirect URI, such as one from an unknown client,
  shows the error page. Every other outcome, a code or an error, returns to the client.
- Authentication refuses to issue a code for an ended session, even within the five minutes the
  platform trusts a checked session. The visitor then logs in again.

## Email links

The pages under `/ext` complete the links the authentication service emails.

- A GET only parses the link. It never verifies or spends the code, so a prefetch cannot consume it.
- Completion posts to the same URL, then redirects to a result URL without the link's parameters.
- These pages send `Cache-Control: no-store`, `X-Robots-Tag: noindex, nofollow` and
  `Referrer-Policy: strict-origin`. A stricter `no-referrer` would make the browser send
  `Origin: null` on a form post, which SvelteKit's cross-site check refuses.

## Copy

The account platform adds these terms to the shared ones:

| Concept              | English         | French             |
| -------------------- | --------------- | ------------------ |
| The waitlist         | invitation list | liste d’invitation |
| A one-time email URL | link            | lien               |

An email-link page names its closing link for where it leads. A password reset ends on "Log in",
because the reset does not open a session. A dead invitation link offers "Request an invitation",
the only control that names the request so: everywhere else it reads "Register".

## End-to-end journeys

The journeys run the production build against the disposable services of `builds/compose.e2e.yaml`,
and create accounts from real invitation emails. They also replay the essential forms with JavaScript
disabled. One case stops the authentication container to simulate an outage, so the suite runs one
worker at a time.

A local issuer signs the service tokens the authentication service requires, as the cluster does in
production. The authorization journeys sign a stub client in, which the service's registry holds and
`tests/e2e/client.ts` serves.

Install the browser once, then run the suite. It needs ports 4173 to 4175, 4180, 4181, 14100, 14101,
14103, 14104, and 14825 free. With Docker Compose, omit `E2E_CONTAINER_ENGINE`.

```bash
pnpm exec playwright install --with-deps chromium
E2E_CONTAINER_ENGINE=podman pnpm test:e2e
```

A page load that fails with `net::ERR_NETWORK_CHANGED`, a second or two after a journey restarted a
compose service, is not a flake to rerun. The restart gave the container a new host interface, which
makes Chromium abort the load. Make that service join a holder's network, as `authentication` joins
the `authentication-network` pause container.

## Screenshot review

The required `test-browser` check compares checkpoint screenshots against the master reference, kept
in a private Google Shared Drive. The repository's `VISUAL_*` variables name its Drive folders and the
[CI identities](https://github.com/a-novel/infra/blob/master/docs/architecture.md#identities) that
infra provisions per platform. A repository without them skips the comparison and attaches its
screenshots to the report artifact.

With the comparison on, the job summary links a private batch of the run's evidence, such as the HTML
report and the screenshot diffs. Extract the batch, then open its report:

```bash
pnpm exec playwright show-report playwright-report
```

Name each checkpoint after its screen with a fixed string. A name derived from copy changes with the
copy, and the comparison then reports a removed screenshot instead of a reviewable diff.

When a visual change is intentional, review the diffs, then have a maintainer with write access apply
the `allow-screenshot-change` label. The label approves the current commit only, so a push removes it.
Apply it again once the new commit's diffs are reviewed. Functional failures and upload errors stay
blocking.

The label counts only on a pull request into `master`. On a pull request stacked on another, it does
nothing, and `test-browser` stays red whatever the diffs show. Review the diffs and apply the label
once GitHub retargets the pull request to `master` after its parent merges: its references then hold
the parent's changes.

To compare locally, extract `snapshots/` from the master reference archive into `.visual/snapshots`.
Another OS, browser, or font set renders differently. Run the browser in the Playwright image of the
pinned version, and keep the suite and its services on the host:

```bash
PLAYWRIGHT_VERSION="$(node -p 'require("playwright/package.json").version')"
podman run --detach --rm --name account-playwright --network host --init \
  --volume "$PWD:$PWD:z" --workdir "$PWD" \
  "mcr.microsoft.com/playwright:v$PLAYWRIGHT_VERSION-noble" \
  node node_modules/playwright/cli.js run-server --port 3123 --host 127.0.0.1
PW_TEST_CONNECT_WS_ENDPOINT=ws://127.0.0.1:3123/ PLAYWRIGHT_SNAPSHOT_DIR=.visual/snapshots \
  E2E_CONTAINER_ENGINE=podman pnpm test:e2e --update-snapshots=none
podman stop account-playwright
```

## Code license

The copyrightable source code that the Licensor owns in this repository is released under [RPL-1.5](LICENSE). [NOTICE.md](NOTICE.md) names the Licensor and holds the License Notice and the licensing history.

## Contributor agreement

Before submitting a contribution for inclusion in an official A-Novel repository, review the [Contributor License Agreement](CLA.md). The Project Owner may require a signed individual or corporate agreement before accepting the contribution. A pull request, a checkbox or a signed-off commit does not replace that signature.

If you developed the contribution for an employer or a client, or it includes third-party material, make sure you may grant the rights in the agreement, and disclose any third-party license terms.

The agreement gives the Project Owner additional rights over accepted contributions, including proprietary relicensing where lawful. It changes neither the RPL-1.5 license of public releases nor anything for the maintainers of independent forks who have not signed it.

## Submitting changes

1. Open an issue or pull request describing the proposed change.
2. Identify any incorporated third-party material and its license notices.
3. When asked, sign the agreement and identify your GitHub account, the repository and the pull request or commit it covers.
4. Keep existing copyright and license notices intact.

The Project Owner records signatures and matches them to accepted pull requests or commits. GitHub neither executes nor validates the agreement.

## Questions?

[Open an issue](https://github.com/a-novel/platform-account/issues) and include the relevant logs and
environment details.
