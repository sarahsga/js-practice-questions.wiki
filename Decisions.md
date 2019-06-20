JS is like any other language used by humans for communication. Think of it as English. Sometimes we want to say,

------- 
## if Statement
```
Agr raat hai, toh gari ki headlights on karo.
```

`Agr` is translated as `if` in Javascript

The above Urdu sentence can be translated in Javascript as:

``` js
if (isNight === true) {
    // turn on headlights
}
```

-----
## if / else Statement
```
Agr facebook p login hai, toh newsfeed dikhao
warna login page dikhao
```

`Agr` is translated as `if` in Javascript
`Warna` is translated as `else` in Javascript

The above Urdu sentence can be translated in Javascript as:

``` js
if (isLoggedIn === true) {
    // show facebook news feed
}
else {
    // go to login page
}

```

**NOTE: ** Else does not have a condition
-----
## if / else if / else Statement
```
Agr marks 90 se upar hain, toh grade A hai
warna agar marks 80 se upar hain, toh grade B
warna agar marks 60 se upar hain, toh grade C
warna agar marks 50 se upar hain, toh grade D
warna agar marks 30 se upar hain, toh grade E
warna grade F
```

`Warna agar` is translated as `else if` in Javascript

The above Urdu sentence can be translated in Javascript as:

``` js
if (marks > 90) {
    grade = "A";
} else if (marks > 80) {
    grade = "B"
} else if (marks > 60) {
    grade = "C"
} else if (marks > 50) {
    grade = "D"
} else if (marks > 30) {
    grade = "E"
} else {
    grade = "F"
}
```