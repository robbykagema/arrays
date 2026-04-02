// ARRAY LOOPING

Array looping refers to iterating through each element of an array to perform specific tasks, such as reading, modifying, or calculating values.

There are various types of Array looping.Array
   1. FOR LOOP.  
A traditional method, ideal when the number of iterations is predefined.
Example:
for (let i = 0; i < array.length; i++) { ... }
   2. FOREACH METHOD.
A modern and concise approach that simplifies iteration syntax and improves code readability. 
Example:
array.forEach(element => { ... })
   3.WHILE LOOP
Executes as long as a specified condition is true, offering flexibility when the number of iterations isn't predetermined.
Example:
while (condition) { ... }

// How looping works.
Initializes a counter (i = 0).
Evaluates a condition (i < array.length).
Increments the counter (i++) with each pass.
Example:
for (let i = 0; i < array.length; i++) {
   Access array[i]
}

// ARRAY CONTROL STATEMENT.
The break and continue statements are powerful tools for controlling the behavior of loops, allowing you to customize how iterations are processed. These statements enhance efficiency and readability by enabling early exists or selective skipping of loop iterations, making them essential for managing complex array operations.
  - The break and continue statements are powerful tools for controlling the behavior of loops, allowing you to customize how iterations are processed. These statements enhance efficiency and readability by enabling early exists or selective skipping of loop iterations, making them essential for managing complex array operations.
   Example: 
const numbers = [1, 2, 3, 4, 5];
for (let num of numbers) {
    if (num === 3) {
        console.log("Found 3!");
        break; // Exit the loop immediately
    }
    console.log(num);
}
 Output: 
1
2
Found 3!

 -continue: Skips the current iteration and moves directly to the next one.
Use Case: Skipping specific elements (e.g., ignoring even numbers).
Example: 
const numbers = [1, 2, 3, 4, 5];
for (let num of numbers) {
    if (num % 2 === 0) {
        continue; // Skip even numbers
    }
    console.log(num); // Process only odd numbers
}
Output:
1
3
5
// Example;
// Step 1: Store students with their marks
const students = [
    {name: "Allan", marks: 80},
    {name: "Christian", marks: 77},
    {name: "Robby", marks: 88},
    {name: "Nataly", marks: 95},
    {name: "Erick", marks: 68}
];

// Step 2: Calculate total marks
let sum = 0;
for (let i = 0; i < students.length; i++) {
    sum += students[i].marks;
}

// Step 3: Compute average
let average = sum / students.length;

// Step 4: Determine grade based on average
let grade;
if (average < 60) {
    grade = "F";
} else if (average < 70) {
    grade = "D";
} else if (average < 80) {
    grade = "C";
} else if (average < 90) {
    grade = "B";
} else if (average <= 100) {
    grade = "A";
}

// Step 5: Print all students with marks
console.log("Student Marks:");
for (let i = 0; i < students.length; i++) {
    console.log(students[i].name + " → " + students[i].marks);
}

// Step 6: Print average and grade
console.log("Average Marks: " + average);
console.log("Overall Grade: " + grade);
 
// ARRAY ITERATION
Array iteration is a process of accessing and manipulating each element in an array, one at a time. 
 
//How does Array Iteration work?
Examples of Array Iteration
Using a for Loop
The classic way to iterate through an array is with a for loop, which gives you full control over the iteration process: 

let myArray = ['a', 'b', 'c', 'd', 'e', 'f', 'g'];

for (let i = 0; i < myArray.length; i++) {
  console.log(myArray[i]);
}
What it Does:
loops through myArray using an index (i).
Prints each element to the console (myArray[i])
Using a while Loop
A while loop is another way to iterate through an array, especially when the number of iterations is not predetermined: 

let myArray = ['a', 'b', 'c', 'd', 'e', 'f', 'g'];

let j = 0;

while (j < myArray.length) {
  console.log(myArray[j++]);
}
What it Does:
Starts with an index (j = 0).
Continues iterating as long as the condition (j < myArray.length) is true.
Increments the index (j++) after each element is processed. 
