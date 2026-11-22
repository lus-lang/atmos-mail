# mail

`mail` builds MIME email messages and sends them over SMTP.

The following example sends a receipt with a text body, an HTML body, and a PDF attachment through a submission server.

```lus nocheck
local mail = require("https://atmosp.here/2.0/mail.lus")

local smtp = mail.smtp({ host = "smtp.example.com", user = user, password = password })

local result = smtp:send({
    sender = "Shop <shop@example.com>",
    to = "Ada Lovelace <ada@example.com>",
    subject = "Your receipt",
    text = "Thank you for your order.",
    html = "<p>Thank you for your order.</p>",
    attachments = { { filename = "receipt.pdf", data = pdf } },
})
print(result.message_id, #result.accepted, #result.rejected)
smtp:close()
```

`mail.message` returns the raw message as a string, so a program can also hand it to the raw message endpoint of an HTTP mail service. A message has addresses with display names, a subject, custom headers, a text body, an HTML body, attachments, and inline images. Text outside ASCII is encoded where the format requires it: RFC 2047 encoded words in headers, the RFC 2231 form in file names, and quoted-printable or base64 in bodies. A carriage return or a line feed in a header value raises an error, which keeps text from a form out of the header block. The author of a message is its `sender` field, because `from` is a keyword of Lus.

`mail.smtp` returns a client for one server. The client starts TLS with `STARTTLS`, which it requires by default, or opens the connection with TLS for port 465. It logs in with `AUTH PLAIN`, `AUTH LOGIN`, or `AUTH XOAUTH2`. `smtp:send` returns the recipients that the server accepted and those that it refused. When the server refuses the whole message, `send` raises an error object with the `code`, the `enhanced` status code, and the `message` of the reply.

A client keeps its connections open and sends later messages over them. Every socket call suspends a detached coroutine, so a program sends several messages at once by calling `send` from several detached coroutines. A call that finds every connection busy waits until a message finishes.

The package requires Lus 2.0 with TLS sockets and declares the permission `network:tcp`, which it uses to connect to the SMTP server. It never calls `pledge`, so the program that loads it keeps control of its permissions.

The reference is in the doc comments of `mail.lus`, which `lus doc mail.lus` prints.
