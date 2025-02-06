Linked Lists (unlike arrays) are not in contiguous spaces of memory.

Big O:
	![[LL+vs+Array+-+BigO.pdf]]
	Linked Lists are better for Shift and Unshift operations.
	Arrays are better for Pop and Lookup by Index operations.
	Rest of the operations are same.
LL Constructor:
	```
	class LinkedList { // const newLinkedList = new LinkedList(4);
		constructor(value) { //creates a new node
			const newNode = new Node(value);
			this.head = newNode;
			this.tail = this.head;
			this.length = 1;
		}
		push(value) { //creates a new node and add to the list
		}
		unshift(value) { //creates a new node and add to the beginning
		}
		insert(index, value) { //creates a new node and add at the index
		}
	}
	since "create" is a common functionality for all the above class methods we create a separate class for it
	class Node { // const newNode = new Node(4);
		constructor(value) {
			this.value = value;
			this.next = null;
		}
	}
	```
Push (Add item to the end of LL):
	```
	push(value) {
		const newNode = new Node(value);
		if(!this.head) {
			this.head = newNode;
			this.tail = newNode;
		} else {
			this.tail.next = newNode;
			this.tail = newNode;
		}
		this.length++;
		return this;
	}
	```
Pop (Remove item from end and return the removed item):
	```
	pop(value) {
		if(!this.head) return;
		let temp = this.head;
		let pre = this.head;
		while(temp.next) {
			pre = temp;
			temp = temp.next;
		}
		this.tail = pre;
		this.tail.next = null;
		this.length--;
		if(this.length === 0) {
			this.head = null;
			this.tail = null;
		}
		return temp;
	}
	```
Unshift (Add item to the beginning):
	```
	unshift(value) {
		const newNode = new Node(value);
		if(!this.head) {
			this.head = newNode;
			this.tail = this.head;
		} else {
			newNode.next = this.head;
			this.head = newNode;
		}
		this.length++;
		return this;
	}
	```
Shift (Remove item from the beginning and return it):
	```
	shift(value) {
		if(!this.head) return;
		let temp = this.head;
		this.head = this.head.next;
		temp.next = null;
		this.length--;
		if(this.length === 0) this.tail = null;
		return temp;
	}
	```
Get (Get the node at the index):
	```
	get(index) {
		if(!this.head || index < 0 || index >= this.length) return;
		let temp = this.head;
		for(let i = 0; i < index; i++) {
			temp = temp.next;
		}
		return temp;
	}
	```
Set (Set a new value at the index):
	```
	set(value, index) {
		let temp = this.get(index);
		if(temp) {
			temp.value = value;
			return true;
		}
		return false;
	}
	```
Insert (Add a new node at an index):
	```
	insert(value, index) {
		if(index < 0 || index > this.length) return;
		if(index === 0) return this.unshift(value);
		if(index === this.length) return this.push(value);
		const newNode = new Node(value);
		let temp = this.get(index - 1);
		newNode.next = temp.next;
		temp.next = newNode;
		this.length++;
		return this;
	}
	```
Remove (Remove an item at an index):
	```
	remove(index) {
		if(this.length === 0) return;
		if(index < 0 || index >= this.length) return;
		if(index === 0) return this.shift();
		if(index === this.length - 1) return this.pop();
		const pre = this.get(index - 1);
		const temp = pre.next;
		pre.next = temp.next;
		temp.next = null;
		this.length--;
		return temp;
	}
	```
Reverse:
	```
	reverse() {
		let temp = this.head;
		this.head = this.tail;
		this.tail = temp;
		let next = temp.next;
		let prev = null;
		for(let i = 0; i < this.length; i++) {
			next = temp.next;
			temp.next = prev;
			prev = temp;
			temp = next;
		}
		return this;
	}
	```