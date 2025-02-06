Something that cannot be changed.
const variables are immutable.
data structures like arrays and objects are mutable.

Objects can be made immutable by using Object.freeze(yourObjectHere).

Arrays can be made immutable by returning a copy of the array instead of modifying the original array. Ex: filter, map, reduce.