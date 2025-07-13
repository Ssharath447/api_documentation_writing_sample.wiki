This is the Technical writing porfolio of Sharath Babu Reddy

# Sample stripe API documentation
## Introduction
-> what is stripe: What is the API all about. Target audience, Use this API for.....finance management of online stores.

## How to connect to the stripe API
...To connect to stripe API, you need to use the https://api.stripe.com base URL...
You also need to register for an account on stripe.com to be able to get full access...

## How to authenticate to the stripe API
go...do that...obtain api key.
Stripe api supports the following type of authentication:
-bearer token...
give an example how it may look like
authorization:

## Request and Responses of the stripe API
What can you expect as response...

## Functionality
What can one do using the API?

As a developer using the stripe API you can:
Check the balance on credit card

## Balance
You can use the balance request to find out what is the amount credit card.
`GET` operation is possible only for this request! 
End-point for this operation:

``{{baseUrl}}/v1/balance``

#### Responses
Responses will return standard code

Response `200 ok`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ]
    }
}`

####  Parameters

`parameter1` - this when you should use it; type: optional/mandatory; do we have prefixed values; enter an example