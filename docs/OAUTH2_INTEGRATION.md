# CMSSO OAuth2 Integration Guide

This guide describes the official, security-hardened integration pattern for connecting a partner web application (PHP 8, Go, Node.js, or SPA) to **CMSSO** (`https://oauth2.chuongminh.com`).

---

## 1. Endpoints

| Purpose | Method & URL |
| :--- | :--- |
| User OAuth2 Authorization Portal | `GET https://oauth2.chuongminh.com/` |
| Verify Bearer Token & Fetch Profile | `GET https://api.l.lc/sso/api/profile/me` |
| Revoke App Session (optional on logout) | `POST https://api.l.lc/sso/api/apps/revoke` |

---

## 2. Authorization Redirect Parameters

| Parameter | Required | Description |
| :--- | :---: | :--- |
| `client_id` | Yes | Your approved CMSSO `client_id` (e.g. `cmsso_...`). |
| `redirect_uri` | Yes | Callback URL whose host is registered in your app's `allowed_hosts`. |
| `state` | Yes | Cryptographically random per-request CSRF token (min 128-bit entropy) stored in the user's server session. |
| `response_mode` | Recommended | `fragment` (default recommended: returns `#sso_token=...&state=...` so tokens never hit proxy logs) or `query` (`?sso_token=...&state=...`). |
| `prompt` | Optional | Pass `select_account` to force the account chooser even when only one account is logged in, or `login` to require fresh sign-in. |

### Smart 1-Click Behavior
- **1 active account in browser vault:** If `prompt` is omitted and `client_id` + `redirect_uri` pass validation, CMSSO redirects back to `redirect_uri` immediately via HTTP 302 (**1 click**).
- **2+ active accounts in browser vault:** CMSSO displays the multi-account selector so the user chooses which identity to sign in with.

---

## 3. Handling `response_mode=fragment` Safely

Because URL fragments (`#...`) are not sent to your server automatically, your callback page should:

1. Read `sso_token` and `state` from `window.location.hash`.
2. Immediately scrub the URL via `history.replaceState(null, '', window.location.pathname)` so the token does not remain in browser history.
3. `POST` `{ sso_token, state }` over HTTPS to your own backend endpoint with your local CSRF header (`X-CSRF-Token`).

```html
<script>
(async () => {
  const params = new URLSearchParams(window.location.hash.slice(1));
  const token = params.get('sso_token') || '';
  const state = params.get('state') || '';
  if (!token) return;

  history.replaceState(null, '', window.location.pathname);

  const res = await fetch('/auth/sso-exchange', {
    method: 'POST',
    credentials: 'same-origin',
    headers: {
      'Content-Type': 'application/json',
      'X-CSRF-Token': document.querySelector('meta[name="csrf-token"]').content,
    },
    body: JSON.stringify({ sso_token: token, state }),
  });

  if (res.ok) {
    const data = await res.json();
    window.location.replace(data.return_to || '/');
  }
})();
</script>
```

---

## 4. Server-to-Server Token Verification

**Never** trust client-submitted profile fields. Always verify `sso_token` from your backend against `/api/profile/me`.

### PHP 8 Example

```php
<?php
declare(strict_types=1);

// 1. Validate CSRF state in constant time
if (!hash_equals($_SESSION['sso_state'] ?? '', $receivedState)) {
    http_response_code(403);
    exit('Invalid OAuth state');
}
unset($_SESSION['sso_state']);

// 2. Verify token server-to-server
$ch = curl_init('https://api.l.lc/sso/api/profile/me');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT        => 10,
    CURLOPT_HTTPHEADER     => [
        'Authorization: Bearer ' . $ssoToken,
        'Accept: application/json',
    ],
]);
$body = curl_exec($ch);
$httpCode = (int) curl_getinfo($ch, CURLINFO_HTTP_CODE);
curl_close($ch);

$profile = json_decode((string) $body, true);
if ($httpCode !== 200 || !is_array($profile) || (int) ($profile['id'] ?? 0) <= 0 || ($profile['status'] ?? '') !== 'active') {
    http_response_code(401);
    exit('Unauthorized CMSSO session');
}

// 3. Rotate local session ID to prevent session fixation
session_regenerate_id(true);
$_SESSION['user'] = [
    'id'         => (int) $profile['id'],
    'username'   => (string) $profile['username'],
    'email'      => (string) $profile['email'],
    'full_name'  => (string) ($profile['full_name'] ?? ''),
    'avatar_url' => (string) ($profile['avatar_url'] ?? ''),
    'role'       => (string) ($profile['role'] ?? 'user'),
];
```

### Go Example

```go
req, err := http.NewRequestWithContext(ctx, http.MethodGet, "https://api.l.lc/sso/api/profile/me", nil)
if err != nil {
    return nil, err
}
req.Header.Set("Authorization", "Bearer "+strings.TrimSpace(ssoToken))
req.Header.Set("Accept", "application/json")

client := &http.Client{Timeout: 10 * time.Second}
resp, err := client.Do(req)
if err != nil {
    return nil, err
}
defer resp.Body.Close()

if resp.StatusCode != http.StatusOK {
    return nil, fmt.Errorf("cmsso verification failed: HTTP %d", resp.StatusCode)
}
```

---

## 5. Security Checklist for Partners

- Always validate `return_to` to allow only relative internal paths (blocking `//evil.com` or `https://...` open redirects).
- Always compare `state` using constant-time comparison (`hash_equals` / `hmac.Equal` / `crypto.timingSafeEqual`).
- Always call `session_regenerate_id(true)` after establishing a verified session.
- Always enforce `status === 'active'` and `id > 0` before signing the user in.
- Subscribe to [CMSSO Webhooks](./WEBHOOK_SECURITY.md) so banned or revoked users are signed out of your app immediately.
