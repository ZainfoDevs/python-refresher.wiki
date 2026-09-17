<p align="center">
<img src="https://raw.githubusercontent.com/ZainfoDevs/python-refresher/main/solar_monitoring_project.png" width="90%" alt="Telecoms Mobile Station with Solar Power System">
</p>


***

Throughout this refresher, you will use Python to explore parts of a solar monitoring system.

The project is inspired by a practical question that arose during solar installations at telecommunications sites:

> After installing the solar equipment, how will technical and operational teams monitor its performance?

Installing the equipment solves one part of the problem. Teams still need reliable information about how each site performs after the installation.

A monitoring system could help them track power output, identify equipment that has stopped reporting, investigate unexpected performance changes, and maintain records to support operational reporting and billing.

This tutorial uses that need as the foundation for its Python examples.


***

## Why This Project Matters

Solar equipment can operate across several locations. Without a monitoring system, teams may struggle to answer important questions:

- Which site produced a reading?
- Which panel or device reported the value?
- How much power is the equipment producing?
- Is the equipment online?
- Is the current output lower than expected?
- How has the output changed over time?
- Where is the monitored site located?

A software application can organize this information and make it easier to use.

As you progress through the refresher, you will learn how Python can represent, process, and organize the data behind such a system.


***

## Information the System Needs

A solar monitoring system needs several kinds of information.

| Information | Purpose |
| --- | --- |
| Site name | Identifies the location being monitored |
| Panel identifier | Distinguishes one panel from another |
| Panel count | Records how many panels belong to the site |
| Current output | Records the power currently produced |
| Maximum output | Provides a value for comparing performance |
| Online status | Shows whether the equipment is reporting |
| Power readings | Stores output collected at different times |
| Panel outputs | Connects each panel to its recorded output |
| Site coordinates | Identifies the site's geographic location |

This information gives the course examples a consistent purpose.


***

## Preview the Project Data

The following Python code represents a small part of the project's data:

```python
site_name = "Pretoria Central"
panel_id = "SP-101"
panel_count = 12
current_output = 420.5
maximum_output = 550.0
is_online = True

power_readings = [420.5, 438.2, 415.0]

panel_outputs = {
    "SP-101": 420.5,
    "SP-102": 438.2,
    "SP-103": 415.0
}

site_coordinates = (-25.7479, 28.2293)
```

You do not need to understand every line yet.

You will build and explore this data step by step as you progress through the course.

For now, notice that the code represents different pieces of information about the site and its solar equipment.


***

## How the Project Develops

Each part of the refresher contributes something to the solar monitoring project.

You will learn how to:

- use variables to give meaningful names to data
- choose suitable data types for different values
- use conditionals to make decisions
- use loops to process several readings
- organize reusable logic with functions
- read and process data from files
- organize panels and sites with classes
- validate information and handle errors
- control access to protected operations with decorators

The project will grow as your Python knowledge grows. Each guide will focus on one concept while contributing to the larger system.


***

## Project Scope

This solar monitoring system is an educational project inspired by a real operational need.

It does not connect to live solar equipment or use client information. The site names, equipment identifiers, coordinates, and readings in the course are sample data created for learning.

The project focuses on the Python concepts and information structures that could support a monitoring application. It does not represent a production monitoring or billing platform.


***

## What This Project Demonstrates

By working through one connected project, you will see how individual Python concepts contribute to a practical software solution.

You will not only learn what Python syntax looks like. You will also learn how to:

- identify the information a program needs
- choose structures that represent that information clearly
- connect technical requirements to working code
- develop a solution in manageable stages
- explain how each part supports the wider system


***

## Next Step

Continue to [What is Python](https://github.com/ZainfoDevs/python-refresher/wiki/1.1-What-is-Python).

---

<p align="center"><strong>Keep building. Keep learning.<br>ZainfoDevs 🚀</strong></p>

