Module patterns ensures private and public encapsulation by using IIFE and Closures.
It protects the global namespace and naming conflicts.

```
const ChickenModule = (() => {
	const eggColor = "white"; //private variable
	const cluck = () => console.log("Cluck Cluck"); //private function
	return {
		layEgg: () => {
			console.log("Laid a ", eggColor, " egg.");
			cluck();
		}
	}
})();

ChickenModule.layEgg();
```

> [!NOTE]
> jQuery uses module pattern.
> RequireJS uses a variation of module pattern.