# Privacy and records

A photo of a face is personal data. The service processes it on your host and does not store it by default, but it does keep a record of each request.

| Data | Kept by the service |
|---|---|
| Photos | Not by default. The operator can turn on saving, and saved photos are always encrypted. |
| Audit records | Yes, by default. See below. |

A request cannot turn on the saving of photos.

## Audit records

By default the service writes a record before it answers. It holds the request ID, time, operation, label, score, threshold, number of faces, error code and version information. It never holds photos, boxes or landmarks.

Records are kept for 365 days and saved photos for 180 days, unless the operator sets other values. Records are encrypted only when the operator has configured an encryption key.

!!! note "Records are personal data"
    A `fake` label about a person is personal data, even without a photo. Include the records in your own rules for access, retention and deletion.

## Erase one request

With the [admin key](../reference/auth.md#admin-key), an operator can erase the records and saved photos of one request. Keep the `request_id` of your requests so that you can find them.

```bash
curl -sS -X DELETE -H "X-Admin-Key: $FDD_ADMIN_KEY" \
  http://127.0.0.1:18084/records/8d4305e3a0ad4cb3a5e62b6a30137034
```

Copies in backups are not erased.

## Your responsibilities

- Have a legal basis, such as consent, for each photo you process.
- Tell people that their photo is checked for manipulation, where the law requires it.
- Give people a way to have a `fake` result reviewed by a person.
- Keep photos and scores out of your application logs, and delete photos on time.

<div class="df-next" markdown>
[Scores and decisions](../guides/decisions.md)
[Common questions](faq.md)
</div>
