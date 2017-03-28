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