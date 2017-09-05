# Definition
A "Pull credit Transfer" is when the authentication is done by the payer (mandatory) and the trigger is done by the payee.

# Why a pull credit transfer

The basic Credit Transfer was designed to transfer funds form account to account. When credit transfer need to be link smoothly with a purchase, it is more operationnal for the merchant to trigger the payment, even if it is a few seconds after the authentication (and acceptation) of the payer.

Thus, the merchant could access the same functions he already have with card systems:
* differ the fund transfer itself until the delivery is under process
* decrease the amount

# Flows for a pull credit transfer

<div>
          <a href=
             "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct010.pml">
            <img alt="Push credit transfer flow, SEPA example" width="100%" src=
		 "http://www.plantuml.com/plantuml/proxy?fmt=svg&amp;src=https://raw.githubusercontent.com/w3c/webpayments-methods-credit-transfer-direct-debit/gh-pages/sct010.pml"/></a>
	</div>

# Issues with the pull credit transfer

Even if those flows bring some improvments, there are still a lot of issues:
1. flows (6) and (7) should be normalised in some ways. If not, the will be impossible for any merchant to connect to any bank because they have no prior technical or contratual relationship.
1. Even if the merchant could wait to trigger the fund transfer, he should not wait too much. Indeed, even if there is the consent of the payer, the funds are not reserved in an escrow system. Thus, if another operation of the payer use the balance of the account, the credit transfer will not be submitted.
1. It is quite impossible for the bank of the payer to be sure that the merchant is a registered one and not a fake.