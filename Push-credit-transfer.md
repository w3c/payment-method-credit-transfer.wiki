# Introduction to the Push Credit Transfer

As we have already seen, the initiation of the credit transfer had 2 main functions:

* the authentication of the payer, that is the authentication of the owner of the account (this point is mandatory or by the bank or by the regualtion)
* the trigger of the credit transfer.

Actually, those two functions are often mixed and the authentication also triggered the credit transfer.

# Definitions

We named "push Credit Transfer" a credit transfer where the authentication and the trigger are done by the payer.

a "Pull credit Transfer" is when the authentication is done by the payer (mandatory) and the trigger is done by the payee.

# Bill presentment issues in the context of the webpayment

<div>
          <a href=
             "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct008.pml">
            <img alt="Push credit transfer flow, SEPA example" width="100%" src=
		 "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct008.pml"/></a>
	</div>

# Proposal for WebPaymùent Push Credit Transfer

In order to cope with the issues previously highlighted, we propose a flow diagram.

<div>
          <a href=
             "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct009.pml">
            <img alt="Push credit transfer flow, SEPA example" width="100%" src=
		 "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct009.pml"/></a>
	</div>

Even if those flows give improvments, there are still issues:
1. account of the payee should not be tampered during the 