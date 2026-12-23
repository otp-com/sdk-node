# otp.com Node.js SDK

TypeScript client for the [otp.com](https://otp.com) OTP API: send a one-time password, verify the
code the user entered, resend it on another channel.

Runs on Node 18+ and any runtime with a global `fetch` (Bun, Deno, Cloudflare Workers, browsers).
Ships with full type definitions and no runtime dependencies.

- **API contract:** [otp-com/sdk](https://github.com/otp-com/sdk) (`openapi.yaml`)
- **Method and model reference:** [`docs/`](./docs)
- **Other languages:** [PHP](https://github.com/otp-com/sdk-php) ·
  [Go](https://github.com/otp-com/sdk-go) · [Python](https://github.com/otp-com/sdk-python) ·
  [MCP server](https://github.com/otp-com/mcp)

## Install

```sh
npm install @otp.com/sdk-node
```

## Quickstart

Get an API key from the otp.com panel under **API Keys**. `otp_live_…` sends for real, `otp_test_…`
runs in sandbox. Keep it server-side; it is a bearer credential.

```ts
import { Configuration, OTPApi } from '@otp.com/sdk-node'

const otp = new OTPApi(new Configuration({ accessToken: process.env.OTP_API_KEY! }))

// 1. Send. You pass the recipient; your account routing picks the channel.
// clientIp = the END USER's IP from your request context (e.g. req.ip), not your server's:
// requests without it share a much tighter rate limit.
const sent = await otp.sendOtp({
  sendRequest: { recipient: '+14155552671', locale: 'en', clientIp: '81.2.69.142' },
})

sent.otpId            // keep this: you verify against it
sent.channel          // 'sms' | 'whatsapp' | 'email' | 'telegram'
sent.maskedRecipient  // '+14****71', safe to show the user
sent.actionUrl        // WhatsApp only, see below
sent.completion       // 'code' | 'inbound', see below

// 2. Verify whatever the user typed in.
const result = await otp.verifyOtp({
  verifyRequest: { otpId: sent.otpId, code: '123456' },
})

if (result.matched) {
  // The code was correct; result.status is 'approved'.
}
```

The code itself is never returned by the API. `recipient` is a phone number in E.164 or an email
address; which one is valid depends on the channels enabled for your app.

### Pin a channel

```ts
import { Channel } from '@otp.com/sdk-node'

const sent = await otp.sendOtp({
  sendRequest: { recipient: '+14155552671', channel: Channel.Sms },
})
```

Omit `channel` or pass `null` to let your routing choose, which is the recommended default. A pinned OTP is never
moved by the automatic escalation, an unclicked WhatsApp link included, and a channel that is not
enabled for the app and the recipient's country answers `409` (`ChannelNotEnabledError`) with no
other channel tried. A resend without `channel` advances along the routing order even when the send
was pinned, so pass `channel` again on each resend to stay on it.

### Retries that must not double-send

Pass an idempotency key and a repeat of the same call replays the first response instead of sending
a second code. Reusing a key with a different body is a `409`.

```ts
await otp.sendOtp({
  sendRequest: { recipient: '+14155552671' },
  idempotencyKey: `signup:${userId}`,
})
```

## WhatsApp: how the OTP completes

Every send, resend and status response carries `completion`, which tells you how this OTP finishes.
SMS, email and Telegram always complete with `code`. Which WhatsApp mode applies is configured per
account:

| `completion` | `actionUrl` | What happens |
| --- | --- | --- |
| `code` | `null` | The code was delivered (any channel, or WhatsApp in template mode). The user enters it; you call `verifyOtp`. |
| `code` | set | WhatsApp code-back. The user opens the link and sends us the prefilled message; we reply with the code. Then `verifyOtp` as on SMS. |
| `inbound` | set | WhatsApp inbound approval. The prefilled message itself approves the OTP; there is no code. Poll `getOtpStatus` every 3 to 5 seconds until `status` leaves `pending`, or take the `otp.approved` webhook. |

```ts
const sent = await otp.sendOtp({ sendRequest: { recipient } })

if (sent.actionUrl) {
  // Open it for the user. They send us the prefilled message from their own WhatsApp.
  redirect(sent.actionUrl)
}

if (sent.completion === 'inbound') {
  // No code is coming. Wait for that message to approve the OTP.
  const { status } = await otp.getOtpStatus({ otpId: sent.otpId })
} else {
  // A code was (or will be) delivered; verifyOtp with whatever the user typed in.
}
```

Calling `verifyOtp` on an `inbound` OTP never matches while it is pending and spends an attempt;
once approved it simply reports the approved OTP. Sandbox OTPs always complete with `code`; on
WhatsApp they still return a sample `actionUrl`, verify with the sandbox code. If the user has no
WhatsApp, resend on a channel they do have: leaving WhatsApp for a code channel sets `completion`
back to `code`.

## Resending

```ts
// Advance to the next channel in your routing order.
await otp.resendOtp({ resendRequest: { otpId: sent.otpId } })

// Or move it onto a specific channel, e.g. the user has no WhatsApp.
await otp.resendOtp({ resendRequest: { otpId: sent.otpId, channel: 'sms' } })
```

A resend before the cooldown elapses is a `429`; a channel that isn't enabled for your app or the
recipient is a `409`.

## Checking status

```ts
const { status } = await otp.getOtpStatus({ otpId: sent.otpId })
// 'pending' | 'approved' | 'failed' | 'expired'
```

An OTP that was not verified before `expiresAt` reads `expired`.

On `code` OTPs this is for reconciliation and support tooling, not a substitute for `verifyOtp`,
which is what actually approves them. On `inbound` OTPs it is how you learn the approval without
the webhook.

## Exchanging a mobile verification token

If your app uses one of the mobile SDKs, the device verifies against the client API and receives a
`verification_token` instead of a result. Exchange it on your backend to learn which recipient was
actually verified; what the app claims about its own verification is not trustworthy.

```ts
import { VerificationsApi } from '@otp.com/sdk-node'

const verifications = new VerificationsApi(config)
const verified = await verifications.exchangeVerification({
  verificationExchangeRequest: { verificationToken: tokenFromTheApp },
})

verified.recipient // the number or address the device actually proved
```

## Errors

Any non-2xx response throws a `ResponseError` carrying the raw `Response`. The body is always
`{ error: { type, message, details? } }`, where `type` is a stable machine-readable class.

```ts
import { ResponseError } from '@otp.com/sdk-node'

try {
  await otp.sendOtp({ sendRequest: { recipient } })
} catch (err) {
  if (err instanceof ResponseError) {
    const { error } = await err.response.json()
    console.error(err.response.status, error.type, error.message)
  }
  throw err
}
```

| Status | When |
| --- | --- |
| `401` | Missing or invalid API key, disabled app, or suspended company |
| `402` | `InsufficientFundsError`: the balance does not cover the send |
| `403` | The send was refused by a destination, client IP, app policy or account protection; the error `type` and message say which. Do not retry |
| `404` | Unknown `otp_id` (also returned for another company's OTP, to avoid probing) |
| `409` | No enabled channel, channel not enabled (including a pinned `channel` that is not enabled for the app and the recipient's country: `ChannelNotEnabledError`, and no other channel is tried), resend not allowed, or idempotency-key conflict |
| `422` | Request body failed validation |
| `429` | A rate limit, a daily cap, or (on resend) the cooldown has not elapsed; `Retry-After` gives the wait when present |

Network-level failures throw a `FetchError` instead.

## Configuration

```ts
new Configuration({
  accessToken: process.env.OTP_API_KEY!,        // required
  basePath: 'https://api.otp.com',              // default
  headers: { 'X-Request-Id': requestId },       // sent on every request
  fetchApi: myFetch,                            // custom fetch implementation
  middleware: [{ pre: async (ctx) => { /* … */ } }],
})
```

`accessToken` also accepts a function or a promise, which is handy when keys are rotated by a
secret manager.

## API reference

| Method | Endpoint | Returns |
| --- | --- | --- |
| [`sendOtp`](./docs/OTPApi.md#sendotp) | `POST /otp/send` | [`OtpResponse`](./docs/OtpResponse.md) |
| [`verifyOtp`](./docs/OTPApi.md#verifyotp) | `POST /otp/verify` | [`VerifyResponse`](./docs/VerifyResponse.md) |
| [`resendOtp`](./docs/OTPApi.md#resendotp) | `POST /otp/resend` | [`OtpResponse`](./docs/OtpResponse.md) |
| [`getOtpStatus`](./docs/OTPApi.md#getotpstatus) | `GET /otp/{otp_id}` | [`OtpStatusResponse`](./docs/OtpStatusResponse.md) |
| [`exchangeVerification`](./docs/VerificationsApi.md#exchangeverification) | `POST /verifications/exchange` | [`VerificationExchangeResponse`](./docs/VerificationExchangeResponse.md) |

## Regenerating

Everything in this repo except this README is generated from
[`openapi.yaml`](https://github.com/otp-com/sdk) by
[OpenAPI Generator](https://openapi-generator.tech). Fix the contract, not `src/`; a pull request
against generated files will be overwritten by the next regeneration.

- **In CI:** run the **Regenerate from spec** workflow, or let `otp-com/sdk` dispatch it.
- **Locally:** `./update-sdk.sh sdk-node` from a checkout of `otp-com/sdk`.

`README.md` is listed in `.openapi-generator-ignore` so it survives regeneration. When the contract
changes, update it by hand.

## License

MIT
