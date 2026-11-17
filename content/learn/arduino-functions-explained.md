---
title: Arduino functions explained — write code once, use it anywhere
description: How to write your own Arduino functions: parameters, return values, void, local vs global variables. Real examples from the RGB LED and parking sensor projects.
lead: setup() and loop() are functions you did not write. Your own functions let you give a name to a piece of code and use it again and again. Your sketches get shorter, easier to read and much easier to fix.
kind: guide
level: Beginner
order: 18
image: parking-hero.jpg
imageAlt: An Arduino UNO wired to an ultrasonic distance sensor and red, yellow and green LEDs, a project whose code uses a distanceCm() function
og: arduino-functions-explained-og.jpg
date: 2026-11-17
related: [arduino-code-basics-setup-loop, arduino-variables-data-types, arduino-if-else-statement, rgb-led-arduino]
---
# Arduino functions

## The short answer

A **function** is a named block of code. You write it once, then **call** it by name whenever you need it:

```cpp
void blinkOnce() {
  digitalWrite(13, HIGH);
  delay(200);
  digitalWrite(13, LOW);
  delay(200);
}

void loop() {
  blinkOnce();
  blinkOnce();
  blinkOnce();   // three blinks, and the blink code exists only once
}
```

You have used functions since your first sketch: `digitalWrite()`, `delay()` and `analogRead()` are all functions that someone else wrote. Now you can write your own.

## The parts of a function

```cpp
int addTwo(int a, int b) {
  return a + b;
}
```

| Part | Here | What it means |
|---|---|---|
| return type | `int` | what the function gives back (`void` = nothing) |
| name | `addTwo` | what you type to call it |
| parameters | `int a, int b` | the values you hand in |
| body | `{ ... }` | the code that runs |
| `return` | `return a + b;` | sends the answer back and ends the function |

Calling it: `int total = addTwo(3, 4);` puts 7 in `total`. The numbers 3 and 4 are called **arguments**. Inside the function they become `a` and `b`.

## void: a function that does something

A `void` function **does** a job but gives no answer back. The [RGB LED project](/learn/rgb-led-arduino/) has a good one:

```cpp
const int RED = 9, GREEN = 10, BLUE = 11;

void setColor(int r, int g, int b) {
  analogWrite(RED, r);
  analogWrite(GREEN, g);
  analogWrite(BLUE, b);
}

void loop() {
  setColor(255, 0, 0);     // red
  delay(800);
  setColor(0, 120, 255);   // sky blue
  delay(800);
}
```

Without `setColor()` every colour would need three `analogWrite` lines. With it, one line. If you later move the LED to other pins, you change **one** place.

::: 3d rgb "The colours in the sketch all go through one setColor() function"

## Returning a value

A function with a type other than `void` **answers a question**. The [parking sensor](/learn/arduino-parking-sensor/) asks the HC-SR04 "how far away is it?":

```cpp
long distanceCm() {
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);
  return pulseIn(ECHO, HIGH) / 58;   // echo time in µs ÷ 58 = cm
}

void loop() {
  long cm = distanceCm();            // the answer comes back here
  digitalWrite(RED, cm <= 15);
}
```

Reading the sensor takes five lines. Hiding them in `distanceCm()` makes `loop()` read like a sentence: *get the distance, light the red LED if it is 15 cm or less.* See [how the sensor works](/learn/measure-distance-hc-sr04/).

> **Tip:** Pick names that say what the function does, as a verb or a question: `setColor`, `readTemperature`, `isPressed`. If you cannot name it clearly, it probably does two jobs and should be two functions.

## Local and global variables

Where you declare a variable decides who can see it:

```cpp
int count = 0;              // global: every function can use it

void addOne() {
  int step = 1;             // local: lives only inside addOne()
  count = count + step;
}
```

- A **global** variable lives for the whole sketch. Use it for things that must be remembered between calls, like `count`.
- A **local** variable is created when the function starts and **disappears when it ends**. Two functions can both have a local `i` without clashing.

Prefer locals. When a function only uses its parameters and its own locals, you can understand it **without reading the rest of the sketch**.

## Order in the sketch

In plain C++ a function must be written **before** the line that calls it. The Arduino IDE quietly adds those "prototypes" for you, so you can usually put your functions below `loop()` and it still works. If you ever see *"was not declared in this scope"*, move the function higher, or add a one-line prototype at the top: `long distanceCm();`.

## Common mistakes

- **Forgetting `return`.** A function declared `int` must return an int on every path. Otherwise the answer is garbage.
- **Calling without brackets.** `blinkOnce;` does nothing. Write `blinkOnce();`.
- **Using a parameter name before it exists.** `a` and `b` exist only inside `addTwo`.
- **A function that uses `delay()` for a long time.** While it waits, nothing else runs. See [millis() vs delay()](/learn/millis-vs-delay-arduino/).
- **Changing a parameter and expecting the original to change.** Arguments are **copies**. `void bump(int n) { n = n + 1; }` leaves the caller's variable unchanged.

## Check yourself

::: quiz
? What does a void function return?
- Nothing: it only does a job *
- Zero
- The last value it used
= void means "no value comes back". The function still runs its code.
? What happens to a local variable when its function ends?
- It disappears *
- It keeps its value for next time
- It becomes global
= Local variables exist only while the function runs. Use a global to remember something between calls.
? In int total = addTwo(3, 4); what are 3 and 4?
- Arguments *
- Return types
- Prototypes
= The values you pass in are called arguments. Inside the function they are the parameters a and b.
:::

## Questions people ask

### Can an Arduino function return more than one value?
Not directly. You can return one value, or you can change global variables, or pass in the address of a variable (a pointer or reference) that the function fills. A simple way: return a `struct`, or split the job into two functions.

### Is setup() a function?
Yes. `setup()` and `loop()` are functions the Arduino core calls for you: `setup()` once at start, `loop()` over and over. Both are `void` with no parameters.

### How many functions can a sketch have?
As many as fit in the UNO's 32 KB of flash memory. Functions cost very little, so there is no reason to avoid them.

### Can a function call itself?
Yes, that is called recursion, but on an UNO with only 2 KB of RAM it can run out of memory quickly. Beginners should use a loop instead.

## What's next

Use your new skill to tidy an old sketch: pull the sensor reading into a function in the [parking sensor](/learn/arduino-parking-sensor/). Then learn how to pick one action from many in [switch and case](/learn/arduino-switch-case/).
