# 🔧 Issue #43: Add JSON to XML conversion tool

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
    <img src="image.png" alt="JSON to XML Tool UI" width="600"/>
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

Even before starting the technical implementation, we decided to outline the design of this feature. For that, we drew a sequence diagram to visualize how we see the behavior of the new tool. The diagram below shows the interaction between the **User**, the **JsonToXml Converter**, the **Validator** (does not need to be a specific class, but a function that validates the JSON), and the **XML Generator** (a function that generates the XML from the JSON).

<p align="center">
    <img src="sequence.jpg" alt="Sequence Diagram" width="900"/>
</p>

When the user inputs JSON data, the tool (`JsonToXML Converter`) must validate the input. If the JSON is valid, it will proceed to convert it into XML format. Else, it will display an error message. 

Notice that this is only a high-level perspective of the tool. The actual implementation may have little differences that arise from better code organization, conventions and consistency. 

## 🛠️ Implementation

### 1. Define metadata for the tool

The metadata for the tool will be defined in a separate file (`meta.ts`). This file will include the name, path, icon, description, and keywords for the tool. The metadata will be used to register the tool in the application.

We created it as follows:

```typescript
// src/pages/tools/json/json-to-xml/meta.ts
import { defineTool } from '@tools/defineTool';
import { lazy } from 'react';

export const tool = defineTool('json', {
  name: 'Convert JSON to XML',
  path: 'json-to-xml',
  icon: 'mdi-light:xml',
  description: 'Convert JSON files to XML format with customizable options.',
  shortDescription: 'Convert JSON data to XML format',
  keywords: ['json', 'xml', 'convert', 'transform', 'parse'],
  component: lazy(() => import('./index'))
});
```

### 2. Register the tool

The tool will be registered in the `index.ts` file of the JSON tools. This file is responsible for exporting all the tools related to JSON. 

By ding this, we ensure that the new tool is available in the application and can be accessed by the user. This is important because the list of tools is used in multiple places in the application, such as the navigation menu and the tool selection page.

```diff 
import { tool as jsonMinify } from './minify/meta';
import { tool as jsonStringify } from './stringify/meta';
import { tool as validateJson } from './validateJson/meta';
+ import { tool as jsonToXml } from './json-to-xml/meta';

export const jsonTools = [
  validateJson,
  jsonPrettify,
  jsonMinify,
  jsonStringify,
+ jsonToXml
];
``` 
### 3. Create the page component

In this step, we used already existing components to create the tool's page. The page component is responsible for rendering the input and output fields, as well as the options for the tool.

The following components were used to create the page:
- `ToolContent`: A wrapper component that handles the layout and structure of the tool page.
- `ToolTextInput`: A component that renders a text input field for the user to enter the JSON data.
- `ToolTextResult`: A component that displays the output XML data.
- `ToolExamples`: A component that displays example cards for the tool, allowing users to quickly see how the tool works and test it with predefined inputs.
- `ToolComponentProps`: A type that defines the props for the tool component, including the title and other properties.
- `CardExampleType`: A type that defines the structure of the example cards, including the title, description, sample text, and sample result.
- `CheckboxWithDesc`: A component that renders a checkbox with a description, allowing users to select options for the tool. It was used to select whether to add a meta tag to the XML output.
- `SimpleRadio`: A component that renders a radio button with a description, allowing users to select options for the tool. It was used to select the indentation type (space, tab, or none).


```ts
import { useState } from 'react';
import ToolContent from '@components/ToolContent';
import ToolTextInput from '@components/input/ToolTextInput';
import ToolTextResult from '@components/result/ToolTextResult';
import { convertJsonToXml } from './service';
import { CardExampleType } from '@components/examples/ToolExamples';
import { ToolComponentProps } from '@tools/defineTool';
import { Box } from '@mui/material';
import CheckboxWithDesc from '@components/options/CheckboxWithDesc';
import SimpleRadio from '@components/options/SimpleRadio';

type InitialValuesType = {
  indentationType: 'space' | 'tab' | 'none';
  addMetaTag: boolean;
};

const initialValues: InitialValuesType = {
  indentationType: 'space',
  addMetaTag: false
};

const exampleCards: CardExampleType<InitialValuesType>[] = [
  {
    title: 'Basic JSON to XML',
    description: 'Convert a simple JSON object into an XML format.',
    sampleText: `
{
  "users": [
    {
      "name": "John",
      "age": 30,
      "city": "New York"
    },
    {
      "name": "Alice",
      "age": 25,
      "city": "London"
    }
  ]
}`,
    sampleResult: `<root>
\t<users>
\t\t<name>John</name>
\t\t<age>30</age>
\t\t<city>New York</city>
\t</users>
\t<users>
\t\t<name>Alice</name>
\t\t<age>25</age>
\t\t<city>London</city>
\t</users>
</root>`,
    sampleOptions: {
      ...initialValues
    }
  }
];

export default function JsonToXml({ title }: ToolComponentProps) {
  const [input, setInput] = useState<string>('');
  const [result, setResult] = useState<string>('');

  const compute = (values: InitialValuesType, input: string) => {
    if (input) {
      try {
        const xmlResult = convertJsonToXml(input, values);
        setResult(xmlResult);
      } catch (error) {
        setResult(
          `Error: ${
            error instanceof Error ? error.message : 'Invalid Json format'
          }`
        );
      }
    }
  };

  return (
    <ToolContent
      title={title}
      input={input}
      setInput={setInput}
      initialValues={initialValues}
      compute={compute}
      exampleCards={exampleCards}
      inputComponent={
        <ToolTextInput title="Input Json" value={input} onChange={setInput} />
      }
      resultComponent={<ToolTextResult title="Output XML" value={result} />}
      getGroups={({ values, updateField }) => [
        {
          title: 'Output XML Indentation',
          component: (
            <Box>
              <SimpleRadio
                checked={values.indentationType === 'space'}
                title={'Use Spaces for indentation'}
                description={
                  'Use spaces to visualize the hierarchical structure of XML.'
                }
                onClick={() => updateField('indentationType', 'space')}
              />
              <SimpleRadio
                checked={values.indentationType === 'tab'}
                title={'Use Tabs for indentation'}
                description={
                  'Use tabs to visualize the hierarchical structure of XML.'
                }
                onClick={() => updateField('indentationType', 'tab')}
              />
              <SimpleRadio
                checked={values.indentationType === 'none'}
                title={'No indentation'}
                description={'Output XML without any indentation.'}
                onClick={() => updateField('indentationType', 'none')}
              />
            </Box>
          )
        },
        {
          title: 'XML Meta Information',
          component: (
            <Box>
              <CheckboxWithDesc
                checked={values.addMetaTag}
                onChange={(value) => updateField('addMetaTag', value)}
                title="Add an XML Meta Tag"
                description="Add a meta tag at the beginning of the XML output."
              />
            </Box>
          )
        }
      ]}
    />
  );
}
```

This component is also responsible for calling the conversion function (`convertJsonToXml`) and handling the input and output of the tool. 

Notice that this is where we either show the result of the conversion or an error message if the input JSON is invalid. It is slightly different from the sequence diagram because of the `ReactJS` practices, but the sequence diagram is still valid in terms of the flow of the tool.

### 4. Create the conversion function

As implemented by other tools in the project, we need to create a `service.ts` file that contains the conversion function. This function is responsible for converting the JSON input into XML format.

It starts with:
```ts
type JsonToXmlOptions = {
  indentationType: 'space' | 'tab' | 'none';
  addMetaTag: boolean;
};

export const convertJsonToXml = (
  json: string,
  options: JsonToXmlOptions
): string => {
  const obj = JSON.parse(json);
  return convertObjectToXml(obj, options);
};
```

The function `convertJsonToXml` takes the JSON string and the options as parameters. It parses the JSON string into an object and then calls the `convertObjectToXml` function to convert the object into XML format.

```ts
const convertObjectToXml = (
  obj: any,
  options: JsonToXmlOptions,
  depth: number = 0
): string => {
  let xml = '';

  const newline = options.indentationType === 'none' ? '' : '\n';

  if (depth === 0) {
    if (options.addMetaTag) {
      xml += '<?xml version="1.0" encoding="UTF-8"?>' + newline;
    }
    xml += '<root>' + newline;
  }

  for (const key in obj) {
    const value = obj[key];
    const keyString = isNaN(Number(key)) ? key : `row-${key}`;

    // Handle null values
    if (value === null) {
      xml += `${getIndentation(
        options,
        depth
      )}<${keyString}></${keyString}>${newline}`;
      continue;
    }

    // Handle arrays
    if (Array.isArray(value)) {
      value.forEach((item) => {
        xml += `${getIndentation(options, depth)}<${keyString}>`;
        if (item === null) {
          xml += `</${keyString}>${newline}`;
        } else if (typeof item === 'object') {
          xml += `${newline}${convertObjectToXml(
            item,
            options,
            depth + 1
          )}${getIndentation(options, depth)}`;
          xml += `</${keyString}>${newline}`;
        } else {
          xml += `${escapeXml(String(item))}</${keyString}>${newline}`;
        }
      });
      continue;
    }

    // Handle objects
    if (typeof value === 'object') {
      xml += `${getIndentation(options, depth)}<${keyString}>${newline}`;
      xml += convertObjectToXml(value, options, depth + 1);
      xml += `${getIndentation(options, depth)}</${keyString}>${newline}`;
      continue;
    }

    // Handle primitive values (string, number, boolean, etc.)
    xml += `${getIndentation(options, depth)}<${keyString}>${escapeXml(
      String(value)
    )}</${keyString}>${newline}`;
  }

  return depth === 0 ? `${xml}</root>` : xml;
};
```

The `convertObjectToXml` function is a recursive function that converts a JSON object into XML format. It handles different data types, including arrays, objects, and primitive values. The function also takes care of indentation and the addition of a meta tag if specified in the options. 

It starts by checking if the current depth is 0, which indicates that we are at the root level of the XML document. If so, it adds the XML declaration if the `addMetaTag` option is set to true. Then, it iterates over each key in the object and handles different cases based on the type of value associated with that key.
- If the value is `null`, it creates an empty XML tag.
- If the value is an array, it iterates over each item in the array and handles it accordingly. If the item is an object, it recursively calls `convertObjectToXml` to convert the object into XML format.
- If the value is an object, it recursively calls `convertObjectToXml` to convert the object into XML format.
- If the value is a primitive type (string, number, boolean, etc.), it creates an XML tag with the value.

Notice that two helper functions are used in the code:
- `getIndentation`: This function returns the appropriate indentation based on the selected option (space, tab, or none) and the current depth of the XML structure.
- `escapeXml`: This function escapes special XML characters in the string to ensure that the XML output is valid.

```ts
const getIndentation = (options: JsonToXmlOptions, depth: number): string => {
  switch (options.indentationType) {
    case 'space':
      return '  '.repeat(depth + 1);
    case 'tab':
      return '\t'.repeat(depth + 1);
    case 'none':
    default:
      return '';
  }
};

const escapeXml = (str: string): string => {
  return str
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&apos;');
};
```

As can be seen in the example below, the implemented feature is working as expected. The JSON input is converted into XML format, and the indentation and meta tag options are applied correctly.


<p align="center">
    <img src="image-1.png" alt="JSON to XML Tool Example" width="900"/>
</p>

**Note**: a library such as `xml2js` could be used to simplify the conversion process. However, we decided to implement the conversion manually to have more control over the output format and options. Also, since this project has many different tools, having dependencies for each tool could lead to a bloated project.


## 🚀 Submission 

After implementing the feature, a Pull Request (PR) was created to merge the changes into the main branch. The PR includes a description of the changes made, the files modified, and any additional information needed for the review process.

It can be found at: [PR #58](https://github.com/iib0011/omni-tools/pull/58). It was successfully merged into the main branch after passing the review process and all tests.
