# Forex

```java
ForexApi forexApi = client.getForexApi();
```

## Class Name

`ForexApi`


# Forex

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'forex' request retrieves the latest foreign exchange rate for a given source and destination currency. Boku's foreign exchange rates are daily average mid-point rates and are updated every 24 hours.

```java
CompletableFuture<ApiResponse<ForexResponse>> forexAsync(
    final ForexRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ForexRequest`](../../doc/models/forex-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ForexResponse`](../../doc/models/forex-response.md).

## Example Usage

```java
ForexRequest body = new ForexRequest.Builder(
    "EUR",
    "gatewaymerchant",
    "GBP"
)
.build();

forexApi.forexAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as XML)*

```xml
<forex-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <from>EUR</from>
  <to>GBP</to>
  <exchange-rate>0.853731</exchange-rate>
  <merchant-id>gatewaymerchant</merchant-id>
</forex-response>
```

