Big O is a way of measuring how efficient your code is.
1. Time Complexity
2. Space Complexity

Time Complexity:
	Omega - Best Case
	Theta - Average Case
	Omicron (O) - Worst Case
	O(n):
		 O of N operation. 
		 We pass the function the number n and this ran n times.
		```
		 function logItems(n) {
			 for(let i = 0; i < n; i++) {
				 console.log(i)
			 }
		 }
		 logItems(10) // 0 1 2 3 4 5 6 7 8 9
		```
	Drop Constants:
		```
		 function logItems(n) {
			 for(let i = 0; i < n; i++) {
				 console.log(i)
			 }
			 for(let j = 0; j < n; j++) {
				 console.log(j)
			 }
		 }
		 logItems(2) //0 1 0 1
		 ```
		The above code ran n + n times i.e time complexity is O(2n). We drop the constant and the time complexity is noted as O(n).
	O(n^2):
		```
		function logItems(n) {
			for(let i = 0; i < n; i++) {
				for(let j=0; j < n; j++) {
					console.log(i, j)
				}
			}
		}
		logItems(10);
		```
		The above code run n * n times. Time complexity is O(n^2).
	Drop non-dominants:
		```
		function logItems(n) {
			for(let i = 0; i < n; i++) {
				for(let j=0; j < n; j++) {
					console.log(i, j)
				}
			}
			for(let k = 0; k < n; k++) {
				console.log(k)
			}
		}
		logItems(10);
		```
		Time complexity = O(n^2) + O(n) = O(n^2 + n).
		n is non dominant compared to n^2 hence time complexity will be O(n^2)
	O(1) or Constant Time:
		```
		function addItems(n) {
			return n + n; // O(1)
		}
		function addItems(n) {
			return n + n + n; // O(2) or O(1), since its considered constant time
		}
		```
	O(log n) or Logarithmic Time Complexity:
		To search an item in a ***sorted list***, the most efficient way is to use divide and conquer where you divide the list in half and search the halves. The amount of times you divide the list to reach 1 is logarithmic value.
		Ex: log 8 to the base 2 = 3.
	Gotchyas:
		```
		function logItems(a, b) {
			 for(let i = 0; i < a; i++) {
				 console.log(i)
			 }
			for(let i = 0; i < b; i++) {
				 console.log(i)
			 }
		 }
		Time Complexity is O(a + b). Similary can be O(a * b).
		```
	Big O of Arrays:
		push & pop are O(1) operations because they don't do any re-indexing.
		shift & unshift  are O(n) because they shift all the indices (n is the number of items in the array).
		splice is O(n) as adding an item in the middle, other items will be re-indexed.
		Searching an array is O(n) because worst case the item to be searched is at the nth index.
		Getting an item from a particular index is O(1) as it does not need array traversal
	
	Summary:
		From lowest to highest time complexity (fast to slow):
		O(1) - constant
		O(log n) - divide & conquer
		O(n) - proportional
		O(n^2) - loop within a loop
	
	Cheat Sheet:
	https://www.bigocheatsheet.com/