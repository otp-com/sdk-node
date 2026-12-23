# OTPApi

All URIs are relative to *https://api.otp.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getOtpStatus**](OTPApi.md#getotpstatus) | **GET** /api/v1/otp/{otp_id} | Fetch the current status of an OTP. |
| [**resendOtp**](OTPApi.md#resendotp) | **POST** /api/v1/otp/resend | Resend a pending OTP, escalating the channel if configured. |
| [**sendOtp**](OTPApi.md#sendotp) | **POST** /api/v1/otp/send | Start an OTP: routes a channel (unless you pin one) and dispatches the code. |
| [**verifyOtp**](OTPApi.md#verifyotp) | **POST** /api/v1/otp/verify | Verify a code against a pending OTP. |



## getOtpStatus

> OtpStatusResponse getOtpStatus(otpId)

Fetch the current status of an OTP.

status is one of pending, approved, failed, expired. Under completion \&quot;inbound\&quot; this is how you learn the approval without the webhook: poll it every 3 to 5 seconds until status leaves pending.

### Example

```ts
import {
  Configuration,
  OTPApi,
} from '@otp.com/sdk-node';
import type { GetOtpStatusRequest } from '@otp.com/sdk-node';

async function example() {
  console.log("🚀 Testing @otp.com/sdk-node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OTPApi(config);

  const body = {
    // string
    otpId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetOtpStatusRequest;

  try {
    const data = await api.getOtpStatus(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **otpId** | `string` |  | [Defaults to `undefined`] |

### Return type

[**OtpStatusResponse**](OtpStatusResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Current status of the OTP. |  -  |
| **400** | otp_id is not a valid UUID. |  -  |
| **401** | Missing or invalid API key (also returned for a disabled app or a suspended company). |  -  |
| **404** | OTP not found (the same 404 is returned for an OTP belonging to another company, or to the other environment: a test key addresses only sandbox OTPs and a live key only live ones). |  -  |
| **503** | The platform is closed for maintenance. Retry after the interval in the Retry-After header. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## resendOtp

> OtpResponse resendOtp(resendRequest)

Resend a pending OTP, escalating the channel if configured.

Moves the OTP to the next channel of your routing order, to the channel you name, or repeats the last one once the order is exhausted, and dispatches again; the response has the same shape as send. completion follows the channel: leaving WhatsApp for a code channel sets it back to \&quot;code\&quot;; landing on WhatsApp in a link mode returns an action_url, and an OTP already in a link mode gets the same link back.

### Example

```ts
import {
  Configuration,
  OTPApi,
} from '@otp.com/sdk-node';
import type { ResendOtpRequest } from '@otp.com/sdk-node';

async function example() {
  console.log("🚀 Testing @otp.com/sdk-node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OTPApi(config);

  const body = {
    // ResendRequest
    resendRequest: ...,
  } satisfies ResendOtpRequest;

  try {
    const data = await api.resendOtp(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **resendRequest** | [ResendRequest](ResendRequest.md) |  | |

### Return type

[**OtpResponse**](OtpResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Resend accepted; the OTP may now be on a different channel. |  -  |
| **401** | Missing or invalid API key (also returned for a disabled app or a suspended company). |  -  |
| **402** | The account balance does not cover this send. |  -  |
| **403** | The send was refused by a destination, client IP, app policy or account protection. The error type and message say which. Do not retry. |  -  |
| **404** | OTP not found (the same 404 is returned for an OTP belonging to another company, or to the other environment: a test key addresses only sandbox OTPs and a live key only live ones). |  -  |
| **409** | The OTP cannot be resent (resolved, expired, or out of attempts), or the requested channel is not enabled. |  -  |
| **422** | Request body failed validation. |  -  |
| **429** | The resend cooldown has not elapsed, or a rate limit or daily cap is full. When present, the Retry-After header gives the wait. |  -  |
| **503** | Either routing picked or you pinned WhatsApp and no active WhatsApp sender is configured (link modes), or the active sender has no approved template (template mode), or the platform is closed for maintenance (see the Retry-After header). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## sendOtp

> OtpResponse sendOtp(sendRequest, idempotencyKey)

Start an OTP: routes a channel (unless you pin one) and dispatches the code.

Routing picks the channel from the app config, unless the request pins one with channel. The response tells you how this OTP completes. completion \&quot;code\&quot;: the code was delivered (SMS, email, Telegram, or WhatsApp under the template mode), the user enters it and you call POST /otp/verify. On WhatsApp in a link mode the code is not sent yet: action_url is a wa.me link the user opens to send us a prefilled message; under completion \&quot;code\&quot; we reply to that message with the code, under completion \&quot;inbound\&quot; the message itself approves the OTP, there is no code, and you learn the outcome by polling GET /otp/:id or from the otp.approved webhook. Which WhatsApp mode applies is configured per account. Sandbox OTPs always complete with \&quot;code\&quot;: on WhatsApp they still return a sample action_url so you can see the shape, but nothing inbound happens; verify with the sandbox code. Outside sandbox, action_url is null whenever no link is involved.

### Example

```ts
import {
  Configuration,
  OTPApi,
} from '@otp.com/sdk-node';
import type { SendOtpRequest } from '@otp.com/sdk-node';

async function example() {
  console.log("🚀 Testing @otp.com/sdk-node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OTPApi(config);

  const body = {
    // SendRequest
    sendRequest: ...,
    // string | Replay the prior response for a repeated request; a reused key with a different body is a 409. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies SendOtpRequest;

  try {
    const data = await api.sendOtp(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **sendRequest** | [SendRequest](SendRequest.md) |  | |
| **idempotencyKey** | `string` | Replay the prior response for a repeated request; a reused key with a different body is a 409. | [Optional] [Defaults to `undefined`] |

### Return type

[**OtpResponse**](OtpResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | OTP created; delivery is started or queued. Follow the outcome through webhooks or GET /otp/{otp_id}. |  -  |
| **401** | Missing or invalid API key (also returned for a disabled app or a suspended company). |  -  |
| **402** | The account balance does not cover this send. |  -  |
| **403** | The send was refused by a destination, client IP, app policy or account protection. The error type and message say which. Do not retry. |  -  |
| **409** | No channel can reach this recipient, or the channel you pinned is not enabled for this recipient, or the idempotency key was reused with a different body. |  -  |
| **422** | Request body failed validation. |  -  |
| **429** | A rate limit or daily cap is full. When present, the Retry-After header gives the wait. |  -  |
| **503** | Either routing picked or you pinned WhatsApp and no active WhatsApp sender is configured (link modes), or the active sender has no approved template (template mode), or the platform is closed for maintenance (see the Retry-After header). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## verifyOtp

> VerifyResponse verifyOtp(verifyRequest)

Verify a code against a pending OTP.

matched is true only on the correct code. An expired or failed OTP answers 200 with that status and matched false, not an error. An OTP with completion \&quot;inbound\&quot; has no code: while it is pending a verify call never matches and spends an attempt (enough wrong calls fail it); once the inbound message has approved it, any verify call simply reports the approved OTP. Wait for the approval instead.

### Example

```ts
import {
  Configuration,
  OTPApi,
} from '@otp.com/sdk-node';
import type { VerifyOtpRequest } from '@otp.com/sdk-node';

async function example() {
  console.log("🚀 Testing @otp.com/sdk-node SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OTPApi(config);

  const body = {
    // VerifyRequest
    verifyRequest: ...,
  } satisfies VerifyOtpRequest;

  try {
    const data = await api.verifyOtp(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **verifyRequest** | [VerifyRequest](VerifyRequest.md) |  | |

### Return type

[**VerifyResponse**](VerifyResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Verification result. |  -  |
| **401** | Missing or invalid API key (also returned for a disabled app or a suspended company). |  -  |
| **404** | OTP not found (the same 404 is returned for an OTP belonging to another company, or to the other environment: a test key addresses only sandbox OTPs and a live key only live ones). |  -  |
| **422** | Request body failed validation. |  -  |
| **503** | The platform is closed for maintenance. Retry after the interval in the Retry-After header. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

