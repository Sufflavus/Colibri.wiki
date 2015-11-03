## Object extensions
### 1. Object.prototype.isArray()
> The **isArray()** method determines whether the tested object is Array.

#### Syntax
```js
object.isArray();
```

#### Return Value
**true** if the tested object is Array; otherwise, **false**.

#### Examples

```js
[1,2,3].isArray();  // true
"a".isArray();      // false
```

### 2. Object.prototype.isString()
> The **isString()** method determines whether the tested object is String.

#### Syntax
```js
object.isString();
```

#### Return Value
**true** if the tested object is String; otherwise, **false**.

#### Examples

```js
"a".isString();      // true
"".isString();       // true
[1,2,3].isString();  // false
```

### 3. Object.prototype.isFunction()
> The **isFunction()** method determines whether the tested object is Function.

#### Syntax
```js
object.isFunction();
```

#### Return Value
**true** if the tested object is Function; otherwise, **false**.

#### Examples

```js
function test(){}
test.isFunction();     // true
"a".isFunction();      // false
"".isFunction();       // false
[1,2,3].isFunction();  // false
```

### 4. Object.prototype.clone()
> The **clone()** method returns a clone of the object (only data fields, not function).

#### Syntax
```js
object.clone();
```

#### Return Value
**object** that is clone of the passed object.

#### Examples

```js
var value = { a: { b: 1 } };
var clone = value.clone(); // { a: { b: 1 } }

value = { 
			a: { 
				b: 1, 
				foo: function(){}
			},
			c: "lorem"
		};

clone = value.clone();     // { a: { b: 1 }, c: "lorem" }

value = "Lorem";
clone = value.clone();     // "Lorem"
```