Given this array of students:

```js
let students = [
  {
    name: "Amna",
    gender: "f",
    dob: new Date("02-04-1990"),
    address: {
      ilaqa: "Gulistan-e-Johar",
      city: "Karachi",
      country: "Pakistan",
      postalCode: 47114
    },
    phoneNo: "0331-2324243",
    admissionTestScore: 56,
    hasInternet: true,
    hasComputer: false,
    hasJob: true,
    hasSchoolBefore: false
  },
  {
    name: "Hadia",
    gender: "f",
    dob: new Date("05-15-1984"),
    address: {
      ilaqa: "Lyari",
      city: "Karachi",
      country: "Pakistan",
      postalCode: 75660
    },
    phoneNo: "0345-3452953",
    admissionTestScore: 48,
    hasInternet: false,
    hasComputer: false,
    hasJob: false,
    hasSchoolBefore: true
  },
  {
    name: "Ahmed",
    gender: "m",
    dob: new Date("06-27-2002"),
    address: {
      ilaqa: "University Road",
      city: "Quetta",
      country: "Pakistan",
      postalCode: 82215
    },
    phoneNo: "0333-0124325",
    admissionTestScore: 33,
    hasInternet: true,
    hasComputer: false,
    hasJob: false,
    hasSchoolBefore: false
  },
  {
    name: "Fariha",
    gender: "f",
    dob: new Date("09-13-1998"),
    address: {
      ilaqa: "University Road",
      city: "Karachi",
      country: "Pakistan",
      postalCode: 82215
    },
    phoneNo: "0331-9432532",
    admissionTestScore: 33,
    hasInternet: true,
    hasComputer: false,
    hasJob: false,
    hasSchoolBefore: false
  },
  {
    name: "Abdullah",
    gender: "m",
    dob: new Date("01-24-1972"),
    address: {
      ilaqa: "Bazar Colony",
      city: "Lahore",
      country: "Pakistan",
      postalCode: 32212
    },
    phoneNo: "0345-9912121",
    admissionTestScore: 33,
    hasInternet: false,
    hasComputer: false,
    hasJob: true,
    hasSchoolBefore: true
  }
];
```

## Write the following programs in Javascript. 

> NOTE: There should be no repetition in code!

---

1. Print each student in this format:

```
Name: Amna
Gender: Female
City: Karachi
Score: 56 marks
```

---

2. Print names of female students only.

---

3. Print names of male students only.

---

4. Print names of students who have passed the admission test. Passing marks are 50.

---

5. Print names of eligible students only (students who have internet and live in Karachi are eligible)

---

6. Print address of each student in this format:

```
Amna's address:
Gulistan-e-Johar in Karachi, Pakistan
```

---

7. Print names and phone number of students who have Ufone.

---

8. Students who have a job or a class are placed in Group B. Print the names of students in Group A, and in Group B, in the below format:
```
Group A:  name1, name2
Group B:  name3, name4, name5
```

---

9. Print age of each student in the below format:

```
Amna's age is 29 years
```

---

10. Print the name of the oldest student

---

