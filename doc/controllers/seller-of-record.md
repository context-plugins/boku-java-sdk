# Seller of Record

```java
SellerOfRecordApi sellerOfRecordApi = client.getSellerOfRecordApi();
```

## Class Name

`SellerOfRecordApi`

## Methods

* [Query Payment Method Registration](../../doc/controllers/seller-of-record.md#query-payment-method-registration)
* [Register Payment Method](../../doc/controllers/seller-of-record.md#register-payment-method)
* [Register Seller of Record](../../doc/controllers/seller-of-record.md#register-seller-of-record)


# Query Payment Method Registration

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The query-payment-method-registration retrieves the status and details of an existing payment method registration matching the provided request criteria.

Criteria are evaluated in an AND fashion, i.e. if more than one field is supplied then all will be used to filter the payment method registration

```java
CompletableFuture<ApiResponse<QueryPaymentMethodRegistrationResponse>> queryPaymentMethodRegistrationAsync(
    final QueryPaymentMethodRegistrationRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`QueryPaymentMethodRegistrationRequest`](../../doc/models/query-payment-method-registration-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`QueryPaymentMethodRegistrationResponse`](../../doc/models/query-payment-method-registration-response.md).

## Example Usage

```java
QueryPaymentMethodRegistrationRequest body = new QueryPaymentMethodRegistrationRequest.Builder(
    "GB",
    "merchantOfRecord",
    "superwallet",
    new SellerOfRecord.Builder(
        "5kt87k0virro71w3ex78j105"
    )
    .build()
)
.paymentMethodRegistrationId("1235869403392058")
.build();

sellerOfRecordApi.queryPaymentMethodRegistrationAsync(body).thenAccept(result -> {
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
<query-payment-method-registration-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <payment-method-registration-id>1235869403392058</payment-method-registration-id>
  <country>GB</country>
  <merchant-id>merchantOfRecord</merchant-id>
  <seller-of-record-id>5kt87k0virro71w3ex78j105</seller-of-record-id>
  <payment-method>superwallet</payment-method>
  <payment-method-status>pending</payment-method-status>
</query-payment-method-registration-response>
```


# Register Payment Method

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The register-payment-method call notifies Boku to initiate the onboarding of a payment method. Once the payment method is "approved", the seller of record can accept payments using the requested payment method.

```java
CompletableFuture<ApiResponse<RegisterPaymentMethodResponse>> registerPaymentMethodAsync(
    final RegisterPaymentMethodRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RegisterPaymentMethodRequest`](../../doc/models/register-payment-method-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RegisterPaymentMethodResponse`](../../doc/models/register-payment-method-response.md).

## Example Usage

```java
RegisterPaymentMethodRequest body = new RegisterPaymentMethodRequest.Builder(
    "GB",
    "merchantOfRecord",
    "1002002",
    new SellerOfRecord.Builder(
        "5kt87k0virro71w3ex78j105"
    )
    .build()
)
.paymentMethod("superwallet")
.build();

sellerOfRecordApi.registerPaymentMethodAsync(body).thenAccept(result -> {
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
<register-payment-method-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <country>GB</country>
  <merchant-id>merchantOfRecord</merchant-id>
  <merchant-request-id>1002002</merchant-request-id>
  <seller-of-record-id>5kt87k0virro71w3ex78j105</seller-of-record-id>
  <payment-method>superwallet</payment-method>
  <payment-method-status>pending</payment-method-status>
  <payment-method-registration-id>1235869403392058</payment-method-registration-id>
</register-payment-method-response>
```


# Register Seller of Record

**DISCLAIMER: This API or element is use-case specific and not needed for generic usage of our payment product. Please disregard unless otherwise directed to include in your integration.**

The 'register-seller-of-record' API collects required information for the seller of record to be onboarded on the Boku platform. Information provided here may be used to enable the seller of record with various payment methods. This API call returns a response with a seller-of-record-id, which will be used in subsequent API calls.

```java
CompletableFuture<ApiResponse<RegisterSellerOfRecordResponse>> registerSellerOfRecordAsync(
    final RegisterSellerOfRecordRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RegisterSellerOfRecordRequest`](../../doc/models/register-seller-of-record-request.md) | Body, Required | - |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RegisterSellerOfRecordResponse`](../../doc/models/register-seller-of-record-response.md).

## Example Usage

```java
RegisterSellerOfRecordRequest body = new RegisterSellerOfRecordRequest.Builder(
    new BusinessDetails.Builder(
        "735 Battery St, San Francisco, CA 94111",
        "14155551234",
        "Bob Smith",
        "Tickets Inc.",
        "345345",
        "tickets.com",
        "7929"
    )
    .businessCategory("Tickets")
    .businessUrl("https://www.tickets.com")
    .build(),
    "GB",
    "merchantOfRecord",
    "1002001"
)
.build();

sellerOfRecordApi.registerSellerOfRecordAsync(body).thenAccept(result -> {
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
<register-seller-of-record-response>
  <result status="OK">
    <reason-code>0</reason-code>
    <message>Operation Successful</message>
    <retriable>false</retriable>
  </result>
  <country>GB</country>
  <merchant-id>merchantOfRecord</merchant-id>
  <merchant-request-id>1002001</merchant-request-id>
  <seller-of-record-id>5kt87k0virro71w3ex78j105</seller-of-record-id>
  <seller-of-record-status>approved</seller-of-record-status>
</register-seller-of-record-response>
```

