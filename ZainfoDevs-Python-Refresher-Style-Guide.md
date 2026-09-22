# ZainfoDevs Python Refresher Style Guide

This guide defines how pages in the Python Refresher are structured, written, and illustrated. Use it when you write a new page or revise an existing one.

***

## Scope and Audience

* The refresher is for learners who are new to Python or returning to it.
* It covers **macOS** and **Windows**. Linux is introduced with the REST API section.
* It uses **Python 3**. Do not name a minor version such as 3.14 unless a feature depends on it.
* It uses **Visual Studio Code** for all editor instructions and screenshots.

***

## Example Domain

The solar monitoring system is the running example for core Python concepts. See [Project Overview: Solar Monitoring System](Project-Overview-Solar-Monitoring-System).

### Standard Values

Reuse these values so readers recognize them from page to page.

| Value | Meaning |
| --- | --- |
| `420` and `380` | Output of two panels in watts |
| `800` | Their combined output |
| `"SP-101"` | Panel identifier |
| `"Pretoria Central"` | Site name |
| `12` | Number of panels at the site |
| `420.5` | A reading with a decimal part |
| `550.0` | Maximum panel output |

### When to Use Another Example

* Match the example to the concept. Do not force a solar framing where it does not fit.
* When you introduce a key idea, remove everything except that idea. For example, `12` and `"12"` isolate the effect of quotes better than two different numbers.
* The pandas section uses the Food Lover's Market dataset.
* Section 6 may use project-style examples, such as a task manager or store, where they teach the concept better.

### Sequencing

Do not use a concept before the page that introduces it. For example, do not divide integers in the variables guide, because division produces a float and floats appear in a later guide.

***

## Project Files

* The project folder is `solar_monitoring_project`.
* Each topic area uses one Python file, named for its role in the monitoring system.
* Tell readers which file to use and whether to replace its contents.

| File | Used in |
| --- | --- |
| `solar_monitor.py` | 1.6, the first program |
| `panel_readings.py` | 2.1, data types |

Confirm the name of each new file before its section is written, and add it to this table.

***

## Topic Types

Each page follows one DITA topic type.

| Type | Purpose | Structure |
| --- | --- | --- |
| **Concept** | Explains what something is and why it matters | Explanation and examples. No numbered procedure. |
| **Task** | Helps the reader complete one goal | Prerequisites, numbered steps, and a result. |
| **Reference** | Supports quick lookup | Tables and short entries. |

A page can combine a concept with a short task. See [Using the Python Interactive Shell](2.1.2-Python-Interactive-Shell).

Parent pages such as 1.4 and 1.5 introduce a group of topics and route readers to them.

### Titles

* Use a gerund for a task: *Installing Python on macOS*.
* Use a noun phrase or question for a concept or reference: *Python Arithmetic Operators*, *What Is Python?*
* Use title case.
* Match the page title, the H1, and the sidebar entry.

***

## Page Structure

Use the sections that apply, in this order:

1. **H1 title**
2. **Short description**: one sentence that states what the page does
3. **What You Will Learn**, for concept pages
4. **Watch the Demonstration**, when a video exists
5. **Before You Begin**, for task pages, with links to the pages it depends on
6. **Body**
7. **Result section**, for task pages, such as *Installation Complete*
8. **Troubleshooting**, for task pages, organized by symptom
9. **Key Takeaways**, for concept pages
10. **Next Step**, with a link to the next page in the sidebar
11. **Footer**

Open with the short description, not a greeting.

***

## Procedures

### Numbering

* Number steps continuously through one procedure, even when headings divide it into stages.
* In Markdown, continue the count after a heading by starting the list at the next number, such as `4.`.
* Restart numbering only for alternative methods or for separate short tasks on the same page.

### Writing Steps

* Give one action per step.
* Name the interface element, such as **Select Next**.
* Give an instruction, not permission. Write *Name the file*, not *You may name the file*.
* List alternatives inside a step as bullets, not as separate steps.
* Indent follow-on paragraphs by three spaces so they stay inside the step.
* State the reason when it prevents an error, such as keeping **Add to PATH** selected.

***

## Voice and Style

* Use active voice, second person, and present tense.
* Keep sentences short and specific.
* Remove sentences that repeat what the code or output already shows.
* Do not repeat content from another page. Link to it instead.
* Emphasize the point that is most likely to cause an error.

***

## Formatting

### Text

| Element | Format | Example |
| --- | --- | --- |
| Interface labels | Bold | **Run Python File** |
| Menu paths | Bold with `>` | **File** > **Save** |
| Code, commands, file names, paths | Backticks | `panel_readings.py` |
| Keyboard shortcuts | Backticks | `Ctrl + S` |

Do not combine bold and backticks.

### Code Blocks

* Label every code block with a language: `python`, `bash` for macOS, `cmd` or `powershell` for Windows, and `text` for output.
* Place **Output:** before an output block.
* Show error messages exactly as Python displays them.

### Notes

Use blockquotes only for notes:

```markdown
> **Note:** Supporting information.
> **Important:** Information that prevents an error.
> **Tip:** An optional shortcut.
```

### General

* Use `***` for horizontal rules.
* Use straight apostrophes and quotation marks.
* Do not use emoji in headings.
* List Windows before macOS when you give instructions for both.

***

## Links

* Use relative wiki links, such as `[List Types](2.1.5-List-Types)`.
* Use the page title as the link text, not the page slug.
* Avoid renaming a published page. If you rename one, delete the old page and update every link to it.
* Before you publish, check for pasted artifacts such as doubled brackets or `?utm_source=` parameters.

***

## Screenshots

### When to Use Them

* Use screenshots to show the environment, such as a dialog, menu, or terminal layout.
* On concept pages, show code and output as text instead, so readers can copy and search them.
* Use more screenshots where the reader first succeeds at something, such as the first program.

### Image Specification

* Trim unused space around and inside the window.
* Add a 3-pixel white border.
* Add a soft, centered shadow.
* Mark the relevant element with a rounded red callout.
* Show the project names used in this guide, such as `solar_monitoring_project`.

### Files and URLs

* Store images in the `ZainfoDevs/python-refresher` repository.
* Use `raw.githubusercontent.com` URLs. Do not use `blob` URLs.
* Name files in lowercase with underscores and no spaces.
* When you replace an image, give it a new file name so that browsers do not show the cached version.

### Alt Text and Captions

* Give every image alt text that describes what it shows.
* Give each image different alt text.
* Do not describe the image again in the text above it.

***

## Video

* Place **Watch the Demonstration** after **What You Will Learn**.
* Use the thumbnail URL format `https://img.youtube.com/vi/VIDEO_ID/0.jpg`.
* Keep the video link on one line.
* List what the video shows, so readers who cannot watch it know what they are missing.

***

## Before You Publish

* Run every code example and confirm that the output matches the page.
* Confirm that every image and link resolves.
* Confirm that the H1, sidebar entry, and incoming links use the same title.
* Confirm that the Next Step link points to the next page in the sidebar.

***

<p align="center"><strong>Keep building. Keep learning.<br>ZainfoDevs 🚀</strong></p>