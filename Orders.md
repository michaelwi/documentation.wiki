<h1 id="overview">Overview</h1>

<h2 id="transactions-explanation"><a id="transactionsExplanation">Transactions explanation</a></h2>

<p>Example transactions sub-object:</p>

<div class="highlighter-rouge"><pre class="highlight"><code>   "transactions":{
      "items":[
         {
            "amount":"1000",
            "type":"record",
            "method":"CreditCard",
            "authorization": "auth code1",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First1 Last1",
               "creditCardExpires":"2020-10",
               "creditCardSecurityCode":"123"
            }
         },
         {
            "amount":"502.02",
            "type":"record",
            "method":"CreditCard",
            "authorization": "auth code2",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First2 Last2",
               "creditCardExpires":"2021-10",
               "creditCardSecurityCode":"124"
            }
         }
      ]
     }
</code></pre>
</div>

<p>API supports several transaction <code class="highlighter-rouge">type</code>s:</p>

<ul>
  <li><code class="highlighter-rouge">record</code> - used for situations, when transaction has already happened, and API only <em>records</em> the fact of transaction completion. Transactions of this type never fail. The most common scenario for transactions of this type is batch-uploading orders, which were paid by check or cash - and is limited to authorized staff. Another common scenario is recording credit-card payments performed using redirect through bank’s web-site.</li>
  <li><code class="highlighter-rouge">Capture</code> - used for situations, where customer has previously granted her authorization for charging the payment method. In other words, company has guarantee that transaction will succeed. The actual capture may happen synchronously or asynchronously (at the end of the day) - but it never fails.</li>
  <li><code class="highlighter-rouge">AuthorizeAndCapture</code> - used for situations, where there is no guarantee that transaction will succeed and real-time activity should take place to determine if authorization can be received. Transactions of this type can fail. Transactions of this type are always real-time.</li>
  <li><code class="highlighter-rouge">IOU</code> - used for scenarios, where customer promises to perform transaction at a later date. These transactions never fail, but company’s staff performs manual steps if and when the actual money transfer is complete.</li>
</ul>

<p>API supports several transaction <code class="highlighter-rouge">method</code>s:</p>

<ul>
  <li><code class="highlighter-rouge">Cash</code> - <code class="highlighter-rouge">methodDetails</code> should be left empty;</li>
  <li><code class="highlighter-rouge">Check</code> - <code class="highlighter-rouge">methodDetails</code> should include <code class="highlighter-rouge">payer</code>, and <code class="highlighter-rouge">checkNumber</code>;</li>
  <li><code class="highlighter-rouge">CreditCard</code> - <code class="highlighter-rouge">methodDetails</code> should include <code class="highlighter-rouge">payer</code>, <code class="highlighter-rouge">creditCardNumber</code>, <code class="highlighter-rouge">creditCardExpires</code>, and <code class="highlighter-rouge">creditCardSecurityCode</code> - if <code class="highlighter-rouge">type</code> is <code class="highlighter-rouge">AuthorizeAndCapture</code>;</li>
  <li><code class="highlighter-rouge">BankWire</code> - <code class="highlighter-rouge">methodDetails</code> should be left empty;</li>
  <li><code class="highlighter-rouge">BankDraft</code> - <code class="highlighter-rouge">methodDetails</code> should be left empty.</li>
</ul>

<p>Most common combinations of <code class="highlighter-rouge">type</code> and <code class="highlighter-rouge">method</code>:</p>

<ul>
  <li><code class="highlighter-rouge">"type": "record", "method": "CreditCard"</code> - used for credit-card payments performed using redirect through bank’s web-site;</li>
  <li><code class="highlighter-rouge">"type": "record", "method": "Cash"</code> - used to batch-upload orders accepted on paper;</li>
  <li><code class="highlighter-rouge">"type": "record", "method": "Check"</code> - used to batch-upload orders accepted on paper;</li>
  <li><code class="highlighter-rouge">"type": "Capture", "method": "BankDraft"</code> - used when customer has verified draft bank-account on file;</li>
  <li><code class="highlighter-rouge">"type": "AuthorizeAndCapture", "method": "CreditCard"</code> - used in regular online credit-card payment scenario, when direct integration with payment processor is available;</li>
  <li><code class="highlighter-rouge">"type": "IOU", "method": "BankWire"</code> - used in markets, where customers are allowed to pay with bank wire, and transaction is manually verified by staff at later date.</li>
</ul>

<p>Additional notes:</p>

<ul>
  <li>API validates which <code class="highlighter-rouge">type</code> and <code class="highlighter-rouge">method</code> combinations are allowed in every market;</li>
  <li>generally, multiple transactions are allowed on the order;</li>
  <li>currently our back-end system restrictions require all transactions on the order to be of the same <code class="highlighter-rouge">type</code> (but <code class="highlighter-rouge">method</code> can be different);</li>
  <li>“placeholder” transaction amount is available under certain circumstances (<code class="highlighter-rouge">"amount": "this.terms.total"</code>) - and automatically charges the amount equal to the order’s total;</li>
  <li>if multiple transactions are present on the order, using “placeholder” amount (<code class="highlighter-rouge">this.terms.total</code>) is not allowed;</li>
  <li>using “placeholder” transaction amount (<code class="highlighter-rouge">this.terms.total</code>) is only allowed for transactions of <code class="highlighter-rouge">AuthorizeAndCapture</code>, <code class="highlighter-rouge">Capture</code>, and <code class="highlighter-rouge">IOU</code> types (unlike <code class="highlighter-rouge">record</code>-type transactions, which always require explicit amount);</li>
  <li>currently it is possible to only charge single credit-card when making <code class="highlighter-rouge">AuthorizeAndCapture</code>-type of transactions - we will look into resolving this in the future (for <code class="highlighter-rouge">record</code>-type transactions, multiple payments can be correctly added to the order);</li>
  <li><code class="highlighter-rouge">record</code>-type transactions require <code class="highlighter-rouge">authorization</code> field to be populated.</li>
  <li><code class="highlighter-rouge">creditCardExpires</code> field expects the date in ISO format: <code class="highlighter-rouge">YYYY-MM</code>;</li>
  <li>transactions with zero/empty <code class="highlighter-rouge">amount</code> are ignored.</li>
</ul>

<h2 id="order-lifecycle-explanation"><a id="lifecycleExplanation">Order Lifecycle Explanation</a></h2>

<p>There are two main “parts” of the order lifecycle:</p>

<ul>
  <li>fulfillment (shipping);</li>
  <li>finance.</li>
</ul>

<p>As order goes through its life-cycle, it enters different states across these two “dimensions”:</p>

<ul>
  <li>not paid, nothing shipped;</li>
  <li>not paid, partially shipped (not common, but possible);</li>
  <li>partially paid, nothing shipped;</li>
  <li>partially paid, partially shipped (not common, but possible);</li>
  <li>fully paid, nothing shipped;</li>
  <li>fully paid, partially shipped;</li>
  <li>fully paid, fully shipped;</li>
  <li>etc</li>
</ul>

<p>To represent these possibilities, v5 API populates the following fields:</p>

<ul>
  <li><code class="highlighter-rouge">terms.total</code> - which is the total of the order, which customer is invoiced with;</li>
  <li><code class="highlighter-rouge">transactions.aggregate.amount</code> - which is the aggregate amount of all financial transactions associated with this order. For example:
    <ul>
      <li>if <code class="highlighter-rouge">transactions.aggregate.amount</code> is <code class="highlighter-rouge">0</code> - it means that order is not paid at all;</li>
      <li>if <code class="highlighter-rouge">transactions.aggregate.amount</code> is equal or above <code class="highlighter-rouge">terms.total</code> - it means that order is fully paid;</li>
      <li>if <code class="highlighter-rouge">transactions.aggregate.amount</code> is between <code class="highlighter-rouge">0</code> and <code class="highlighter-rouge">terms.total</code> - it means that order is partially paid.</li>
    </ul>
  </li>
  <li>similarly with <code class="highlighter-rouge">shipments.aggregate.lines.aggregate.quantity</code>. For example:
    <ul>
      <li>if <code class="highlighter-rouge">shipments.aggregate.lines.aggregate.quantity</code> is <code class="highlighter-rouge">0</code> - it means that order fulfillment/shipment has not even started. Nothing left warehouse for this order.</li>
      <li>if <code class="highlighter-rouge">shipments.aggregate.lines.aggregate.quantity</code> is above <code class="highlighter-rouge">0</code>, then shipment for the order has started.</li>
    </ul>
  </li>
</ul>

<p>For both of the aggregate fields, as always with v5 API: if they are not present in the response, then it means that information is not available (at least within the context of this call).</p>

<h1 id="samples">Samples</h1>

<h2 id="get-order-details"><a id="getOrderDetails">Get order details</a></h2>
<p>Available expansions:</p>

<ul>
  <li><code class="highlighter-rouge">customer</code></li>
  <li><code class="highlighter-rouge">lines</code></li>
</ul>

<p>Who is allowed to make this call:</p>

<ul>
  <li>owners of DSC where order was placed</li>
  <li>order owner</li>
</ul>

<h6 id="example-request-with-expansions">Example request with expansions:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>curl -i \
     -X GET \
     -H "Authorization: Bearer $UUIDLOGINTOKEN" \
     "https://hydra.unicity.net/v5-test/orders/2d26d782fd01ca1c99feeff834a75ebe774e0e3877dff7c24d977db88d5e5ee8?expand=customer,lines"
</code></pre>
</div>

<h6 id="example-response">Example response:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
   "customer":{
      "id":{
         "unicity":"15555555566"
      },
      "href":"https:\/\/hydra.unicity.net\/v5-test\/customers\/caaabd95720a2e095d7ecbd9dfe89267c08da4d145a95d309189cbd3bf1b0a3f"
   },
   "terms":{
      "discount":{
         "amount":0
      },
      "tax":{
         "amount":16.36
      },
      "freight":{
         "amount":0
      },
      "subtotal":233.65,
      "total":250.01,
      "pv":3
   },
   "lines":{
      "items":[
         {
            "item":{
               "id":{
                  "unicity":"19852"
               }
            },
            "terms":{
               "priceEach":233.65,
               "pvEach":3
            },
            "quantity":1
         }
      ]
   },
   "dateCreated":"2015-01-20T00:00:00-06:00",
   "id":{
      "unicity":"66-420157816"
   },
   "transactions":{
      "items":[
         {
            "amount":250.01,
            "authorization":"",
            "type":"record",
            "method":""
         }
      ]
   },
   "shipToAddress":{
      "address1":"55\/5-55\/5 Maharat Rd. T.Tarad",
      "address2":"A. Muessss",
      "city":"",
      "zip":"",
      "country":"TH"
   },
   "shipToName":{
      "firstName":"David",
      "lastName":"Davidson",
      "fullName":"David Davidson",
      "fullName@th":"David Davidson"
   },
   "shipToPhone":"039325555",
   "href":"https:\/\/hydra.unicity.net\/v5-test\/orders\/2d26d782fd01ca1c99feeff834a75ebe865c188230826402f07f9b35aaf1518c"
}
</code></pre>
</div>

<h2 id="create-an-order-with-offline-payment-created-as-paid-order"><a id="batchCreateOrder">Create an order with offline payment (created as paid order)</a></h2>

<h6 id="request">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=24552"
            },
            "quantity":3
         },
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=13117"
            },
            "quantity":1
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail": "test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"MY",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"90109"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/shippingmethods?type=NextDay"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"1000",
            "type":"record",
            "method":"CreditCard",
            "authorization": "auth code1",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First1 Last1",
               "creditCardExpires":"2020-10",
               "creditCardSecurityCode":"123"
            }
         },
         {
            "amount":"502.02",
            "type":"record",
            "method":"CreditCard",
            "authorization": "auth code2",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First2 Last2",
               "creditCardExpires":"2021-10",
               "creditCardSecurityCode":"124"
            }
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/orders"
</code></pre>
</div>

<h6 id="response">Response:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "customer": {
    "id": {
      "unicity": 36554001
    },
    "type": "Associate",
    "status": "Active"
  },
  "market": "MY",
  "lines": {
    "items": [
      {
        "quantity": 3,
        "item": {
          "id": {
            "unicity": "24552"
          }
        }
      },
      {
        "quantity": 1,
        "item": {
          "id": {
            "unicity": "13117"
          }
        }
      }
    ]
  },
  "shipToAddress": {
    "country": "MY",
    "state": "",
    "city": "Berlin",
    "zip": "90109",
    "address1": "Rotenarmeestrasse 1",
    "address2": ""
  },
  "shipToName": {
    "firstName": "First",
    "lastName": "Last"
  },
  "shipToEmail": "test@test.com",
  "shipToPhone": "555-555-5555",
  "notes": "please give me free shaker cup",
  "transactions": {
    "items": null
  },
  "shippingMethod": {
    "type": "NextDay",
    "location": ""
  },
  "dateCreated": "2015-08-03T15:21:18-06:00",
  "id": {
    "unicity": "60-415951054"
  },
  "terms": {
    "total": "880.86",
    "subtotal": "758",
    "tax": {
      "amount": "49.86"
    },
    "freight": {
      "amount": "73"
    },
    "discount": {
      "amount": "0"
    },
    "pv": "150"
  }
}
</code></pre>
</div>

<h2 id="create-order-with-credit-card-payment-germany"><a id="createOrderCreditCard">Create order with credit-card payment (Germany)</a></h2>

<h6 id="throws">Throws:</h6>
<ul>
  <li><code class="highlighter-rouge">402</code>/<code class="highlighter-rouge">3009</code>/<code class="highlighter-rouge">Could not authorize and capture credit card payment.</code></li>
</ul>

<h6 id="access-is-allowed-for">Access is allowed for:</h6>
<ul>
  <li>customer himself</li>
  <li>customer’s upline</li>
</ul>

<h6 id="request-1">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=25605"
            },
            "quantity":1
         },
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=27156"
            },
            "quantity":1
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail":"test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"DE",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"10117"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/shippingmethods?type=Economy"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"AuthorizeAndCapture",
            "method":"CreditCard",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First Last",
               "creditCardExpires":"2020-10",
               "creditCardSecurityCode":"123"
            }
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/customers/me/orders"
</code></pre>
</div>

<h2 id="create-order-and-customer-transactionally-with-credit-card"><a id="createOrderCustomer">Create order and customer transactionally with credit-card</a></h2>

<h6 id="throws-1">Throws:</h6>

<ul>
  <li><code class="highlighter-rouge">402</code>/<code class="highlighter-rouge">3009</code>/<code class="highlighter-rouge">Could not authorize and capture credit card payment.</code></li>
</ul>

<p>This call is similar in its business effect to “enrollment”, because it ends up creating a customer. Nevertheless,
this API-call belongs to <code class="highlighter-rouge">/orders</code> collection, because of its transactional guarantee: nothing gets created unless
the order can be successfully created.</p>

<h6 id="request-2">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "customer":{
      "mainAddress":{
         "city":"Berlin",
         "country":"DE",
         "state":"",
         "zip":"10117",
         "address1":"Rotenarmeestrasse 1",
         "address2":"",
         
      },
      "humanName":{
         "firstName":"First",
         "lastName":"Last"
      },
      "email":"test@test.com",
      "type":"Customer"
   },
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=25605"
            },
            "quantity":1
         },
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=27156"
            },
            "quantity":1
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail":"test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"DE",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"10117"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/shippingmethods?type=Economy"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"AuthorizeAndCapture",
            "method":"CreditCard",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First Last",
               "creditCardExpires":"2020-10",
               "creditCardSecurityCode":"123"
            }
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/orders"
</code></pre>
</div>

<h6 id="response-1">Response:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
   "market":"DE",
   "lines":{
      "items":[
         {
            "quantity":1,
            "item":{
               "id":{
                  "unicity":"25605"
               }
            }
         },
         {
            "quantity":1,
            "item":{
               "id":{
                  "unicity":"27156"
               }
            }
         }
      ]
   },
   "shipToAddress":{
      "country":"DE",
      "state":"",
      "city":"Berlin",
      "zip":"10117",
      "address1":"Rotenarmeestrasse 1",
      "address2":""
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToEmail":"test@test.com",
   "shipToPhone":"555-555-5555",
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"",
            "type":"AuthorizeAndCapture",
            "method":"CreditCard",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First Last",
               "creditCardExpires":"2020-10",
               "creditCardSecurityCode":"123"
            }
         }
      ]
   },
   "shippingMethod":{
      "type":"Economy",
      "location":""
   },
   "dateCreated":"2015-06-15T21:25:09-06:00",
   "customer":{
      "mainAddress":{
         "city":"Berlin",
         "country":"DE",
         "state":"",
         "zip":"10117",
         "address1":"Rotenarmeestrasse 1",
         "address2":""
      },
      "humanName":{
         "firstName":"First",
         "lastName":"Last"
      },
      "email":"test@test.com",
      "type":"Customer",
      "enroller":{
         "id":{
            "unicity":"2"
         }
      },
      "sponsor":{
         "id":{
            "unicity":"2"
         }
      },
      "id":{
         "unicity":"103685149"
      }
   },
   "id":{
      "unicity":"49-8997297"
   }
}
</code></pre>
</div>

<h2 id="create-order-and-customer-transactionally-with-cash-voucher"><a id="createOrderCustomerVoucher">Create order and customer transactionally with Cash voucher</a></h2>

<p>The idea behind this scenario is that customer places order with transaction being of <code class="highlighter-rouge">type=IOU</code> and using <code class="highlighter-rouge">method=Cash</code>, and gets back the Voucher (Voucher is returned by the API as part of <code class="highlighter-rouge">transactions</code>) upon order placement. User then uses this Voucher to complete the payment offline: walks to the bank or convenience store.</p>

<p>This kind of payments often requires specific <code class="highlighter-rouge">bankName</code>, which can be obtained from <a href="http://unicity.github.io/Hydra.php/docs/v5/examples/OrderTerms.html#calculateOrderTransactionsKR">/quotes API-call</a>.</p>

<h6 id="request-3">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "customer":{
      "mainAddress":{
         "city":"Berlin",
         "country":"CO",
         "state":"",
         "zip":"10117",
         "address1":"Rotenarmeestrasse 1",
         "address2":""
      },
      "humanName":{
         "firstName":"First",
         "lastName":"Last"
      },
      "enroller": {
          "href": "https://hydra.unicity.net/v5-test/customers?id.unicity=5444401"
      },
      "sponsor": {
          "href": "https://hydra.unicity.net/v5-test/customers?id.unicity=2"
      },
      "email":"test@test.com",
      "type":"Associate",
      "taxTerms": {
          "taxId": "1478284931"
      },
      "identification": {
          "documentId": "21478284931",
          "documentType": "NationalIdentity"
      },
      "coapplicant": {
          "type": "Spouse",
          "details": {
              "humanName": {
                  "firstName": "Spousefirst",
                  "lastName": "Spouselast"
              }
          }
      },
      "preferredLocale": "es-CO",
      "maritalStatus": "Married",
      "gender": "male",
      "faxNumber": "00000000",
      "signature": {
          "value": "test"
      }
   },
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=6100"
            },
            "quantity":1
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail":"test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"CO",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"10117"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/shippingmethods?type=WillCall&amp;location=Bogota, Recoger"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"IOU",
            "method":"Cash",
            "billToEmail": "bill@email.com",
            "methodDetails":{
                "bankName": "BALOTO"
            }
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/orders"
</code></pre>
</div>

<h6 id="response-2"><a id="createOrderCustomerVoucherResponse">Response</a>:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
  "market": "CO",
  "lines": {
    "items": [
      {
        "quantity": 1,
        "item": {
          "id": {
            "unicity": "6100"
          }
        }
      }
    ]
  },
  "shipToAddress": {
    "country": "CO",
    "state": "",
    "city": "Berlin",
    "zip": "10117",
    "address1": "Rotenarmeestrasse 1",
    "address2": ""
  },
  "shipToName": {
    "firstName": "First",
    "lastName": "Last"
  },
  "shipToEmail": "test@test.com",
  "shipToPhone": "555-555-5555",
  "notes": "please give me free shaker cup",
  "transactions": {
    "items": [
      {
        "amount": "130000",
        "type": "IOU",
        "method": "Cash",
        "methodDetails": {
          "bankName": "BALOTO",
          "billToEmail": "bill@email.com",
          "billToPhone": null,
          "iouReceipt": {
            "href": "https://checkout.payulatam.com/ppp-web-gateway-payu/app?vid=857022418Y01bcb1800995462Y52ec621cedce23b",
            "id": {
              "vendor": 857022418
            }
          }
        }
      }
    ]
  },
  "terms": {
    "total": "130000",
    "subtotal": "124000",
    "tax": {
      "amount": "17931"
    },
    "freight": {
      "amount": "6000"
    },
    "discount": {
      "amount": "0"
    },
    "pv": "30",
    "period": "2016-08"
  },
  "shippingMethod": {
    "type": "WillCall",
    "location": "Bogota, Recoger"
  },
  "currency": "COP",
  "dateCreated": "2016-11-03T17:26:47-06:00",
  "customer": {
    "humanName": {
      "firstName": "First",
      "lastName": "Last"
    },
    "mainAddress": {
      "city": "Berlin",
      "country": "CO",
      "state": "",
      "zip": "10117",
      "address1": "Rotenarmeestrasse 1",
      "address2": ""
    },
    "email": "test@test.com",
    "type": "Associate",
    "taxTerms": {
      "taxId": "1478215607",
      "taxIdExpires": null
    },
    "signature": {
      "value": "test"
    },
    "gender": "male",
    "enroller": {
      "href": "https://hydra.unicity.net/v5-test/customers/428389f7130e9042b79b9849ef27ab79",
      "id": {
        "unicity": 5444401
      }
    },
    "sponsor": {
      "href": "https://hydra.unicity.net/v5-test/customers/f0cbfab7062ed827a4e700264e473f1d",
      "id": {
        "unicity": 2
      }
    },
    "faxNumber": "00000000",
    "preferredLocale": "es-CO",
    "maritalStatus": "Married",
    "identification": {
      "documentId": "21478215607",
      "documentType": "NationalIdentity"
    },
    "coapplicant": {
      "details": {
        "humanName": {
          "firstName": "Spousefirst",
          "lastName": "Spouselast"
        }
      },
      "type": "Spouse"
    },
    "status": "Pending",
    "id": {
      "unicity": "200862758"
    },
    "href": "https://hydra.unicity.net/v5-test/customers/cc5ba07181149850c55ae1b66bce4c2e2920ee129c8dca528aae6d0317b5cd69",
    "password": {
      "value": "1111"
    }
  },
  "id": {
    "unicity": "58-8767243"
  },
  "href": "https://hydra.unicity.net/v5-test/orders/b343d2b8177b4a16b3c8a50b4d9b2e3cdf786305ff7c9fb8e6066ca30d58c528"
}
</code></pre>
</div>

<h2 id="create-order-and-customer-transactionally-with-bank-wire">Create order and customer transactionally with bank wire</h2>

<h6 id="request-4">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "customer":{
      "mainAddress":{
         "city":"Berlin",
         "country":"DE",
         "state":"",
         "zip":"10117",
         "address1":"Rotenarmeestrasse 1",
         "address2":"",
         
      },
      "humanName":{
         "firstName":"First",
         "lastName":"Last"
      },
      "email":"test@test.com",
      "type":"Customer"
   },
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=25605"
            },
            "quantity":1
         },
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=27156"
            },
            "quantity":1
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail":"test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"DE",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"10117"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/shippingmethods?type=Economy"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"IOU",
            "method":"BankWire",
            "methodDetails":{}
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/orders"
</code></pre>
</div>

<h2 id="create-order-and-customer-transactionally-with-optional-enroller">Create order and customer transactionally with optional enroller</h2>

<h6 id="throws-2">Throws:</h6>

<ul>
  <li><code class="highlighter-rouge">404</code>/<code class="highlighter-rouge">2007</code>/<code class="highlighter-rouge">Enroller not found</code></li>
  <li><code class="highlighter-rouge">402</code>/<code class="highlighter-rouge">3009</code>/<code class="highlighter-rouge">Could not authorize and capture credit card payment.</code></li>
</ul>

<h6 id="request-5">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "customer":{
      "mainAddress":{
         "city":"Berlin",
         "country":"DE",
         "state":"",
         "zip":"10117",
         "address1":"Rotenarmeestrasse 1",
         "address2":"",
         
      },
      "humanName":{
         "firstName":"First",
         "lastName":"Last"
      },
      "email":"test@test.com",
      "type":"Customer",
      "enroller": {
          "href": "https://hydra.unicity.net/v5-test/customers?id.unicity=3"
      }
   },
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=25605"
            },
            "quantity":1
         },
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=27156"
            },
            "quantity":1
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail":"test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"DE",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"10117"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/shippingmethods?type=Economy"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"AuthorizeAndCapture",
            "method":"CreditCard",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First Last",
               "creditCardExpires":"2020-10",
               "creditCardSecurityCode":"123"
            }
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/orders"
</code></pre>
</div>

<h2 id="create-order-with-bank-draft-payment-germany">Create order with bank draft payment (Germany)</h2>

<h6 id="throws-3">Throws:</h6>
<ul>
  <li><code class="highlighter-rouge">402</code>/<code class="highlighter-rouge">3010</code>/<code class="highlighter-rouge">Could not capture bank draft payment.</code></li>
</ul>

<h6 id="access-is-allowed-for-1">Access is allowed for:</h6>
<ul>
  <li>customer himself</li>
  <li>customer’s upline</li>
</ul>

<h6 id="request-6">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=25605"
            },
            "quantity":1
         },
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=27156"
            },
            "quantity":1
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail":"test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"DE",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"10117"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/shippingmethods?type=Economy"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"Capture",
            "method":"BankDraft",
            "methodDetails":{
            }
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/customers/me/orders"
</code></pre>
</div>

<h2 id="create-order-with-bank-wire-payment-germany">Create order with bank wire payment (Germany)</h2>

<h6 id="access-is-allowed-for-2">Access is allowed for:</h6>
<ul>
  <li>customer himself</li>
  <li>customer’s upline</li>
</ul>

<h6 id="request-7">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=25605"
            },
            "quantity":1
         },
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=27156"
            },
            "quantity":1
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail":"test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"DE",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"10117"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/shippingmethods?type=Economy"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"IOU",
            "method":"BankWire",
            "methodDetails":{
            }
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/customers/me/orders"
</code></pre>
</div>

<h2 id="create-dsc-order"><a id="createDSCOrder">Create DSC order</a></h2>
<p>Who is allowed to make this call:</p>

<ul>
  <li>owners/staff of the respective warehouse or DSC</li>
</ul>

<p>Other notes:</p>

<ul>
  <li><code class="highlighter-rouge">shipToAddress</code> and <code class="highlighter-rouge">shipToName</code> are optional for this call, unlike other order-create calls.</li>
  <li><strong>Important</strong>: as with all other API-calls for DSC, warehouse UUID is dynamic and should be received after owner/staff login with <code class="highlighter-rouge">GET /customers/me/managedWarehouses</code>. In order-create API-call warehouse UUID is used in two places:
    <ul>
      <li>POST URL itself;</li>
      <li>link to shipping method.</li>
    </ul>
  </li>
</ul>

<h6 id="example-request-with-expansions-1">Example request with expansions:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "customer":{
      "href":"https://hydra.unicity.net/v5-test/customers?unicity=36554001"
   },
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=20817"
            },
            "quantity":1
         }
      ]
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/warehouses/ffbc9c1ff60dca3d2d080b193edc5eee6a7fe79f332f8f6e71da335521bdbccd/shippingmethods?type=WillCall"
   },
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"record",
            "method":"Cash"
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/warehouses/ffbc9c1ff60dca3d2d080b193edc5eee6a7fe79f332f8f6e71da335521bdbccd/orders"
</code></pre>
</div>

<h2 id="create-dsc-order-and-customer"><a id="createDSCOrderCustomer">Create DSC order and customer</a></h2>
<p>Who is allowed to make this call:</p>

<ul>
  <li>owners/staff of the respective warehouse or DSC</li>
</ul>

<p>Other notes:</p>

<ul>
  <li><code class="highlighter-rouge">shipToAddress</code> and <code class="highlighter-rouge">shipToName</code> are optional for this call, unlike other order-create calls.</li>
  <li><strong>Important</strong>: as with all other API-calls for DSC, warehouse UUID is dynamic and should be received after owner/staff login with <code class="highlighter-rouge">GET /customers/me/managedWarehouses</code>. In order-create API-call warehouse UUID is used in two places:
    <ul>
      <li>POST URL itself;</li>
      <li>link to shipping method.</li>
    </ul>
  </li>
</ul>

<h6 id="example-request-with-expansions-2">Example request with expansions:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "customer":{
      "mainAddress":{
         "city":"Berlin",
         "country":"TH",
         "state":"",
         "zip":"10117",
         "address1":"Rotenarmeestrasse 1",
         "address2":""
      },
      "humanName":{
         "firstName":"First",
         "lastName":"Last",
         "firstName@th": "บริษัท",
         "lastName@th": "แพซซีพ"
      },
      "enroller": {
          "href": "https://hydra.unicity.net/v5-test/customers?id.unicity=5444401"
      },
      "sponsor": {
          "href": "https://hydra.unicity.net/v5-test/customers?id.unicity=2"
      },
      "email":"test@test.com",
      "taxTerms": {
        "taxId": "1443664749"  
      },
      "gender": "male",
      "type":"Associate",
      "depositBankAccount": {
        "accountNumber": "111",
        "bankName": "siam bank",
        "branchName": "ธนาคารธนชาต1",
        "bin": "0525",
        "branchNumber": "123",
        "accountHolder": "บริษ แพซซี",
        "routingNumber": "0140525",
        "accountType": "CheckingPersonal"
      }
   },
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net/v5-test/items?id.unicity=20818"
            },
            "quantity":1
         }
      ]
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net/v5-test/warehouses/ffbc9c1ff60dca3d2d080b193edc5eee6a7fe79f332f8f6e71da335521bdbccd/shippingmethods?type=WillCall"
   },
   "transactions":{
      "items":[
         {
            "amount":"this.terms.total",
            "type":"record",
            "method":"Cash"
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $HYDRAV5TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/warehouses/ffbc9c1ff60dca3d2d080b193edc5eee6a7fe79f332f8f6e71da335521bdbccd/orders"
</code></pre>
</div>

<h2 id="create-an-order-using-service-token-cs-agent-scenario"><a id="batchCreateOrderCS">Create an order using service-token (CS-agent scenario)</a></h2>

<p>This API-call is to create order using service-token or by employee having required privileges.</p>

<p>It allows to create order for any distributor.</p>

<p>As with other order-create API-calls, optional <code class="highlighter-rouge">market</code> parameter is available to choose origin for the order if destination (<code class="highlighter-rouge">shipToAddress.country</code>) is a different country. This allows to place cross-border orders.</p>

<h6 id="request-8">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "customer": {
       "href": "https://hydra.unicity.net//customers?id.unicity=97988865"
   },
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net//items?id.unicity=27051"
            },
            "quantity":3
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail": "test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"SG",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"90109"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net//shippingmethods?type=Economy"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"10",
            "type":"record",
            "method":"CreditCard",
            "authorization": "auth code1",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First1 Last1",
               "creditCardExpires":"2020-10"
            }
         },
         {
            "amount":"2.02",
            "type":"record",
            "method":"CreditCard",
            "authorization": "auth code2",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First2 Last2",
               "creditCardExpires":"2021-10"
            }
         }
      ]
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $SERVICE_OR_EMPLOYEE_TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/orders"
</code></pre>
</div>

<h6 id="response-3">Response:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "customer": {
    "id": {
      "unicity": 97988865
    },
    "type": "Associate",
    "status": "Active"
  },
  "market": "SG",
  "lines": {
    "items": [
      {
        "quantity": 3,
        "item": {
          "id": {
            "unicity": "27051"
          }
        }
      }
    ]
  },
  "shipToAddress": {
    "country": "SG",
    "state": "",
    "city": "Berlin",
    "zip": "90109",
    "address1": "Rotenarmeestrasse 1",
    "address2": ""
  },
  "shipToName": {
    "firstName": "First",
    "lastName": "Last"
  },
  "shipToEmail": "test@test.com",
  "shipToPhone": "555-555-5555",
  "notes": "please give me free shaker cup",
  "transactions": {
    "items": null
  },
  "shippingMethod": {
    "type": "Economy",
    "location": ""
  },
  "dateCreated": "2015-10-14T15:20:08-06:00",
  "id": {
    "unicity": "65-415942902"
  },
  "href": "https://hydra.unicity.net/v5-test/orders/4134f468b64bc195b61a85e1808320caac67545cb109dc2e082f944ca19726bb",
  "terms": {
    "total": "134.82",
    "subtotal": "120",
    "tax": {
      "amount": "8.82"
    },
    "freight": {
      "amount": "6"
    },
    "discount": {
      "amount": "0"
    },
    "pv": "0"
  }
}
</code></pre>
</div>

<h2 id="create-an-order-for-specific-volume-period"><a id="batchCreateOrderWithPeriodCS">Create an order for specific volume-period</a></h2>

<p>You can use <code class="highlighter-rouge">terms.period</code> to /attempt/ to control volume-period, where order will be accounted in.</p>

<p>It is not guaranteed that API or back-end system will accept it. This depends on multiple business rules.</p>

<p>To check, which volume-periods can be used, please use <a href="OrderTerms.html#calculateOrderPeriodMY">/quotes API-call</a>.</p>

<h6 id="request-9">Request:</h6>
<div class="highlighter-rouge"><pre class="highlight"><code>cat &lt;&lt;EOF |
{
   "customer": {
       "href": "https://hydra.unicity.net//customers?id.unicity=97988865"
   },
   "lines":{
      "items":[
         {
            "item":{
               "href":"https://hydra.unicity.net//items?id.unicity=27051"
            },
            "quantity":3
         }
      ]
   },
   "shipToName":{
      "firstName":"First",
      "lastName":"Last"
   },
   "shipToPhone":"555-555-5555",
   "shipToEmail": "test@test.com",
   "shipToAddress":{
      "city":"Berlin",
      "country":"SG",
      "state":"",
      "address1":"Rotenarmeestrasse 1",
      "zip":"90109"
   },
   "shippingMethod":{
      "href":"https://hydra.unicity.net//shippingmethods?type=Economy"
   },
   "notes":"please give me free shaker cup",
   "transactions":{
      "items":[
         {
            "amount":"10",
            "type":"record",
            "method":"CreditCard",
            "authorization": "auth code1",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First1 Last1",
               "creditCardExpires":"2020-10"
            }
         },
         {
            "amount":"2.02",
            "type":"record",
            "method":"CreditCard",
            "authorization": "auth code2",
            "methodDetails":{
               "creditCardNumber":"4111111111111111",
               "payer":"First2 Last2",
               "creditCardExpires":"2021-10"
            }
         }
      ]
   },
   "terms": {
       "period": "2016-10"
   }
}
EOF
curl -i \
     -X POST \
     -H "Authorization: Bearer $SERVICE_OR_EMPLOYEE_TOKEN" \
     -H "Content-Type: application/json" \
     -d @- \
     "https://hydra.unicity.net/v5-test/orders"
</code></pre>
</div>