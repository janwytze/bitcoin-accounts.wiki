### All the BitcoinUser model functions

**addresses**  
Get the addresses of an user
  
Returns:  
Collection of BitcoinAddress

Example:
```
$user = Bitcoin::getAccount('test');
$addresses = $user->addresses;
```
***
**transactions**  
Get the transactions of an user
  
Returns:  
Collection of BitcoinTransaction

Example:
```
$user = Bitcoin::getAccount('test');
$transactions = $user->transactions;
```
***
**balance**  
Get the balance of an user
  
Returns:  
The user balance

Example:
```
$user = Bitcoin::getAccount('test');
$balance = $user->balance();
```
***
**createAddress**  
Create an address for the user
  
Returns:  
A BitcoinAddress model

Example:
```
$user = Bitcoin::getAccount('test');
$address = $user->createAddress();
```
***
**sendToAddress**  
Send bitcoins to an address  
  
Parameters:
* address: The bitcoin address
* amount: The amount of bitcoins
* fee(optional): The amount of fee, when empty it will get the fee from the config
  
Returns:  
The txid

Example:
```
$user = Bitcoin::getAccount('test');
$user->sendToaddress('18tEkjU2NKULpjq7RaW4x5CJoJ2UJw4Z2E', 0.001);
```
***
**sendToUser**  
Send bitcoins to another user  
  
Parameters:
* user: A BitcoinUser model
* amount: The amount of bitcoins
  
Returns:  
boolean

Example:
```
$user = Bitcoin::getAccount('test');
$touser = Bitcoin::getAccount('test2');
$user->sendToaddress($touser, 0.001);
```
***
**setAddressUser**  
Move an address to an user
  
Parameters:
* address: A BitcoinAddress model
  
Returns:  
boolean

Example:
```
$user = Bitcoin::getAccount('test');
if ($user->addresses->count() > 0) {
    $touser = Bitcoin::getAccount('test2');
    $touser->setAddressUser($user->addresses->first());
}
```
***
**emptyAccountToAddress**  
Empty the balance of the account to an address
  
Parameters:
* address: The bitcoin address
* fee(optional): The amount of fee, when empty it will get the fee from the config
  
Returns:  
The txid

Example:
```
$user = Bitcoin::getAccount('test');
$user->emptyAccountToAddress('18tEkjU2NKULpjq7RaW4x5CJoJ2UJw4Z2E');
```
***
**emptyAccountToUser**  
Empty the balance of the account to another user
  
Parameters:
* user: A BitcoinUser model
  
Returns:  
void

Example:
```
$fromuser = Bitcoin::getAccount('test');
$touser = Bitcoin::getAccount('test2');
$fromuser->emptyAccountToUser($touser);
```