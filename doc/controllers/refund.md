# Refund

This method provides a merchant with the ability to refund a consumer account. Refunds reference prior charges. The 'query-refund' method can be used in cases when the result of a prior refund is unknown.

#### Refund Charge

| Step | Description | API |
|------|-------------|-----|
| 1 | Merchant sends a request to Boku to refund a charge | 'refund-charge'' API method |
| 2 | Boku responds with success or failure | |

```java
RefundApi refundApi = client.getRefundApi();
```

## Class Name

`RefundApi`

## Methods

* [Refund Charge](../../doc/controllers/refund.md#refund-charge)
* [Query Refund](../../doc/controllers/refund.md#query-refund)


# Refund Charge

Refunds a confirmed payment from the consumer. The refund request must include the ID of the original charge and a valid reason code that matches one of Boku’s supported [refund codes](page:refund-reason-codes). By default, the full amount of the referenced charge is refunded.

If the issuer supports partial refunds, merchants can specify a refund amount less than the full charge. Partial refunds may be issued multiple times until the full amount of the original charge has been refunded.

```java
CompletableFuture<ApiResponse<RefundChargeResponse>> refundChargeAsync(
    final RefundChargeRequest body,
    final String host)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RefundChargeRequest`](../../doc/models/refund-charge-request.md) | Body, Required | - |
| `host` | `String` | Header, Optional | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RefundChargeResponse`](../../doc/models/refund-charge-response.md).

## Example Usage

```java
RefundChargeRequest body = new RefundChargeRequest.Builder(
    "b368363a00bbddbf794eba33",
    "gatewaymerchant",
    "1002005",
    "1002009",
    20
)
.notification(new RefundChargeNotification.Builder(
        true
    )
    .url("https://www.boku.com/notify")
    .build())
.skipRetry(true)
.build();


refundApi.refundChargeAsync(body, null).thenAccept(result -> {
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
<refund-charge-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <timestamp>2015-02-40 04:44:16</timestamp>
  <merchant-id>gatewaymerchant</merchant-id>
  <merchant-request-id>1002009</merchant-request-id>
  <charge-id>b368363a00bbddbf794eba33</charge-id>
  <refund-id>XVIbtRtytRtbIVX</refund-id>
  <refund-status>success</refund-status>
  <country>GB</country>
  <network-id>gb-super</network-id>
</refund-charge-response>
```


# Query Refund

Retrieves the status and all details of prior refunds matching the given request criteria.

Each returned refund element is similar to a refund-charge-response: although some elements are missing, all present elements have the same names, format, and meaning as those in the original refund-charge-response.

The query-refund API call is guaranteed to return transactions up to 1 year old. If the transaction was created before that period, this API may return no results.

Criteria are evaluated in an AND fashion, i.e. if more than one field is supplied then all will be used to filter the returned refund elements. In normal usage, this is not relevant, since you would only supply one of the three fields by itself.

The query-refund request one of the following values to be exclusively provided: refund-id or merchant-request-id.

```java
CompletableFuture<ApiResponse<QueryRefundResponse>> queryRefundAsync(
    final QueryRefundRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`QueryRefundRequest`](../../doc/models/query-refund-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`QueryRefundResponse`](../../doc/models/query-refund-response.md).

## Example Usage

```java
QueryRefundRequest body = new QueryRefundRequest.Builder(
    "GB",
    "gatewaymerchant"
)
.refundId("875661634570289152")
.build();

refundApi.queryRefundAsync(body).thenAccept(result -> {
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
<query-refund-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <refunds>
    <refund>
      <result status="OK">
        <reason-code>0</reason-code>
        <message>Operation Successful</message>
        <retriable>false</retriable>
      </result>
      <refund-status>success</refund-status>
      <refund-id>875661634570289152</refund-id>
      <timestamp>2019-06-18 10:34:22</timestamp>
      <merchant-id>gatewaymerchant</merchant-id>
      <merchant-refund-id>refund-5iwtn6ehbjjskyutzmembn2m</merchant-refund-id>
      <charge-id>5iwtn6ehbjjskyutzmembn2m</charge-id>
      <reason-code>20</reason-code>
      <country>GB</country>
      <network-id>gb-super</network-id>
      <currency>GBP</currency>
      <refund-amount>12.34</refund-amount>
      <type>refund</type>
      <merchant-transaction-id>9002005</merchant-transaction-id>
    </refund>
  </refunds>
</query-refund-response>
```

