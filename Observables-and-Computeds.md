*No matter the library: Vue, KnockoutJS, React, RxJS, etc.. All fine-grained reactive systems are based around 2 primitives. They have different names in different libraries but there are always 2: **observables and computeds!***

## Observables
Working with Reactive Programming is a lot like working with a Spreadsheet. There are cells that contain data and other cells whose value is calculated based on those data cells. Observables are those data cells. Mechanically they are a simple primitive that contains a getter and a setter. They need to detect both when their value is accessed and when their value is set. They might look like:

```js
// Vue.js
const x1 = value(1);
console.log(x1.value);  // prints 1
x1.value = 8;  // setter
```
Any change to x1 needs to be captured by the setter, and all accesses get tracked upon the execution of the getter. When you access a value is really important for this approach.

## Computeds
If observables are the data cells in your spreadsheet, computeds are the calculation cells. They know their dependencies and can re-execute whenever their values change.

>Note: Sometimes, when you modify values outside the scope of the calling procedure, since it is not self-contained in the function the result of these methods are not guaranteed to yield the same output with the same input. These leads to computeds being classified as `pure` (guaranteed result) and `effectful`.

```js
// Vue.js
const c1 = computed(() => x1.value * 2);
console.log(c1.value); // prints 16
x1.value = 10;
console.log(c1.value); // prints 20
```
### Example with effectful computeds
```js
// Vue.js
watch(() => console.log(x1.value / 10));
```
> Notice how Pure Computeds return accessors themselves whereas Effectful Computeds just run the code in the function.