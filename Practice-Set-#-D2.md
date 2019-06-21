**1.** An apple costs Rs. 10. A mango costs Rs. 15. A banana costs Rs. 8.

Ali has Rs. 100 only and wants to buy fruits for Fruit Chaat for Iftaar.

Write a program that:
- Uses a variable `noOfApples` to store the number of apples Ali wants to buy.
- Uses a variable `noOfMangoes` to store the number of mangoes Ali wants to buy.
- Uses a variable `noOfBananas` to store the number of bananas Ali wants to buy.
The program should tell Ali if he has enough money to purchase the no. of fruits he wants. For example, it prints `Shopping SUCCESS!!` if he wants to buy 1 apple, 3 mango and 2 bananas (total cost = 1 * 10 + 3 * 15 + 2 * 8 = Rs. 71). But, it prints `Shopping FAILED! Not enough money` if he wants to buy 4 apples, 5 mangoes and 3 bananas (total cost = 4 * 10 + 5 * 15 + 3 * 8 = Rs. 139).

----

**2.** Meezan Bank wants you to write a program which tells the customer if he/she has enough money in his/her account.
For example:

A customer has Rs. 10000 in his account.

If he asks the program to withdraw Rs. 500, the program would print `Withdrawal SUCCESS! Your new balance is Rs. 9500`
 But,  If he asks it to withdraw Rs. 15000, it would print `Withdrawal FAILED! Sorry, you do not have sufficient balance.`

----

**3.** A hypothetical rocket can launch only if **all** of following weather conditions are met:

- It is not raining
- It is not snowing
- The wind speed is less than 15 km/hr
- It is not cloudy

Write a program that tells if the weather conditions are suitable for rocket launch or not.

-----

**4.** What will be the output of the following program:

``` js
let girls = 4;
let boys = 2;

if (girls > boys) {
    console.log('Girls are in majority');
} else if (girls < boys) {
    console.log('Boys are in majority');    
} else {
    console.log('The class has an equal number of girls and boys');        
}
```

----

**5.** 
What will be the output of the following program:

``` js
let costOfApple = 10;
let costOfMango = 15;

if (costOfApple = costOfMango) {
    console.log('Apple and mango cost the same!');
} else if (costOfMango > costOfApple) {
    console.log("Mango is more expensive");
} else {
    console.log("Apple is more expensive");    
}
```

----

**6.** What will be the output of the following program:

``` js
let maths = 100;
let english = 15;
let computerSkills = 60;

if (maths > 50 && english > 50 && computerSkills > 50) {
    console.log('Congratulations! You have passed the TechKaro Admission Test!');
} else if ((maths > 50 && english > 50) || computerSkills > 80) {
    console.log("You have also qualified!");
} else {
    console.log("Sorry! Please try again next year!");    
}
```

----

**7.** What will be the output of the following program:

``` js
let maths = 100;
let english = 15;
let computerSkills = 60;

if (
    (maths > 50 && english > 50 && computerSkills > 50) || 
    (maths === 100 || english === 100 || computerSkills === 100)
) {
    console.log('Congratulations! You have passed the TechKaro Admission Test!');
} else if ((maths > 50 && english > 50) || computerSkills > 80) {
    console.log("You have also qualified!");
} else {
    console.log("Sorry! Please try again next year!");    
}
```

**8.** Create a web app that uses the code in `Question # 7` but takes English, Math and Computer Skills marks as input from the user ( Hint: use `querySelector` and `onclick`)


