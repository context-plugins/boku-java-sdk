# Fund-Check

```java
FundCheckApi fundCheckApi = client.getFundCheckApi();
```

## Class Name

`FundCheckApi`


# Schedule Fund Check

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'fund-check' request schedules a balance check for a given optin for the amount send in request. If there is not enough balance, sms is send for further user action to top-up balance. Sms will only be send once every seven days for any number of fund-check request.

```java
CompletableFuture<ApiResponse<FundCheckResponse>> scheduleFundCheckAsync(
    final FundCheckRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FundCheckRequest`](../../doc/models/fund-check-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`FundCheckResponse`](../../doc/models/fund-check-response.md).

## Example Usage

```java
FundCheckRequest body = new FundCheckRequest.Builder(
    12.34D,
    "GBP",
    "payment-gatewaytest"
)
.optinId("IVXecDoa2f6Y3oOqp1f7")
.build();

fundCheckApi.scheduleFundCheckAsync(body).thenAccept(result -> {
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
<fund-check-response>
  <merchant-id>payment-gateway-test</merchant-id>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
</fund-check-response>
```

