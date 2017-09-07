# Context

Payment Service Directive 2 (PSD2) is the new regulation affecting the payment industry in Europe. One of its goals is to encourage the use of Credit Transfer for online purchases. The main target is to have more competition with card schemes.

For successful deployment it will be important to address the issues highlighted in the previous pages (Pull credit transfer, Push Credit Transfer).

Main principles written in the directive:
1. the payer should undergo strong authentication by the bank in order for a credit transfer to be processed
2. Banks should provide  APIs so that any Payment Initiation Service Provider (PISP) can initiate a credit transfer. PISPs will be regulated and known by all other banks.

# Consequences of the PSD2

* The PISP could be the merchant Bank, but could also be a new entity dedicated to "payment initiation" and provide a service to the merchant
* The PISP could mange all credit transfer initiations, except payer authentication.
* the Bank of the payer could authenticate the PISP (issue raised) because the PISP is regulated
* the bank of the payer need only to provide an authentication mechanism to its client and is not oblige to provide a full interface to initate payement (and deploy App for example)

# Flows 

<div>
          <a href=
             "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct011.pml">
            <img alt="Push credit transfer flow, SEPA example" width="100%" src=
		 "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct011.pml"/></a>
	</div>

# Main advantage of those flows
These flows enable a very simple interface for the payer. Using the model of the Web Payments Working Group:
a payment app is reduced to a form filler with an account number. With the account number (IBAN in Europe), the PISP could:
1. infer the bank of the payer
2. infer the URL of the API of the Bank
3. put all the data (from the merchant & form the payer) into the Payer Bank API 
4. wait for the answer
5. inform the merchant