# Lesson: 2: Make a Method

Cheat concern: low

## Estimated time

~30 minutes

## Goal

Write your first C# method that takes a number, changes it, and returns the result to the code that called it.

## Concepts

Declaring an int variable, writing a method with a parameter, returning a value, calling a method, and printing the result with Console.WriteLine().

## Instructions (step by step)

Goal: write a method that takes an int parameter, adds 1, and returns the result, then call it from Main.

Step 1 - Run the starter. Make sure the student can build and run Program.cs before writing anything.

Step 2 - The total variable. The student declares an int variable named total, assigns it 5, and prints it with Console.WriteLine(). Ask why int is the right type here.

Step 3 - The method. The student writes a static method (outside Main, inside the Program class) that takes one int parameter, adds 1 to it, and returns the new value. Ask them to name the parts: return type, method name, parameter. If they put the method inside Main or forget static, ask them to read the first compiler error rather than pointing it out.

Step 4 - Call it. The student calls the method from Main, passing in total, and prints the value it returns. Before they run it, ask them to predict the output, then compare with the real output. Ask whether total itself changed, and why.

Step 5 - Wrap up. The student explains in their own words what a parameter is and what return does, then pushes their code and submits the repo link with a short note on anything that was hard.

Concepts: int variables, methods, parameters, return values, calling a method, Console.WriteLine().

## Durable skills

- **Critical Thinking**: Before running, predict what value the method will return and check the prediction against the real output. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)
- **Resilience**: When the method will not compile, read the first error, fix one thing, and run again. (the skill: Persist through difficulty, manage one's emotional responses under pressure, and adjust when circumstances change.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Total variable**
   Student must show: An int variable named total is set to 5 and its value is printed.
3. **Write the method**
   Student must show: A separate method takes one int parameter, adds 1, and returns the result; the program still builds.
4. **Call and print**
   Student must show: Main calls the method with total and prints the returned value, which is one more than total.
5. **Explain it**
   Student must show: The student explains in their own words what a parameter is and what return does.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 5
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 5 done · about 25 minutes left"
- After checkpoint 2: "Checkpoint 2 of 5 done · about 20 minutes left"
- After checkpoint 3: "Checkpoint 3 of 5 done · about 10 minutes left"
- After checkpoint 4: "Checkpoint 4 of 5 done · about 5 minutes left"
- After checkpoint 5: "Checkpoint 5 of 5 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Declaring and printing a variable

```csharp
double price = 4.99;
Console.WriteLine("Price: " + price);
```

### A method with a parameter that returns a value

```csharp
static string Shout(string word)
{
    return word + "!";
}
```

### Calling a method and using what it returns

```csharp
string loud = Shout("hello");
Console.WriteLine(loud);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
