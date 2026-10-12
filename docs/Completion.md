
# Completion

How this OTP completes. \"code\": the user enters the code and you call POST /otp/verify. \"inbound\": the user opens action_url and sends the prefilled WhatsApp message; that message approves the OTP, no code is sent. Poll GET /otp/:id or take the otp.approved webhook.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { Completion } from '@otp.com/sdk-node'

// TODO: Update the object below with actual values
const example = {
} satisfies Completion

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Completion
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


