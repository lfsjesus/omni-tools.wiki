<html>
<body>
<!--StartFragment--><html><head></head><body><h2>🆔 Issue</h2>
<p><strong>ID</strong>: #47 – Feature: Video Rotation</p>
<p><strong>Description</strong>:<br>
This closes issue #47 and implements a <strong>video rotation</strong> feature by refactoring the rotation logic into a dedicated <code inline="">service.ts</code> file. The new implementation validates the requested rotation angle—only <strong>0°, 90°, 180°,</strong> or <strong>270°</strong> are allowed—shows a loading spinner while the video is being processed, and surfaces clear error messages when an invalid angle is entered.</p>
<hr>
<h2>✅ Requirements</h2>
<ul>
<li>
<p><strong>Platform</strong>: Web application (React + TypeScript)</p>
</li>
<li>
<p><strong>Input</strong>: User‐uploaded video file (e.g. MP4) and rotation angle selector</p>
</li>
<li>
<p><strong>Output</strong>: Rotated video preview + downloadable rotated file</p>
</li>
<li>
<p><strong>Functionality</strong>:</p>
<ul>
<li>
<p><strong>Angle validation</strong>: Accept only 0, 90, 180, or 270</p>
</li>
<li>
<p><strong>Processing indicator</strong>: Show spinner during rotation</p>
</li>
<li>
<p><strong>Error handling</strong>: Display a user‐friendly message on invalid input or processing failure</p>
</li>
</ul>
</li>
</ul>
This feature/issue can be translated into a user story as follows:

```
As a user,
I want to upload a video and choose a rotation angle (e.g., 90°, 180°, 270°),
So that the video is correctly rotated and returned to me in the desired orientation.
```
<hr>
<h2>📂 Source Code Files</h2>

File | Purpose
-- | --
`src/pages/tools/video/rotate/index.tsx` | React component for the Rotate Video tool UI
`src/pages/tools/video/rotate/meta.ts` | Tool metadata (name, path, icon)
`src/pages/tools/video/rotate/service.ts` | Encapsulates rotation logic, angle validation, and conversion


<hr>
<h2>📐 Design of the Fix</h2>
Before beginning development, we created a sequence diagram to visualize the intended behavior of the video rotation feature. This helped us align on responsibilities across components and clarify how different parts of the system interact.

The diagram outlines the interaction between **four main participants**: the User, the RotateVideoPage (interface where users upload and configure video rotation), the RotateService (responsible for validating input and coordinating logic), and FFmpeg (the backend tool used for actual video processing).

The process begins when the user uploads a video and selects a rotation angle. This request is passed to the service layer, where the angle is validated. Depending on whether the angle is valid, the system follows one of two paths:

* If the angle is valid, the video is passed to FFmpeg for processing, and the rotated result is returned to the user.

* If the angle is invalid, the system returns an error message, preventing further processing.

This design approach allowed us to clearly define responsibilities, streamline user feedback, and ensure that only valid inputs reach the processing engine.
<p align="center">
  <img src="https://github.com/user-attachments/assets/c0e9390d-9e12-4a2b-a73a-cba4ce9a38cf" alt="Sequence Diagram" width="900"/>
</p>
<hr>

## 🛠️ Implementation

### 1. Define Tool Metadata
This code defines the metadata for the "Rotate Video" tool, registering it within the platform under the "video" category. It specifies the tool’s name, URL path (`rotate`), icon, full and short descriptions, and relevant keywords for discoverability. The main component for the tool is loaded lazily using React’s `lazy` function to optimize performance. This setup ensures the tool is properly integrated into the system and ready to be rendered when accessed.
```typescript
// src/pages/tools/video/rotate/meta.ts
import { defineTool } from '@tools/defineTool';
import { lazy } from 'react';

export const tool = defineTool('video', {
  name: 'Rotate Video',
  path: 'rotate',
  icon: 'mdi:rotate-right',
  description:
    'This online utility lets you rotate videos by 0°, 90°, 180°, or 270°. You can preview the rotated video before downloading. Supports common video formats like MP4, WebM, and OGG.',
  shortDescription: 'Rotate videos by 0°, 90°, 180°, or 270°',
  keywords: ['rotate', 'video', 'edit', 'transform'],
  component: lazy(() => import('./index'))
});
```

---

### 2. Register the Tool and Create the Page Component
This file contains the main implementation of the Rotate Video tool. It uses React and integrates form handling with validation (via Yup) to let users upload a video, select a rotation angle (0°, 90°, 180°, or 270°), and receive a rotated result. The selected angle is validated, and the video is processed using the `rotateVideo` service function. The UI dynamically reflects the processing state, displaying a loading indicator, the final result, or any error messages. The tool leverages reusable components like `ToolVideoInput`, `ToolFileResult`, and `SimpleRadio` to maintain a consistent and modular interface.
```tsx
// src/pages/tools/video/rotate/index.tsx
import React, { useCallback, useState } from 'react';
import { Box } from '@mui/material';
import * as Yup from 'yup';
import { debounce } from 'lodash';
import ToolContent from '@components/ToolContent';
import ToolVideoInput from '@components/input/ToolVideoInput';
import ToolFileResult from '@components/result/ToolFileResult';
import SimpleRadio from '@components/options/SimpleRadio';
import { rotateVideo } from './service';
import { RotationAngle } from '../../pdf/rotate-pdf/types';
import { GetGroupsType, ToolComponentProps } from '@tools/defineTool';

export const initialValues = {
  rotation: 90 as RotationAngle
};

export const validationSchema = Yup.object({
  rotation: Yup.number()
    .oneOf([0, 90, 180, 270], 'Rotation must be 0, 90, 180, or 270 degrees')
    .required('Rotation is required')
});

const angleOptions: { value: RotationAngle; label: string }[] = [
  { value: 0,   label: '0° (No rotation)' },
  { value: 90,  label: '90° Clockwise' },
  { value: 180, label: '180° (Upside down)' },
  { value: 270, label: '270° (90° Counter-clockwise)' }
];

export default function RotateVideo({ title }: ToolComponentProps) {
  const [input, setInput] = useState<File | null>(null);
  const [result, setResult] = useState<File | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const compute = async (
    values: typeof initialValues,
    file: File | null
  ) => {
    if (!file) return;
    setError(null);
    setLoading(true);
    try {
      const rotated = await rotateVideo(file, values.rotation);
      setResult(rotated);
    } catch (err: any) {
      console.error('Error rotating video:', err);
      setError(err.message || 'Video rotation failed');
    } finally {
      setLoading(false);
    }
  };

  const debouncedCompute = useCallback(debounce(compute, 500), []);

  const getGroups: GetGroupsType<typeof initialValues> = ({
    values,
    updateField
  }) => [
    {
      title: 'Rotation Angle',
      component: (
        <Box display="flex" flexDirection="column" gap={1}>
          {angleOptions.map((opt) => (
            <SimpleRadio
              key={opt.value}
              title={opt.label}
              checked={values.rotation === opt.value}
              onClick={() => updateField('rotation', opt.value)}
            />
          ))}
        </Box>
      )
    }
  ];

  return (
    <ToolContent
      title={title}
      input={input}
      inputComponent={
        <ToolVideoInput
          value={input}
          onChange={setInput}
          title="Upload Video"
        />
      }
      resultComponent={
        loading ? (
          <ToolFileResult
            title="Processing..."
            loading
            extension=""
          />
        ) : error ? (
          <Box color="error.main">{error}</Box>
        ) : (
          <ToolFileResult
            title="Rotated Video"
            value={result}
            extension="mp4"
          />
        )
      }
      initialValues={initialValues}
      validationSchema={validationSchema}
      getGroups={getGroups}
      compute={debouncedCompute}
      setInput={setInput}
    />
  );
}
```

---

### 3. Implement Rotation Logic & Validation
This module handles the core video processing logic for the Rotate Video tool using FFmpeg compiled to WebAssembly. It defines the supported rotation angles (0°, 90°, 180°, 270°) and maps each to the appropriate FFmpeg video filter. The `rotateVideo` function first validates the angle, loads FFmpeg if necessary, writes the input video to the virtual file system, applies the rotation using FFmpeg's command-line interface, and then retrieves the processed video. The result is returned as a new downloadable `.mp4` file with the rotation applied. This encapsulated logic enables client-side video transformation without relying on a backend server.
```typescript
// src/pages/tools/video/rotate/service.ts
import { createFFmpeg, fetchFile } from '@ffmpeg/ffmpeg';

const ffmpeg = createFFmpeg({ log: true });

const VALID_ANGLES = [0, 90, 180, 270] as const;
type RotationAngle = typeof VALID_ANGLES[number];

const ROTATE_FILTERS: Record<RotationAngle, string> = {
  0:   '',
  90:  'transpose=1',
  180: 'transpose=2,transpose=2',
  270: 'transpose=2'
};

export async function rotateVideo(
  inputFile: File,
  rotation: number
): Promise<File> {
  if (!VALID_ANGLES.includes(rotation as RotationAngle)) {
    throw new Error(`Invalid rotation angle: ${rotation}`);
  }

  if (!ffmpeg.isLoaded()) {
    await ffmpeg.load();
  }

  const inName = 'input.mp4';
  const outName = 'output.mp4';

  ffmpeg.FS('writeFile', inName, await fetchFile(inputFile));

  const args = ['-i', inName];
  const filter = ROTATE_FILTERS[rotation as RotationAngle];
  if (filter) {
    args.push('-vf', filter);
  }
  args.push('-c:v', 'libx264', '-preset', 'ultrafast', outName);

  await ffmpeg.run(...args);

  const data = ffmpeg.FS('readFile', outName);
  const blob = new Blob([data.buffer], { type: 'video/mp4' });
  return new File(
    [blob],
    `${inputFile.name.replace(/\.[^/.]+$/, '')}_rotated.mp4`,
    { type: 'video/mp4' }
  );
}
```
As can be seen in the example below, the implemented video rotation feature is working as expected. When a user uploads a video and selects a valid rotation angle, the system successfully processes the request, applies the desired transformation using FFmpeg, and returns the correctly rotated video. In cases where an invalid angle is provided, the system detects it early and returns a clear error message without attempting to process the video. This confirms that both validation and rotation logic are functioning correctly.
<p align="center">
  <img src="https://github.com/user-attachments/assets/a8bd5fd2-6cb1-40c5-84a5-dfdba5d37068" alt="UI" width="900"/>
</p>

<hr>
<h2> 🚀 Submission </h2>

After implementing the feature, a Pull Request (PR) was created to merge the changes into the main branch. The PR includes a description of the changes made, the files modified, and any additional information needed for the review process.

It can be found at: [PR #73](https://github.com/iib0011/omni-tools/pull/73). It was successfully merged into the main branch after passing the review process and all tests.
</body>
</html>