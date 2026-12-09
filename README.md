# Mouseflow API (unofficial) – Server-side GTM Tag Template

An **unofficial** server-side Google Tag Manager tag template for the [Mouseflow](https://mouseflow.com/)
REST API. It adds tags, variables (e.g. a user ID) and a star to a Mouseflow recording: from events of a
visit or later, e.g. from a CRM workflow that sends a refund or a qualified lead through the server
container.

The recording itself comes from the Mouseflow code in the browser, e.g. with the web template
[Mouseflow \[unofficial\]](https://github.com/mbaersch/mouseflow-tag).

This template is not affiliated with or supported by Mouseflow.

## Tags and variables only work on finished recordings

In our tests, Mouseflow accepted tags and variables for a **running recording** (status 204) but dropped
them: they did not show up, also not after the end of the recording. Sent after the end, they appeared
within about two minutes. A star works at any time.

Mouseflow ends a recording after 40 minutes of inactivity, plus a buffer of 10 minutes. So this tag is made
for data **after the visit**, with a stored recording ID. Tags and variables during the visit are a job for
the Mouseflow code in the browser (`_mfq.push(['tag', ...])` / `['setVariable', ...]`), e.g. with the web
template.

![Template Status](https://img.shields.io/badge/Community%20Template%20Gallery%20Status-submitted-orange) ![Repo Size](https://img.shields.io/github/repo-size/mbaersch/mouseflow-api-server) ![License](https://img.shields.io/github/license/mbaersch/mouseflow-api-server)

## Setup

1. In Mouseflow, create an API key under *Account settings → API keys*. The key has the rights of its user.
2. Import `template.tpl` in your server container under *Templates → Tag Templates → New → ⋮ → Import*.
3. Create a tag with the **region** of your account (EU accounts use `eu.mouseflow.com`), the **website ID**,
   the **email address** of the user and the **API key**. Constant variables keep email and key out of the
   tag itself.
4. Set the **recording ID** (see below) and choose what to send.

## Recording ID

| Recording ID field | Recording |
|---|---|
| empty | ID of the running recording from the cookie `mf_<website ID>` of the Mouseflow code (first value before `\|`) |
| a value | this recording, e.g. an ID stored with an order or lead |

The ID of the running recording is also available in the browser with `mouseflow.getSessionId()`. To use
it later, store it with the order or lead, e.g. as an event parameter or a hidden form field.

## Actions

All active actions are sent in one run of the tag:

| Action | Request |
|---|---|
| **Tags** (default on) | event name as tag (can be turned off) and the tags of the comma separated list, one request per tag |
| **Variables** (default on) | variables of the table, all values as text (Mouseflow rejects numbers) |
| **User ID as variable** | `user_id` of the event or a custom value, as variable `user_id` or a custom name. The Mouseflow API has no identify call. |
| **Star** | stars the recording |

Variables without a value are left out. If there is no recording ID or nothing to send, the tag sends
nothing.

## Debugging

The tag fails if one of the requests gets a status other than 2xx, e.g. 401 for a wrong email or API key
or 404 for a wrong website ID. Mouseflow also answers tags and stars for unknown recording IDs with 204,
so a wrong recording ID shows no error. Errors and skipped runs are written to the console in preview mode,
prefixed with `[Mouseflow tag]`.

## Permissions

| Permission | Scope |
|---|---|
| Reads event data | any |
| Reads cookies | any: the name of the cookie `mf_<website ID>` depends on the website ID |
| Sends HTTP requests | `https://api-eu.mouseflow.com/websites/*`, `https://api-us.mouseflow.com/websites/*` |
| Logs to console | debug mode only |

## Development

The tests in the `___TESTS___` section of `template.tpl` run in the GTM template editor (*Tests → Run
tests*). For quick local checks of the template logic there is a Node runner with a minimal emulation of
the sandbox APIs:

```bash
node res/run-tests.js            # VERBOSE=1 also prints the logToConsole output
```

It does not replace the test run in GTM: the real sandbox, permissions and API behavior are only checked
there.

## License

[Apache License 2.0](LICENSE)
