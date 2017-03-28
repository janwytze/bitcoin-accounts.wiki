### A list of all the facade functions

**getAccount**  
Get a BitcoinUser model by name.  
  
Parameters:
* name: The bitcoin user name
  
Returns:  
BitcoinUser model

Example:
```
$user = Bitcoin::getAccount('test');
```
***
**findAccount**  
Get a BitcoinUser model by id.  
  
Parameters:
* id: The bitcoin user id
  
Returns:  
BitcoinUser model

Example:
```
$user = Bitcoin::findAccount(1);
```
***
**createAccount**  
Create a bitcoin user and return the BitcoinUser model.  
  
Parameters:
* name: The bitcoin user name
  
Returns:  
BitcoinUser model

Example:
```
$user = Bitcoin::createAccount('test');
```
***
**getOrCreateAccount**  
Create a bitcoin user an return the BitcoinUser model, if the user already exists return the BitcoinUser model.  
  
Parameters:
* name: The bitcoin user name
  
Returns:  
BitcoinUser model

Example:
```
$user = Bitcoin::getOrCreateAccount('test');
```
***
**createAddress**  
Create a address for an user and return the BitcoinAddress model. If no BitcoinUser model is given the address will be used as a return address(Transaction change will go to these addresses).  
  
Parameters:
* user(optional): A BitcoinUser model.
  
Returns:  
BitcoinAddress model

Example:
```
$user = Bitcoin::getOrCreateAccount('test');
$address = Bitcoin::createAddress($user)->address;
```
***
**deleteAccount**  
Delete an account. 
  
Parameters:
* user: A BitcoinUser model.
  
Returns:  
void

Example:
```
$user = Bitcoin::getAccount('test');
Bitcoin::deleteAccount($user);
```
***
**mergeAccount**  
Merge 2 accounts. The balance and addresses will be transferred to the first account, and the second account will get deleted.
  
Parameters:
* user: A BitcoinUser model.
* mergeuser: A BitcoinUser model, this user will get removed.
  
Returns:  
boolean

Example:
```
$user1 = Bitcoin::getAccount('test1');
$user2 = Bitcoin::getAccount('test2');
Bitcoin::mergeAccount($user1, $user2);
```
***
**setAddressUser**  
Change the account from an address.
  
Parameters:
* user: A BitcoinUser model.
* address: A BitcoinAddress model.
  
Returns:  
boolean

Example:
```
$user = Bitcoin::getAccount('test');
if ($user->addresses->count() > 0) {
    $address = $user->addresses[0];
    $user2 = Bitcoin::getAccount('test2');
    Bitcoin::setAddressUser($user2, $address);
}
```
***

**sendToUser**  
Send bitcoins to an user.
  
Parameters:
* fromuser: A BitcoinUser model.
* touser: A BitcoinUser model.
* amount: The amount of bitcoins to send.
  
Returns:  
boolean

Example:
```
$fromuser = Bitcoin::getAccount('test');
$touser = Bitcoin::getAccount('test2');
Bitcoin::sendToUser($fromuser, $touser, 0.001);

```
***
**sendToAddress**  
Send bitcoins to an address.
  
Parameters:
* user: A BitcoinUser model.
* address: The address where the bitcoins will go to.
* amount: The amount of bitcoins to send.
* fee(optional): The amount of fee. When null it will use the config fee.
  
Returns:  
The txid

Example:
```
$user = Bitcoin::getAccount('test');
Bitcoin::sendToAddress($user, '18tEkjU2NKULpjq7RaW4x5CJoJ2UJw4Z2E', 0.001);

```
***
**holdSendToAddress**  
Set a transaction in the hold transactions. These will be send later.
  
Parameters:
* user: A BitcoinUser model.
* type: "mass" or "single" a mass transaction contains multiple transactions, so requires less memory.
* address: The address where the bitcoins will go to.
* amount: The amount of bitcoins to send.
* fee(optional): The amount of fee. When null it will use the config fee.
  
Returns:  
void  
There is no txid because the transaction isn't send yet.

Example:
```
$user = Bitcoin::getAccount('test');
Bitcoin::holdSendToAddress($user, 'single', '18tEkjU2NKULpjq7RaW4x5CJoJ2UJw4Z2E', 0.001);

```
***
**getRemovedUsersWithBalance**  
Get all the removed users that have a balance. So no bitcoins will get waisted.
  
Returns:  
void  
An array with removed BitcoinUser models that have balance.

Example:
```
$removedAccounts = Bitcoin::getRemovedUsersWithBalance();

```
***
**emptyAccountToAddress**  
Fully empty an account to an address.
  
Parameters:
* user: A BitcoinUser model.
* address: The address where the bitcoins will go to.
* fee(optional): The amount of fee. When null it will use the config fee.
  
Returns:  
The txid

Example:
```
$user = Bitcoin::getAccount('test');
Bitcoin::emptyAccountToAddress($user, '18tEkjU2NKULpjq7RaW4x5CJoJ2UJw4Z2E');

```
***
**emptyAccountToUser**  
Fully empty an account to an user.
  
Parameters:
* user: A BitcoinUser model.
* touser: A BitcoinUser model where to coins will go to.
  
Returns:  
boolean

Example:
```
$fromuser = Bitcoin::getAccount('test1');
$touser = Bitcoin::getAccount('test2');
Bitcoin::emptyAccountToAddress($fromuser, $touser);

```
***
**validateAddress**  
Validate a bitcoin address
  
Parameters:
* address: The bitcoin address to validate.
  
Returns:  
boolean  
true is address is valid

Example:
```
$valid = Bitcoin::validateAddress('18tEkjU2NKULpjq7RaW4x5CJoJ2UJw4Z2E');
echo ($valid ? 'Address is valid' : 'Address is not valid');

```
***