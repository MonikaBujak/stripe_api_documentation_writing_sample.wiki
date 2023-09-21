This is My Stripe API Documentation Writing Portfolio!

# Sample Stripe API Documentation
## Introduction

Stripe is a collection of APIs driving online payment processing for online stores. This is REST API. Use this API for the management of financial services.

## How to Connect to the Stripe API

To connect to the Stripe API, you need to use https://api.stripe.com base url.
You also need to register for an account on stripe.com to get full access.

## How to Authenticate to the Stripe API
........

Stripe API supports the following authentification types:
- bearer token ....what it is
give an example how it may look like: "Authorization: Bearer sk_test_51NnhaSEeGskXuHLBq295OvcToZkyWnrXM8BddMuVGxdc8bVnlFMlCwJTp9gq7PdKwQyDRIqanzgDEyLWG2whUPhz00km300pIq"

## Requests and Responses of the Stripe API

What at the requests you can use
What responses you can expect

## Functionality

As a developer, you can use this API to:

### Balance

You can use balance request to verify the available amonut of funds on a credit card.

`GET` operation is possible for this request.
End-point for this operation: 
`{{baseUrl}}/v1/balance`

Responses wil return standard codes:

Response code: `200 OK`
`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "pln",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "pln",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`
