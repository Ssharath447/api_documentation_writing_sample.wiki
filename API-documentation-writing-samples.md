This is the Technical writing portfolio of Sharath Babu Reddy

# Stripe API documentation
## Introduction
It is a REST API. The developer can use this API for finance management of online stores. 

## How to connect to the stripe API
Connect to stripe API by using this https://api.stripe.com.
Register to the stripe account www.stripe.com to get full access.

## How to authenticate to the stripe API
1. Search for 'api key'. 
2. Open the Developers API keys. 
3. Find the 'Secret key'.

Stripe api supports the following type of authentication:
-Bearer token 
``Authorization: Bearer sk_test_51RkI9FQqQeoxtzDkh7y6UFBzL8AUYK258raWQPozJ6emSetEl5BXJqVAwasXsDqgqmoBRndkhyiYgBQfH5djnWuE00M7fixXgh``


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