## Introduction 

Welcome!

So far, you’ve worked with lists and accessed items using indexes.

```python
monday_temperatures = [9.1, 8.8, 7.6]
print(monday_temperatures[0])
```

That works.

But it only gives you **one value at a time**.

What if you want to work with **every item in the list**?

For example, you may want to round each temperature and display the result.


***

## The Problem with Repetition

You could write:

```python
monday_temperatures = [9.1, 8.8, 7.6]

print(round(monday_temperatures[0]))
print(round(monday_temperatures[1]))
print(round(monday_temperatures[2]))
```

**Output:**

```
9
9
8
```


<p align="center">
  <img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/working%20with%20for%20loops-1.png">
</p>

That works—but it doesn’t scale.

With 100 values, you’d need 100 lines of code.

A loop solves that problem.


***

## A Better Approach — Using a Loop

A loop lets you repeat the same action for each item in a collection.

```python
monday_temperatures = [9.1, 8.8, 7.6]

for temperature in monday_temperatures:
    print(round(temperature))
```

**Output:**

```
9
9
8
```

<p align="center">
  <img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/working%20with%20for%20loops-3.png">
</p>


Now Python handles every value automatically.


***

## What’s Happening Here?

The loop processes one item at a time.

* On the first pass, `temperature = 9.1`
* On the second pass, `temperature = 8.8`
* On the third pass, `temperature = 7.6`

Each time, Python runs the same action:

```python
print(round(temperature))
```


***

## 🧩 Visual — How a Loop Flows

<p align="center">
  <img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/cacca63a-cc66-45b8-a63d-56bd8daa6b75.png" width="80%">
</p>

<p align="center"><em>
The loop picks one item at a time, applies the action, and moves to the next.
</em></p>


***

## Breaking Down the Syntax

```python
for temperature in monday_temperatures:
```

* `for` and `in` are Python keywords
* `temperature` is a variable name (you can choose any name)
* `monday_temperatures` is the collection
* `:` starts the loop block

The indented line runs once for every item.


***

## Adding More Actions Inside the Loop

You can run multiple lines inside the loop:

```python
monday_temperatures = [9.1, 8.8, 7.6]

for temperature in monday_temperatures:
    print(round(temperature))
    print("Done")
```

**Output:**

```
9
Done
9
Done
8
Done
```

<p align="center">
  <img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/working%20with%20for%20loops-4.png">
</p>

The loop finishes one item before moving to the next.


***

## Looping Through a String

Loops also work with strings.

```python
for letter in "hello":
    print(letter)
```

**Output:**

```
h
e
l
l
o
```

<p align="center">
  <img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/working%20with%20for%20loops-5.png">
</p>

For example, you can also transform each letter:

```python
for letter in "hello":
    print(letter.title())
```

**Output:**

```
H
E
L
L
O
```

<p align="center">
  <img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/working%20with%20for%20loops-6.png">
</p>

***

## What Happens After the Loop?

Once the loop finishes, Python continues with the rest of the script.

```python
monday_temperatures = [9.1, 8.8, 7.6]

for temperature in monday_temperatures:
    print(round(temperature))

for letter in "hello":
    print(letter.title())
```

<p align="center">
  <img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/working%20with%20for%20loops-7.png">
</p>

The first loop completes before the second one begins.


***

## Key Idea

A loop helps you:

* Work through a collection
* Apply the same action to each item
* Reduce repeated code

You write the logic once, and Python repeats it for you.


***

## 🧩 Visual — Manual Indexing vs Loop

<p align="center">
  <img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/a70ace23-6c4a-4dbe-8657-2de2dfcadc13.png" width="95%">
</p>

<p align="center"><em>
The manual approach repeats code for each item.<br>
A loop handles all items with a single structure.
</em></p>


***

<p align="center"><strong>Keep building. Keep learning.<br>ZainfoDevs 🚀</strong></p>



