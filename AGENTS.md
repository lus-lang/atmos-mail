# AGENTS.md

`lus-lang/atmos-mail` is the repository of the `mail` package of the atmosphere registry. Programs load the package with `require("https://atmosp.here/2.0/mail.lus")`.

## Scope

`mail` builds MIME email messages and sends them over SMTP with STARTTLS or implicit TLS, the `PLAIN`, `LOGIN`, and `XOAUTH2` authentication mechanisms, and a pool of connections. The public API is every function that `mail.lus` returns in its module table and every method of a client that `mail.smtp` returns. A change to that API needs a new entry in `CHANGELOG.md` and a version change in the header.

## Layout

- `mail.lus` is the main module. Its header doc comment contains the package metadata and the declared permissions. It defines every public function with its doc comment.
- `mail/errors.lus` holds the error objects and the functions that raise them.
- `mail/mime.lus` builds the text of a message from its fields.
- `mail/smtp.lus` holds the SMTP exchange over one connection and the pool of connections of a client.
- `tests/*_test.lus` are the tests. They load `mail.lus` from the parent of `TEST_DIR`, the directory that holds the test file.

## Dependencies

- the standard library `network.tcp` and `network.tls` modules, for the connections
- the standard library `crypto` module, for message identifiers and boundaries
- the standard library `time` module, for the `Date` header

## Tests

The tests of `mail.message` parse each message back into its headers and parts, then check the structure, the encodings, and the folding.

The tests of the client run against a fake SMTP server in `tests/mail_test.lus`, which listens on a local port and records every command and message. They are skipped where the process may not bind one.

The TLS tests run `STARTTLS` and implicit TLS against the fake server, which starts TLS on its side with `starttls`. The certificate and the private key in the test file were made for these tests and protect nothing.

## Commands

Run these commands from the root of the repository.

```sh
lus test tests          # run the tests
lus check mail.lus mail  # lint
lus doc mail.lus       # print the reference
```

## Rules

- Every public function has a doc comment that states each result and each error, following `spec/design/style.md` of the Lus repository.
- The package never calls `pledge`. A new permission is declared in the header.
- A header value never reaches a message or an SMTP command with a carriage return or a line feed in it. A new field that becomes a header goes through `clean`.
- A wait is a socket call or a `coroutine.resume` of a detached coroutine. The client has no callbacks and no `wait` methods.
- Prose follows the `lus-writing` skill, which `lus agents init` installs and https://lus.dev/agents/skills/lus-writing/SKILL.md serves. In particular, prose has no dashes or semicolons and never names the Roblox Lua dialect.
- Every bug fix comes with a test that fails without it.
