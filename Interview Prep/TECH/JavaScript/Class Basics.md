```
class BankAccount {
	constructor(accNum, accHolderName, balance = 0) {
		this.accNum = accNum;
		this.accHolderName = accHolderName;
		this.balance = balance;
	}
	
	//Instance Method
	deposit(val) {
		this.balance += val;
		console.log(`Deposited ${val}. Balance: ${this.balance}`)
	}

	//Instance Method
	withdraw(val) {
		this.balance -= val;
		console.log(`Withdrawn ${val}. Balance: ${this.balance}`)
	}
}

  

const kartikAccount = new BankAccount("kg100", "kartik-g");
kartikAccount.deposit(100);
kartikAccount.deposit(100);
kartikAccount.withdraw(100)
```