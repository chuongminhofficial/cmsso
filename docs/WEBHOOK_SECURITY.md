# CMSSO Webhook Verification (HMAC-SHA256)

When webhooks are enabled for your CMSSO partner application, CMSSO dispatches signed `POST` JSON notifications whenever an account is revoked, suspended, deleted, or has a critical security state change.

---

## Signature Header

Every webhook delivery contains a hex-encoded HMAC-SHA256 digest of the **exact raw request body** computed using your application's `webhook_secret`:

- Header: `X-CMSSO-Signature` (also mirrored as `X-SSO-Signature` for compatibility)
- Algorithm: `HMAC-SHA256(raw_body, webhook_secret)`

> **Important:** Compute the HMAC against the raw byte payload *before* JSON decoding, and always compare signatures in **constant time**.

---

## Verification Examples

### PHP 8

```php
<?php
declare(strict_types=1);

$rawBody   = file_get_contents('php://input') ?: '';
$signature = $_SERVER['HTTP_X_CMSSO_SIGNATURE']
    ?? $_SERVER['HTTP_X_SSO_SIGNATURE']
    ?? '';
$secret    = getenv('CMSSO_WEBHOOK_SECRET') ?: '';

if ($secret === '' || $signature === '') {
    http_response_code(401);
    exit('Missing webhook signature');
}

$expected = hash_hmac('sha256', $rawBody, $secret);
$cleanSig = preg_replace('/^sha256=/i', '', trim($signature));

if (!hash_equals($expected, (string) $cleanSig)) {
    http_response_code(401);
    exit('Invalid webhook signature');
}

$event = json_decode($rawBody, true);
// Revoke local sessions for $event['id_account'] / $event['email']
http_response_code(200);
echo json_encode(['ok' => true]);
```

### Go

```go
func verifyCMSSOWebhook(rawBody []byte, headerSig, secret string) bool {
    cleanSig := strings.TrimPrefix(strings.TrimSpace(headerSig), "sha256=")
    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write(rawBody)
    expected := hex.EncodeToString(mac.Sum(nil))
    return hmac.Equal([]byte(expected), []byte(strings.ToLower(cleanSig)))
}
```

### Node.js

```js
import crypto from 'node:crypto';

export function verifyCMSSOWebhook(rawBodyBuffer, headerSig, secret) {
  const cleanSig = String(headerSig || '').trim().replace(/^sha256=/i, '').toLowerCase();
  const expected = crypto.createHmac('sha256', secret).update(rawBodyBuffer).digest('hex');
  const a = Buffer.from(expected, 'utf8');
  const b = Buffer.from(cleanSig, 'utf8');
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```
