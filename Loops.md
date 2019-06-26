Loops are used to do something again and again.

They answer two questions:
1. Kya chalana hai (written inside curly brackets)
2. Kitni baar chalana hai (written inside round brackets)

There are many types of loops, but we will only study:
- `For` loop
- `For Each` loop

## For Loop

The format is:

``` js
for (kitni martaba chalana hai) {

// Kya chalana hai

}
```

Example:

**Question** Print numbers from 1 - 10.

### Method number one -- repeat console.logs
THIS METHOD HAS REPETITION AND IT IS INCORRECT!!!

``` js

console.log(1);
console.log(2);
console.log(3);
console.log(4);
console.log(5);
console.log(6);
console.log(7);
console.log(8);
console.log(9);
console.log(10);

``` js

### Method # 2 -- Use loops

``` js
for (let i = 0 ; i < 10 ; i++) {
    console.log(i);
}
```

Here, 

<img width="975" alt="Screenshot 2019-06-26 at 12 03 41 PM" src="https://user-images.githubusercontent.com/10798986/60158983-9b5aeb80-980b-11e9-9d74-8eb9e71176ee.png">

Here is a flow chart diagram to help you understand. You can also check out the `Sources` tab in Chrome Dev Tools to see the loop step-by-step

<img width="691" alt="Screenshot 2019-06-26 at 12 20 43 PM" src="https://user-images.githubusercontent.com/10798986/60159532-d873ad80-980c-11e9-936b-23c4451bfe37.png">


