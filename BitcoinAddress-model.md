### All the BitcoinAddress model functions

**user**  
Get the user that owns this address
  
Returns:  
BitcoinUser model

Example:
```
//Address is some address object
$user = $address->user;
```
***
**transacctions**  
Get the transactions to this address.
  
Returns:  
BitcoinTransaction collection

Example:
```
//Address is some address object
$transactions = $address->transactions;
```
***