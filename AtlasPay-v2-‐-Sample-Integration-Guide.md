_This is a simulated contractor brief I completed to demonstrate API documentation skills. The brief highlighted reducing production incidents as the document's main goal._

#AtlasPay Webhooks v2
##Integration Guide
API Version: 2026-01-01     |     Base URL: https://api.atlaspay.io/v2
This guide covers the full lifecycle of AtlasPay Webhooks v2, including schema versioning, signature verification, secret rotation, idempotency requirements, event replay, and dead-letter queue behavior. It is intended for engineers integrating webhook event delivery into production systems.

## Schema Versioning & Compatibility

Each webhook event includes an `api_version` field indicating the schema version used to generate the payload:

``` json
{
  "id": "evt_98234",
  "object": "event",
  "api_version": "2026-01-01",
  "type": "payment.succeeded",
  "created": 1710509051,
  "livemode": true,
  "data": {
    "object": {
      "id": "pay_123",
      "amount": 2000,
      "currency": "usd",
      "status": "succeeded"
    }
  }
}

 ```


#### How versioning works

Webhook schema versions are pinned per endpoint. When a webhook endpoint is created, it is assigned the current schema version at that time. Existing endpoints continue receiving events in their configured version until you explicitly upgrade them. The REST API version (such as /v2) is independent of the webhook schema version and does not affect payload structure.
    
##### Upgrading schema versions is a breaking change
Upgrading a webhook endpoint to a new schema version should be treated as a breaking integration change. Test schema upgrades in a staging environment before applying them to production endpoints.

#### Non-breaking changes (no version bump)

AtlasPay may introduce the following changes without creating a new version identifier:

- Adding new optional fields
    
- Adding new nested objects
    
- Adding new event types
    
- Adding new enum values to existing fields
    

##### Your integration must tolerate forward-compatible changes
Strict schema validation that rejects unknown fields or unrecognized enum values will cause outages when new capabilities are introduced. Your integration must:

- Ignore unknown fields
    
- Avoid strict schema validation that rejects additional properties
    
- Handle unknown enum values gracefully (e.g. log and skip, do not throw)
    

#### Breaking Changes (new version required)

The following changes are only made in a new schema version:

- Removing fields
    
- Renaming fields
    
- Changing field types
    
- Changing required/optional status of fields
    

#### Schema versions and event replay
When an event is replayed, the payload is rendered using the schema version currently configured on the destination endpoint, not the version active at the time of original delivery. If you have upgraded your endpoint's schema version since the original event was delivered, replayed payloads may differ structurally from the originals.


### Secret Rotation & Signature Verification

AtlasPay generates a unique signing secret for each webhook endpoint. This secret is used to compute an HMAC-SHA256 signature over the raw request body, allowing your server to verify that the event originated from AtlasPay and has not been tampered with.

##### The signing secret is shown only once when the webhook endpoint is created or rotated and must be stored securely. AtlasPay cannot retrieve it after display.

#### Verifying a signature

Each webhook request includes an AtlasPay-Signature header. The format is:
```
AtlasPay-Signature: t=1710509051,v1=abc123

 ```

To verify the signature:
- Extract the timestamp (t) and signature (v1) from the header.
- Construct the signed payload string: {timestamp}.{raw_request_body}
- Compute HMAC-SHA256 of the signed payload string using your signing secret.
- Compare your computed signature to v1 using a constant-time comparison function.
- Optionally, reject events where the timestamp (t) is more than a few minutes old to mitigate replay attacks.


#### Rotating a signing secret

To maintain security, you should periodically rotate your webhook signing secret. You can initiate rotation by calling the rotation endpoint:

```
POST /webhooks/{id}/rotate-secret

 ```

When rotation is triggered, AtlasPay:

- Generates a new signing secret and returns it once.
    
- Retains the previous secret as valid for 24 hours.
    
- Signs all events with both the current and previous secrets during the overlap window.
    


##### Signature format during rotation

During the overlap period, the AtlasPay-Signature header contains two signatures:

```
AtlasPay-Signature: t=1710509051,v1=abc123,v0=oldsignature

 ```

Where:

- `v1` — signature generated using the current secret
    
- `v0` — signature generated using the previous secret
    

Your integration must accept a webhook as valid if either v1 or v0 produces a matching signature during the overlap window. Once the 24-hour window expires, v0 is removed and only v1 is included.

##### Rotation procedure (zero downtime)
1. Call `POST /webhooks/{id}/rotate-secret` and securely store the new secret.
2. Update your application to verify against both the old and new secrets.
3. Deploy your updated integration before the 24-hour overlap window closes.
4. After the window expires, remove the old secret from your configuration.



#### Idempotency & Event Handling

AtlasPay delivers webhook events on an at-least-once basis. The same event may be delivered more than once due to retry logic or transient network failures. Your integration must be idempotent: processing the same event multiple times must produce the same result as processing it once.

#### Using event IDs for deduplication

Each event carries a globally unique id field. AtlasPay guarantees that event IDs are never reused. Use this ID as your deduplication key:
- Before processing an event, check whether its id has already been recorded in your datastore.
- If the ID exists, discard the event and return a 2xx response to AtlasPay immediately.
- If the ID is new, process the event and persist the ID atomically with your business logic (for example, within the same database transaction).
A minimal deduplication table needs only two columns: the event ID and a processed timestamp.

AtlasPay does not guarantee that events are delivered in the order they occurred. Your integration must not assume that a payment.updated event, for example, arrives before a payment.succeeded event for the same resource. Design your event handlers to be order-independent.
Additionally, because delivery operates on an at-least-once basis, intermediate events may occasionally be missed. Do not rely on receiving every intermediate state transition — always treat the event payload itself as the source of truth for the current state of a resource.

### Event Replay

If your endpoint experiences downtime or an outage, you can manually trigger redelivery of a specific event:
```
POST /events/{event_id}/replay
 ```

#### How replay works
A replay request creates a new delivery attempt for the specified event. The payload is rendered using the schema version currently configured on the destination endpoint and signed using the currently active signing secret. A replay is treated as a new delivery and will be retried independently if your endpoint does not respond with a `2xx`.


### Delivery Retries & Dead-Letter Queue

If your endpoint does not return a 2xx HTTP response, AtlasPay retries delivery using exponential backoff for up to 72 hours. Any non-2xx response code is treated as a failure.

Events that are not successfully delivered within the 72-hour retry window are moved to a dead-letter queue (DLQ). Events in the DLQ are not retried automatically.
