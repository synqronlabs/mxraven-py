# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Entries are assembled from the fragments in `changelog.d/` by
[towncrier](https://towncrier.readthedocs.io).

<!-- towncrier release notes start -->

## 1.0.1 - 2026-12-09

### Deprecation

- Renamed to the Corbie Python SDK. Install `corbie` instead. This package
  receives no further feature releases.

## 1.0.0 - 2026-11-24

### Features

- Track the routing-script and notification-stream model. Webhook deliveries and
  routing rules were removed from mxRaven, and every listener's routing is now a
  Lua script whose decision is reported on the notification stream.

  **Breaking changes:**

  - ``mxraven.webhook`` now verifies signed ``mx.http`` endpoint calls only.
    ``Verifier.verify_and_decode``, ``decode``, and the webhook payload and event
    types were removed. ``Verifier.verify`` keeps the same signature scheme, and
    the listener and revision header names are exported. The script decides the
    request body, so callers parse it themselves. An oversized body now raises
    ``PayloadTooLargeError`` so an adapter can answer ``413``.
  - ``mxraven.notify`` now decodes accepted events into
    :class:`mxraven.notify.AcceptedMessage` with ``routing_decision``, ``intents``,
    ``skipped``, ``log``, ``fault``, and ``http_calls``, replacing the verbatim
    webhook payload model. ``RoutingHttpCall.cached`` records an ``mx.http`` call
    answered by an identical earlier call in the same MTA transaction.
    ``RawEmail`` moved here; ``RawEmail.fetch()`` and ``RawEmail.fetch_async()``
    replace the webhook payload reference. Raw-message download failures now raise
    ``RawEmailError``.
  - Add sampled MTA routing-script fault events as
    :class:`mxraven.notify.FaultEvent` and ``NotificationKind.FAULT``. An MTA
    script fault defers the transaction, so it is reported here instead of on an
    accepted event; ``suppressed_faults`` carries the sampling count.
  - Payload decoding now enforces the Go SDK's required fields. Accepted and
    attempt identifiers must be non-empty, ``attempt`` must be positive, and a
    present verdict block must be complete.
  - Attempt events no longer carry the ``webhook`` channel or its fields, the
    ``invalid`` status outcome is gone, and the legacy ``event_type`` marker is no
    longer exposed (use ``channel``). ``status_code`` now describes ``s3``
    attempts only.
  - ``fetch_and_parse_raw_email`` in ``mxraven.mime`` and ``mxraven.aio.mime``
    takes the ``RawEmail`` object from an accepted notification.

  ([#6](https://github.com/synqronlabs/mxraven-py/issues/6))


## 0.5.0 - 2026-10-21

### Features

- Expose ``message_ref`` on notification and status payloads: ``InboundEmail``,
  ``DeliveryStatus``, ``StorageStatus``, and the notify ``AttemptEvent``. It is the
  value a submission reply reports as ``message_ref=``, so an event can be joined
  to the send that produced it, including every recipient a single send fanned out
  to. ([#1](https://github.com/synqronlabs/mxraven-py/issues/1))


## 0.4.0 - 2026-10-21

### Features

- Implement the initial mail-facing SDK: SMTP submission over a bespoke
  socket/TLS client with a bounded connection pool (sync and asyncio), message
  composition, full envelope parameter support (SIZE, SMTPUTF8, 8BITMIME, DSN,
  REQUIRETLS, DELIVERBY, BDAT/CHUNKING), webhook signature verification and
  payload decoding, and recipient feedback with RFC 8058 one-click unsubscribe. ([#1](https://github.com/synqronlabs/mxraven-py/issues/1))
- Expose the RFC 8689 ``REQUIRETLS`` and RFC 2852 ``DELIVERBY`` submission
  extensions on the public API: ``Message.require_tls()`` and
  ``Message.deliver_by()`` for composed messages, and ``require_tls`` /
  ``delivery_by`` fields on ``Envelope`` for raw messages, with the new
  ``DeliveryBy`` and ``DeliveryByMode`` value types. ([#2](https://github.com/synqronlabs/mxraven-py/issues/2))
- Encode text and HTML bodies as quoted-printable when any line would exceed the
  RFC 5322 limit of 998 octets, so serialized messages always satisfy the
  line-length rule. The encoder wraps at 76 columns with soft line breaks and
  preserves trailing whitespace; ASCII and non-ASCII bodies without over-long
  lines keep their existing ``7bit`` / ``8bit`` encodings. ([#3](https://github.com/synqronlabs/mxraven-py/issues/3))
- Add client notification consumption over NATS JetStream as ``mxraven.notify``
  and its asyncio counterpart ``mxraven.aio.notify``. A listener's accepted
  messages and delivery attempts can now be consumed with the same API key as
  SMTP submission, with per-event acknowledgement, backoff redelivery, and
  decoding into the webhook ``InboundEmail`` payload and the new ``AttemptEvent``.
  The transport ships as the optional ``notify`` extra so the core SDK stays
  dependency-free. Also sync the webhook payload shape with the notification
  producers: add the ``invalid`` ``StatusOutcome``, the ``unspecified``
  ``TerminalAction``, and the ``reason`` field on ``DeliveryStatus``. ([#4](https://github.com/synqronlabs/mxraven-py/issues/4))
- Add inbound MIME parsing as ``mxraven.mime`` and its asyncio counterpart
  ``mxraven.aio.mime``. ``parse_email`` turns raw RFC 5322 bytes into headers,
  addresses, text and HTML bodies, and decoded attachments; ``fetch_and_parse_raw_email``
  downloads the raw message an inbound-email webhook payload references, verifies
  its size and SHA-256 digest, and parses it in one step. The parser is defensive
  (it understands ``multipart/mixed``, ``multipart/alternative``, and
  ``multipart/related``, decodes ``base64``/``quoted-printable`` and RFC 2047/2231
  parameters, and falls back across charsets) and rejects only structurally
  unbounded input (nesting depth and part count). ([#5](https://github.com/synqronlabs/mxraven-py/issues/5))
