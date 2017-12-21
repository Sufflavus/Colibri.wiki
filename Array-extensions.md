### 1. Array.prototype.last()
> The **last()** method returns the last element of the array, or undefined if the array is empty.

#### Syntax
```js
array.last();
```

#### Return Value
The last element of the array, or undefined if the array is empty.

#### Examples

```js
[1,2,3].last();  // 3
["a"].last();    // "a"
[].last();       // undefined
```

### 2. Array.prototype.first()
> The **first()** method returns the first element of the array, or undefined if the array is empty.

#### Syntax
```js
array.first();
```

#### Return Value
The first element of the array, or undefined if the array is empty.

#### Examples

```js
[1,2,3].first();  // 1
["a"].first();    // "a"
[].first();       // undefined
```

### 3. Array.prototype.isEmpty()
> The **isEmpty()** method determines whether the array does not contain any element.

#### Syntax
```js
array.isEmpty();
```

#### Return Value
**true** if the array does not contain any element; otherwise, **false**.

#### Examples

```js
[1,2,3].isEmpty();  // false
[].first();         // true
[, , ].isEmpty();   // false
[""].isEmpty();     // false
```

### 4. Array.prototype.isNotEmpty()
> The **isNotEmpty()** method determines whether the array contains at least one element.

#### Syntax
```js
array.isNotEmpty();
```

#### Return Value
**true** if the array contains at least one element; otherwise, **false**.

#### Examples

```js
[1,2,3].isNotEmpty();    // true
["lorem"].isNotEmpty();  // true
[].isNotEmpty();         // false
[, , ].isNotEmpty();     // false
```

### 5. Array.prototype.removeEmpty()
> The **removeEmpty()** method removes empty elements (null, NaN, undefined, "") from an array.

#### Syntax
```js
array.removeEmpty();
```

#### Return Value
The array that remains after all empty elements are removed from the current array.

#### Examples

```js
[, , ].removeEmpty();                  // []
[, 1, null, undefined].removeEmpty();  // [1]
[1, 2, 3].removeEmpty();               // [1, 2, 3]
["", {}, 0].removeEmpty();             // [{}, 0]
```

### 6. Array.prototype.contains()
> The **contains()** method determines whether an element is in the array.

#### Syntax
```js
array.contains(item);
```

#### Parameters
* **item** - The object to locate in the array.

#### Return Value
**true** if item is found in the array; otherwise, **false**.

#### Examples

```js
[2, 0, ''].contains(0);                // true
[2, 0, null].contains(null);           // true
["lorem", "impus"].contains("lorem");  // true
["lorem", "impus"].contains(1);        // false
```

### 7. Array.prototype.indexOfInsensitive()
> The **indexOfInsensitive()** method returns the first index at which a given element can be found in the array, or -1 if it is not present.
> The indexOfInsensitive() method is case insensitive.

#### Syntax
```js
array.indexOf(searchElement[, fromIndex = 0])
```

#### Parameters
* **searchElement** - Element to locate in the array.
* **fromIndex** - (optional) The index to start the search at. It can be any integer. The default value is 0. If fromIndex < 0, it is taken as the offset from the end of the array. If fromIndex >= array.length, the method will return -1.

_For more information visit [developer.mozilla.org](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)_

#### Return Value
The zero-based **index** position of searchElement if that searchElement is found, or **-1** if it is not.

#### Examples

```js
var array = ["Lorem", "impus", 5];
array.indexOfInsensitive("impus");  // 1
array.indexOfInsensitive("LoReM");  // 0
array.indexOfInsensitive("a");      // -1
array.indexOfInsensitive(5, 2);     // 2

```

### 8. Array.prototype.max()
> The **max()** method finds the maximum element in a numeric array.
> The max() method works only if all the elements in array are float numbers.

#### Syntax
```js
array.max()
```

_For more information visit [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)_

#### Return Value
The largest one element of the array or **undefined** if array is empty.

#### Examples

```js
[1, 3, 8].max();        // 8
[].max();               // undefined
["Lorem", 1, 5].max();  // error
```

### 9. Array.prototype.min()
> The **min()** method finds the minimum element in a numeric array.
> The min() method works only if all the elements in array are float numbers.

#### Syntax
```js
array.min()
```

_For more information visit [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)_

#### Return Value
The smalest one element of the array or **undefined** if array is empty.

#### Examples

```js
[1, -3, 8].min();       // -3
[].min();               // undefined
["Lorem", 1, 5].min();  // error
```


### 10. Array.prototype.distinct()
> The **distinct()** method returns a new array with distinct elements from source array by using strict equality (the same method used by the === or triple-equals operator).

#### Syntax
```js
array.distinct()
```

_For more information visit [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Comparison_Operators#Using_the_Equality_Operators)_

#### Return Value
New array that contains distinct elements from an array.

#### Examples

```js
[1, 2, 1, 2, 5, 1, 3, "one"].distinct();  // [1, 2, 5, 3, "one"]
[].distinct();                            // []
```

### 11. Array.prototype.flatten()
> The **flatten()** converts two-dimencional array to one-dimensional array.

#### Syntax
```js
array.flatten()
```

#### Return Value
New one-dimensional array that contains all the elements of two-dimencional array.

#### Examples

```js
[[1, 2, 3], 4, 5, ["six", "seven", 8], []].flatten();                       // [1, 2, 3, 4, 5, "six", "seven", 8]
[[1, 2, [3, 4], 5], ["six", "seven", [8, 9, 10, [11, 12, 13]]]].flatten();  // [1, 2, [3, 4], 5, 'six', 'seven', [8, 9, 10, [11, 12, 13]]]
[1, 2, 3, 4, 5, "six", "seven", 8].flatten();                               // [1, 2, 3, 4, 5, "six", "seven", 8]
[].flatten();                                                               // []
```