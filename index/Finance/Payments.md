# Finance: Payments

8 libraries

---

## cl-creditcard

**System Name:** `cl-authorize-net`

**Purpose:** Library for Authorize.net credit card payment processing.

**Why Use It:**
- **Payment processing**: Direct integration with Authorize.net gateway
- **E-check support**: Handle both credit cards and electronic checks
- **Transaction management**: Authorize, capture, void, and refund operations

**Best For:** E-commerce applications, payment gateways, and subscription billing systems.

**Note:** MIT license. Version 0.1. By programmers@acceleration.net. Depends on cl-creditcard.

**ocicl recipes:** [cl-creditcard](https://github.com/ocicl/cl-creditcard/blob/master/README.org)

**Additional ASDF systems:** `cl-creditcard`

**ocicl registry names:** `cl-creditcard`

---


## cl-moneris

**System Name:** `cl-moneris`

**Purpose:** Library providing access to Moneris payment processing HTTPS POST API.

**Why Use It:**
- **Payment Processing**: Process credit card transactions via Moneris
- **Transaction Types**: Support for purchase, correction, and refund operations
- **Response Parsing**: Automatic XML response parsing
- **Multiple Return Values**: Returns transaction ID, code, description, and full XML
- **Test Server Support**: Examples included for testing with Moneris test server

**Best For:** E-commerce applications, payment gateways, Canadian payment processing.

**Note:** ISC (BSD) License. Tests in public domain.

**ocicl recipes:** [cl-moneris](https://github.com/ocicl/cl-moneris/blob/master/README.org)

**ocicl registry names:** `cl-moneris`

---


## cl-paymill

**System Name:** `cl-paymill`

**Purpose:** Interface to the Paymill payment service API.

**Why Use It:**
- **Payment Processing**: Accept payments via Paymill
- **Resource Management**: Clients, transactions, payments, subscriptions
- **Webhooks**: Event notification support
- **Refunds**: Process refund transactions
- **Error Handling**: Comprehensive error conditions
- **ST-JSON Based**: Simple JSON representation

**Best For:** E-commerce, subscription billing, payment processing.

**Note:** Use at your own risk. Requires Drakma, ST-JSON, CL+SSL. Test with test keys.

**ocicl recipes:** [cl-paymill](https://github.com/ocicl/cl-paymill/blob/master/README.org)

**ocicl registry names:** `cl-paymill`

---


## cl-paypal

**System Name:** `cl-paypal`

**Purpose:** PayPal Express Checkout API implementation in Common Lisp.

**Why Use It:**
- **Express Checkout**: Integrate PayPal payments
- **API Access**: Access PayPal payment services
- **Checkout Flow**: Complete express checkout implementation

**Best For:** E-commerce, online payments, PayPal integration.

**Note:** Minimal documentation. Refer to test file for usage examples.

**ocicl recipes:** [cl-paypal](https://github.com/ocicl/cl-paypal/blob/master/README.org)

**ocicl registry names:** `cl-paypal`

---


## lisp-pay

**System Name:** `lisp-pay`

**Purpose:** Wrappers over multiple Payment Processor APIs.

**Why Use It:**
- **Payment Integration**: Unified API for multiple payment processors
- **Multi-provider**: Supports BTCPay, Stripe, PayPal, CoinPayments
- **Webhook Support**: Built-in webhook handling for payment events
- **Comprehensive**: Complete payment processing workflows

**Best For:** E-commerce applications, payment processing, cryptocurrency payments, multi-provider support.

**Note:** MIT license.

**ocicl recipes:** [lisp-pay](https://github.com/ocicl/lisp-pay/blob/master/README.org)

**ocicl registry names:** `lisp-pay`

---


## latter-day-paypal

**System Name:** `latter-day-paypal`

**Purpose:** Paypal API wrapper.

**Why Use It:**
- **PayPal Integration**: Complete PayPal API access
- **Webhook Verification**: Webhook support and verification
- **OAuth**: Token-based authentication
- **Modern**: Uses Dexador and Jonathan JSON

**Best For:** E-commerce, payment processing, PayPal integration.

**Note:** Licensed under MIT. Author: K1D77A. Version 0.0.3.

**ocicl recipes:** [latter-day-paypal](https://github.com/ocicl/latter-day-paypal/blob/master/README.org)

**ocicl registry names:** `latter-day-paypal`

---


## stripe

**System Name:** `stripe`

**Purpose:** A client for the Stripe payment API.

**Why Use It:**
- **Stripe Client**: Client for the Stripe payment API written in Common Lisp
- **Sessions**: Usage example creates a checkout session
- **Webhooks**: Handles Stripe webhook events
- **Install Options**: Available through quicklisp, ocicl or from source

**Best For:** Integrating Stripe payments and webhooks into a Common Lisp web application.

**Note:** Requires a Stripe account with API keys.

**Upstream:** [Project source](https://github.com/boogsbunny/stripe)

**ocicl recipes:** [stripe](https://github.com/ocicl/stripe/blob/master/README.org)

**ocicl registry names:** `stripe`

---


## stripe-against-the-modern-world

**System Name:** `stripe-against-the-modern-world`

**Purpose:** Common Lisp implementation of the Stripe API.

**Why Use It:**
- **Stripe API**: Implementation of the Stripe API covering Core Resources, products, prices, shipping, Checkout sessions and webhooks
- **Parser Choice**: Uses Jonathan for parsing, defaulting to plists, with `*parse-as*` to choose a hash-table
- **Error Conversion**: API errors are caught and converted

**Best For:** Reference for existing code that uses it, since the author directs new users elsewhere.

**Note:** No longer maintained; the README points to https://github.com/K1D77A/lisp-pay.

**Upstream:** [Project source](https://github.com/K1D77A/stripe-against-the-modern-world)

**ocicl recipes:** [stripe-against-the-modern-world](https://github.com/ocicl/stripe-against-the-modern-world/blob/master/README.org)

**ocicl registry names:** `stripe-against-the-modern-world`

---
