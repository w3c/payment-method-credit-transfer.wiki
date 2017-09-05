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

# Proposal for WebPayment Push Credit Transfer

In order to cope with the issues previously highlighted, we propose a flow diagram.

<div>
          <a href=
             "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct009.pml">
            <img alt="Push credit transfer flow, SEPA example" width="100%" src=
		 "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct009.pml"/></a>
	</div>

Even if those flows give improvments, there are still issues:
1. account of the payee should not be tampered during the flow (1), if not the money will reach another account
2. the merchant should be abble to control the validity of the information of the bank (that is the data of the payment status report) in order to be sure that the credit transfer is correctly initiated

Furthermore, it si impossible for the merchant to finally change the amount (for example, if part of items are not available at same time) or to differ the payment. delay the payment is required wiith some legislation in order to synchronise the payment with the delivery.