# 🔧 Issue 1: Add JSON to XML conversion tool

## 🆔 Issue
**ID**: #43 – Feature: JSON to XML 

**Description**:

The project currently supports multiple JSON-related transformations (e.g., minification, prettification, validation), but it lacks a way to convert JSON into XML format. This issue proposes the implementation of a new tool within the existing system to support this functionality. The tool should allow users to paste or type JSON input and receive a corresponding XML output, optionally with formatting options like indentation style and metadata inclusion.

## ✅ Requirements

**Platform**: Web application (React frontend with Typescript)

**Feature Requirements**:

- Input: Raw JSON string from the user

- Output: XML representation of the JSON object

- Options:

    - Indentation type: "space", "tab", or "none"

    - Include optional XML metadata declaration (<?xml version="1.0" encoding="UTF-8"?>)

- UI integration within the existing tools page (`/tools/json`) as in picture below:

<p align="center">
    <img src="image.png" alt="JSON to XML Tool UI" width="500"/>
</p>

- Display error message if the JSON input is invalid

This feature/issue can be translated into a user story as follows:

```
As a user, I want to convert JSON data into XML format with customization options (indentation and inclusion of metadata), so that I can reuse or integrate this data into XML-based systems.
```

## 📂 Source Code Files

Considering the existing structure of the project, the following files will be created or modified (the last one) to implement the new JSON to XML conversion tool:

| File | Purpose |
|------|---------|
| `src/pages/tools/json/json-to-xml/index.tsx` | Page component for handling input/output and rendering UI |
| `src/pages/tools/json/json-to-xml/service.ts` | Utility functions for parsing JSON and formatting XML |
| `src/pages/tools/json/json-to-xml/meta.ts` | Metadata for the tool (name, path, icon) |
| `src/pages/tools/json/index.ts` | Register the new tool under the available JSON tools |

## 📐 Design of the fix



