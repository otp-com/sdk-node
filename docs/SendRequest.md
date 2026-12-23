
# SendRequest


## Properties

Name | Type
------------ | -------------
`recipient` | string
`locale` | string
`clientIp` | string
`channel` | [Channel](Channel.md)

## Example

```typescript
import type { SendRequest } from '@otp.com/sdk-node'

// TODO: Update the object below with actual values
const example = {
  "recipient": +14155552671,
  "locale": en,
  "clientIp": 81.2.69.142,
  "channel": null,
} satisfies SendRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SendRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


