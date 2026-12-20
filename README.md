# Automated File Organizer Bot

[![File Organizer Demo](https://github.com/vaibhavsshinde81/Automated-File-Organizer-Bot/actions/workflows/demo.yml/badge.svg?branch=main&event=push)](https://github.com/vaibhavsshinde81/Automated-File-Organizer-Bot/actions/workflows/demo.yml)


A beginner-friendly RPA workflow that organizes files into folders based on their extensions using UiPath Studio and VB.NET file handling.

## Features
- Classifies documents, images, videos, spreadsheets, archives and other files.
- Creates destination folders automatically.
- Moves files without overwriting existing files; duplicate names receive a numeric suffix.
- Handles errors individually and writes messages to the output console.
- Processes only files directly inside the input folder, not subfolders.

## Requirements
UiPath Studio, Windows process compatibility, Visual Basic, UiPath.System.Activities (24.10 series or compatible).

## Run
1. Extract or clone this repository.
2. Open project.json in UiPath Studio and restore dependencies.
3. Open Main.xaml. Set the inputFolder Assign value to the absolute path of the supplied Input folder if necessary (e.g. `"C:\Users\YourName\Downloads\Automated-File-Organizer-Bot\Input"`). Use a test folder, not important original files.
4. Run Main.xaml. Check the Input folder and Output panel.

## Workflow
Assign input folder → Invoke Code → Get files → For Each → Select Case extension → Create folder → Resolve duplicate name → Move file → Handle errors.

## Example
| Input | Destination |
| --- | --- |
| notes.txt | Documents/notes.txt |
| pixel.png | Images/pixel.png |
| data.csv | Spreadsheets/data.csv |
| example.log | Others/example.log |

## Manual setup fallback
If Studio cannot load the supplied project, create a new Windows Process with VB expressions. Add an Assign activity, create a String variable named inputFolder, and set it to your absolute test folder path. Add an Invoke Code activity, choose VB.NET, add an In argument named inputFolder of type String with value inputFolder, and paste the contents of Organizer.vb.txt into the code editor. Run the workflow.

## Suggested tests
- Run with the supplied samples and verify the expected folders.
- Add a second notes.txt and verify it becomes notes_1.txt if notes.txt already exists in Documents.
- Run again with no loose files; existing organized files should remain unchanged.
- Add uppercase extensions and unknown extensions to check classification.

## Validation status
The supplied XAML is a starter workflow generated outside UiPath Studio. Its XML syntax was checked, but Studio compatibility and runtime behavior have not been verified. Run the suggested tests before presenting it as a completed project.
