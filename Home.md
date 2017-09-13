
<h4 id="examples-per-resource">Examples per resource:</h4>
<ul>
  <li><a href="examples/Corsorigins.html">CORS Whitelist</a></li>
  <li><a href="examples/Customers.html">Customers</a></li>
  <li><a href="examples/CustomerSites.html">CustomerSites</a></li>
  <li><a href="examples/WhoAmI.html">WhoAmI</a></li>
  <li><a href="examples/ReportRuns.html">ReportRuns</a></li>
  <li><a href="examples/OpportunityMemberships.html">OpportunityMemberships</a></li>
  <li><a href="examples/Orders.html">Orders</a></li>
  <li><a href="examples/RMAs.html">RMAs</a></li>
  <li><a href="examples/Shipments.html">Shipments</a></li>
  <li><a href="examples/Autoorders.html">Autoorders</a></li>
  <li><a href="examples/Creditcardaliases.html">Creditcardaliases</a></li>
  <li><a href="examples/Orderlines.html">Orderlines</a></li>
  <li><a href="examples/OrderTerms.html">Quotes</a></li>
  <li><a href="examples/LoginTokens.html">LoginTokens</a></li>
  <li><a href="examples/Catalogs.html">Catalogs</a></li>
  <li><a href="examples/Warehouses.html">Warehouses</a></li>
  <li><a href="examples/ShippingMethods.html">ShippingMethods</a></li>
  <li><a href="examples/Regions.html">Regions</a></li>
  <li><a href="examples/PasswordResetTokens.html">PasswordResetTokens/PasswordCreateTokens</a></li>
  <li><a href="examples/Events.html">Events</a></li>
  <li><a href="examples/Rights.html">Rights</a></li>
  <li><a href="examples/Validations.html">Validations</a></li>
  <li><a href="examples/DepositBankAccount.html">DepositBankAccount</a></li>
  <li><a href="examples/Addresses.html">Addresses</a></li>
  <li><a href="examples/CreditNotes.html">CreditNotes</a></li>
</ul>

<h4 id="qa">Q&amp;A</h4>
<ol>
  <li><a id="qa1"></a>How to enroll an Associate representing a business-entity and having a spouse as co-applicant? - <a href="https://gist.github.com/dimitry12/78ca65fd531e680dca41729d90b259d1">Gist</a></li>
  <li><a id="qa2"></a>How to get (anonymously) basic information about a distributor? - <a href="https://hydraqa.unicity.net/v5-test/customers.js?callback=angular.callbacks._5&amp;expand=customer,profilePicture&amp;id.unicity=5428201">GET request</a></li>
  <li><a id="qa3"></a>How to place unpaid order for futher processing by customer-support staff? - <a href="https://gist.github.com/dimitry12/e1256552e1a9e452d0354574119e5469">Gist</a></li>
  <li><a id="qa4"></a>How to add payment/transaction to an order? - <a href="https://gist.github.com/dimitry12/b993524cb52671a2a4258d766b5db6ca">Gist</a>. Known issues:
    <ul>
      <li>Can’t add multiple payments. Added payment replaces payment on the order.</li>
    </ul>
  </li>
  <li><a id="qa5"></a>How to tokenize credit-card into CC-alias list and place an order with CC-alias? - <a href="https://gist.github.com/dimitry12/df0b5ca76d3df210b93057c4ca6cfcd0">Gist</a></li>
  <li><a id="qa6"></a>How to use credit-card token (vault’s response) as payment method? - <a href="https://gist.github.com/dimitry12/312be3daa6efc0b70140017cbe8015e9">Gist</a></li>
  <li><a id="qa7"></a>How to use credit-card token (vault’s response) as payment method for order? - <a href="https://gist.github.com/dimitry12/f34f2d022323a78e7944e8f053b46abf">Gist</a></li>
  <li><a id="qa8"></a>How to specify sponsor and/or enroller by name instead of numeric ID during enrollment? - <a href="https://gist.github.com/dimitry12/0af9d0541434c4f851f8bba620afdc73">Gist</a></li>
  <li><a id="qa9"></a>How to create an enrollment with autoorder, such that First autoorder is generated 3 months after enrollment? - <a href="https://gist.github.com/dimitry12/0d6dd64a3bf43e08ee89c5fc664ee0ec">Gist</a></li>
  <li><a id="qa10"></a>How to epxlicitly specify, as part of enrollment, different addresses for shipping order, billing for each transaction, main customer’s address, autoorders shipping, and billing for autoorder’s payment method? - <a href="https://gist.github.com/dimitry12/2939275b9d38a2fd73c27844a8d8c11b">Gist</a></li>
  <li><a id="qa11"></a>How to use StoreCredit to partially pay for the order and use CreditCard for the remaining balance (the same works for CreditCardAlias)? - <a href="https://gist.github.com/dimitry12/81e784f6093ea9b7191a3065d7f64515">Gist</a></li>
  <li><a id="qa12"></a>How to create a Korea distributor and make all aux requests? - <a href="https://gist.github.com/dimitry12/ac361a6dd781cde869d843b85b9af56a">Gist</a></li>
  <li><a id="qa13"></a>How to manage autoorders? - <a href="https://gist.github.com/dimitry12/1521e50e79796bf36418ff6973f24569">Gist</a></li>
  <li><a id="qa14"></a>How to lookup Korea addresses? - <a href="https://gist.github.com/dimitry12/83c87e00bc4e7d09ab6914cd3413e9c4">Gist</a></li>
  <li><a id="qa15"></a>How to control PV period? - <a href="./qa15.html">Page</a></li>
</ol>

<h4 id="conventions-and-overrides"><a id="cc"></a>Conventions and overrides:</h4>
<ul>
  <li>authorization is performed using <code class="highlighter-rouge">Authorization</code> HTTP-header with value looking like <code class="highlighter-rouge">Bearer TOKEN</code>, where <code class="highlighter-rouge">TOKEN</code> is either <code class="highlighter-rouge">username:password</code> for general API-access or uuid-like token produced by <a href="examples/LoginTokens.html">LoginTokens</a>-resource.</li>
  <li>URLs without extension (like: <code class="highlighter-rouge">https://hydra.unicity.net/v5/customers?email=dzmitry@pletnikau.com</code>) default to JSON response format</li>
  <li>JSONP is forced using <code class="highlighter-rouge">.js</code> extension, like: <code class="highlighter-rouge">https://hydra.unicity.net/v5/customers.js?email=dzmitry@pletnikau.com</code>. To set callback name for JSONP, use <code class="highlighter-rouge">callback</code> GET-parameter, like <code class="highlighter-rouge">https://hydra.unicity.net/v5/customers.js?email=dzmitry@pletnikau.com&amp;callback=function1</code>. If <code class="highlighter-rouge">callback</code> GET-parameter is not set, then JSONP behaves much like regular JSON-response and is not wrapped with callback.</li>
  <li>to override HTTP verb, use <code class="highlighter-rouge">_httpMethod</code> GET-parameter with GET requests. Possible values are <code class="highlighter-rouge">GET</code>, <code class="highlighter-rouge">POST</code>, <code class="highlighter-rouge">HEAD</code>. This is extremely useful when using JSONP as JSONP is essentially GET-only.</li>
  <li>to override/set HTTP request body (POST-body), use <code class="highlighter-rouge">_httpBody</code> GET-parameters. This is usually used with <code class="highlighter-rouge">_httpMethod=POST</code> as part of JSONP-request.</li>
  <li>to override/set HTTP <code class="highlighter-rouge">Authorization</code> header, use <code class="highlighter-rouge">_httpHeaderAuthorization</code> GET-parameter, which together with value usually looks like <code class="highlighter-rouge">_httpHeaderAuthorization=Bearer%20username:password</code></li>
  <li><code class="highlighter-rouge">X-Request-UUID</code>-header is being returned with each API-response. Please, provide it with reports about API-problems.</li>
</ul>
