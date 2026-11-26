# Changelog

## 1.0.0

**Release date:** TBD

Version 1.0.0 is the first release of `mail`, which runs on Lus 2.0.

- Added the `mail` package.
  - `mail.message`: Builds an email message and returns it as a string in the format of RFC 5322.
  - `mail.smtp`: Returns an SMTP client for one server, which keeps a pool of connections.
  - `smtp:send`: Sends one message and returns the recipients that the server accepted and refused.
  - `smtp:close`: Closes the client and its idle connections.
  - `mail.iserror`: Returns true for an error object that `mail` raised.
