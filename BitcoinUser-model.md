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