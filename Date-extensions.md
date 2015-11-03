## Date extensions
### 1. Date.prototype.addDays()
> The **addDays()** method adds specified number of days to current value.

#### Syntax
```js
date.addDays(5);
```

#### Parameters
* **daysCount** - The number of days (int) to be added.

#### Return Value
The new date with added number of days.

```js
(new Date()).addDays(1);    // tomorrow
(new Date()).addDays(-1);   // yesterday
(new Date()).addDays("1");  // Error
```