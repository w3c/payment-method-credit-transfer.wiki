# Context
The PSD2 (Payment service Directive number 2), a new reglementation for all payment industry in Europe, aims to encourage the use of Credit Transfer for web purchase. The main target is to have more competition with card schemes.

However, the issues highlighted in the previous pages (Pull credit transfer, Push Credit Transfer) should be addressed.

Main principles written in the directive:
1. the payer should perform a strong authentication to his bank in order for a credit transfer to be processed
1. A new type of entity, the Payment Initiation Service Provider is created (PISP). Those entity will be regulated, and known by all other banks
1. the Bank of the Payer should provide an API in order for any PISP to initiate a credit transfer

# Consequences of the PSD2

* PISP could be the merchant Bank, but could also be a new entity dedicated to "payment initaition" and providing a service to the merchant
* PISP could mange all the credit transfer initiation, except the authentication of the payer 
* the Bank of the payer could authenticate the PISP (issue raised) because the PISP is regulated
* the bank of the payer need only to provide an authentication mechanism to its client and is not oblige to provide a full interface to initate payement (and deploy App for example)

# Flows 

<div>
          <a href=
             "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct011.pml">
            <img alt="Push credit transfer flow, SEPA example" width="100%" src=
		 "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct011.pml"/></a>
	</div>