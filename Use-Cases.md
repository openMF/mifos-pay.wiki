Each use case in the core module is a standalone feature of the wallet framework.

Each use case has a set of request values that can be passed to the use case execution and a set of response value that the client can get back after the execution is completed. These use cases should be executed from the presenters in the client app by using [UseCaseHandler](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/base/UseCaseHandler.java)

Currently, the following use cases are available - 

* [AuthenticateUser](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/domain/usecase/AuthenticateUser.java) - Authentication using the self service apis.     
_RequestValues_ - username, password  
_ResponseValues_ - The authenticated user  

* [FetchWallet](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/domain/usecase/FetchWallet.java) - Fetches the wallet account for the client using the wallet savingsProductId defined in the core module.   
_RequestValues_ - clientId  
_ResponseValues_ - The wallet account associated with the client  

* [FetchAccounts](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/domain/usecase/FetchAccounts.java) - Fetches all the savings account for the client   
_RequestValues_ - clientId   
_ResponseValues_ - List of accounts  

* [SearchClient](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/domain/usecase/SearchClient.java) - Finds the client using the vpa provided   
_RequestValues_ - vpa/externalId of the client   
_ResponseValues_ - List of search results

* [TransferFunds](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/domain/usecase/TransferFunds.java) - Makes a funds transfer between the two wallet accounts using third party transfer from self service apis.    
_RequestValues_ - fromClientId, toClientId, amount

* [FetchAccountTransactions](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/domain/usecase/FetchAccountTransactions.java) - Fetches the recent transactions for the account  
_RequestValues_ - accountId  
_ResponseValues_ - List of transactions

* [FetchClientData](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/domain/usecase/FetchClientData.java) - Fetches the details of a client  
_RequestValues_ - clientId (optional)   
_ResponseValues_ - Client details

* [RegisterUser](https://github.com/openMF/mobile-wallet/blob/master/core/src/main/java/org/mifos/mobilewallet/core/domain/usecase/RegisterUser.java) - Creates a new user in the fineract backend: creates a new self service user, creates a new client and creates a new wallet account.  
_RequestValues_ - RegisterPayload 