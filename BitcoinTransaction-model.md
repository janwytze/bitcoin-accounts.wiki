### All the BitcoinTransaction model functions

**user**  
Get the user that belongs to this transaction
  
Returns:  
BitcoinUser model

Example:
```
//Transaction is some transaction object
$user = $transaction->user;
```
***
**other_user**  
Get the other user  
The other user is the user where the transaction goes to by a user to user transaction.
  
Returns:  
BitcoinUser model

Example:
```
//Transaction is some transaction
$user = $transaction->other_user;
```
***
**address**  
Get the address that received the transaction
  
Returns:  
BitcoinAddress model

Example:
```
//Transaction is some transaction
$address = $transaction->address;
```
***