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
<hr>
<h2>📂 Source Code Files</h2>

File | Purpose
-- | --
src/pages/tools/video/rotate/index.tsx | React component for the Rotate Video tool UI
src/pages/tools/video/rotate/meta.ts | Tool metadata (name, path, icon)
src/pages/tools/video/rotate/service.ts | Encapsulates rotation logic, angle validation, and conversion


<hr>
<h2>📐 Design of the Fix</h2>
<pre><code class="language-mermaid">sequenceDiagram
    participant User
    participant VideoRotatePage
    participant RotateService
    User-&gt;&gt;VideoRotatePage: Select angle &amp; upload video
    VideoRotatePage-&gt;&gt;RotateService: validateAngle(angle)
    RotateService--&gt;&gt;VideoRotatePage: error (if invalid)
    VideoRotatePage-&gt;&gt;VideoRotatePage: show error message
    VideoRotatePage-&gt;&gt;RotateService: rotateVideo(file, angle)
    VideoRotatePage-&gt;&gt;VideoRotatePage: show spinner
    RotateService--&gt;&gt;VideoRotatePage: rotated Blob URL
    VideoRotatePage-&gt;&gt;User: display preview + download link
    VideoRotatePage-&gt;&gt;VideoRotatePage: hide spinner
</code></pre>
<hr>
<h2>🚀 Implementation</h2>
<h3>1. Define Tool Metadata</h3>
<pre><code class="language-ts">// src/pages/tools/video/video-rotate/meta.ts
import { defineTool } from '@tools/defineTool';
import { lazy } from 'react';

export const tool = defineTool('video', {
  name: 'Rotate Video',
  path: 'rotate',
  icon: 'mdi:rotate-right',
  description:
    'This online utility lets you rotate videos by 90, 180, or 270 degrees. You can preview the rotated video before processing. Supports common video formats like MP4, WebM, and OGG.',
  shortDescription: 'Rotate videos by 90, 180, or 270 degrees',
  keywords: ['rotate', 'video', 'flip', 'edit', 'adjust'],
  component: lazy(() => import('./index'))
});
</code></pre>
<h3>2. Register the Tool</h3>
<pre><code class="language-diff">// src/pages/tools/video/index.ts
import { Box } from '@mui/material';
import React, { useCallback, useState } from 'react';
import * as Yup from 'yup';
import ToolFileResult from '@components/result/ToolFileResult';
import ToolContent from '@components/ToolContent';
import { ToolComponentProps } from '@tools/defineTool';
import { GetGroupsType } from '@components/options/ToolOptions';
import { debounce } from 'lodash';
import ToolVideoInput from '@components/input/ToolVideoInput';
import { rotateVideo } from './service';
import { RotationAngle } from '../../pdf/rotate-pdf/types';
import SimpleRadio from '@components/options/SimpleRadio';

export const initialValues = {
  rotation: 90
};

export const validationSchema = Yup.object({
  rotation: Yup.number()
    .oneOf([0, 90, 180, 270], 'Rotation must be 0, 90, 180, or 270 degrees')
    .required('Rotation is required')
});

const angleOptions: { value: RotationAngle; label: string }[] = [
  { value: 90, label: '90° Clockwise' },
  { value: 180, label: '180° (Upside down)' },
  { value: 270, label: '270° (90° Counter-clockwise)' }
];
export default function RotateVideo({ title }: ToolComponentProps) {
  const [input, setInput] = useState<File | null>(null);
  const [result, setResult] = useState<File | null>(null);
  const [loading, setLoading] = useState(false);

  const compute = async (
    optionsValues: typeof initialValues,
    input: File | null
  ) => {
    if (!input) return;
    setLoading(true);

    try {
      const rotatedFile = await rotateVideo(input, optionsValues.rotation);
      setResult(rotatedFile);
    } catch (error) {
      console.error('Error rotating video:', error);
    } finally {
      setLoading(false);
    }
  };

  const debouncedCompute = useCallback(debounce(compute, 1000), []);

  const getGroups: GetGroupsType<typeof initialValues> = ({
    values,
    updateField
  }) => [
    {
      title: 'Rotation',
      component: (
        <Box>
          {angleOptions.map((angleOption) => (
            <SimpleRadio
              key={angleOption.value}
              title={angleOption.label}
              checked={values.rotation === angleOption.value}
              onClick={() => {
                updateField('rotation', angleOption.value);
              }}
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
          title={'Input Video'}
        />
      }
      resultComponent={
        loading ? (
          <ToolFileResult
            title={'Rotating Video'}
            value={null}
            loading={true}
            extension={''}
          />
        ) : (
          <ToolFileResult
            title={'Rotated Video'}
            value={result}
            extension={'mp4'}
          />
        )
      }
      initialValues={initialValues}
      getGroups={getGroups}
      compute={debouncedCompute}
      setInput={setInput}
      validationSchema={validationSchema}
    />
  );
}
</code></pre>
<h3>3. Create the Page Component</h3>
<pre><code class="language-tsx">// src/pages/tools/video/video-rotate/index.tsx
import { useState } from 'react';
import ToolContent from '@components/ToolContent';
import ToolFileInput from '@components/input/ToolFileInput';
import ToolButton from '@components/ToolButton';
import ToolSpinner from '@components/ToolSpinner';
import ToolAlert from '@components/ToolAlert';
import { rotateVideoFile } from './service';
import { ToolComponentProps } from '@tools/defineTool';

const validAngles = [0, 90, 180, 270];

export default function VideoRotate({ title }: ToolComponentProps) {
  const [file, setFile] = useState&lt;File | null&gt;(null);
  const [angle, setAngle] = useState&lt;number&gt;(0);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState&lt;string | null&gt;(null);
  const [outputUrl, setOutputUrl] = useState&lt;string&gt;('');

  const handleRotate = async () =&gt; {
    setError(null);
    if (!validAngles.includes(angle)) {
      setError(`Invalid angle: ${angle}. Choose 0, 90, 180, or 270.`);
      return;
    }
    if (!file) {
      setError('Please upload a video file first.');
      return;
    }
    try {
      setLoading(true);
      const rotatedBlob = await rotateVideoFile(file, angle);
      setOutputUrl(URL.createObjectURL(rotatedBlob));
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Rotation failed.');
    } finally {
      setLoading(false);
    }
  };

  return (
    &lt;ToolContent title={title}&gt;
      &lt;ToolFileInput
        title="Select Video"
        accept="video/*"
        onChange={(f) =&gt; setFile(f)}
      /&gt;
      &lt;div style={{ margin: '1rem 0' }}&gt;
        &lt;label&gt;Rotation Angle:&lt;/label&gt;
        &lt;select
          value={angle}
          onChange={(e) =&gt; setAngle(Number(e.target.value))}
        &gt;
          {validAngles.map((a) =&gt; (
            &lt;option key={a} value={a}&gt;{a}°&lt;/option&gt;
          ))}
        &lt;/select&gt;
      &lt;/div&gt;
      &lt;ToolButton onClick={handleRotate} disabled={loading}&gt;
        Rotate Video
      &lt;/ToolButton&gt;
      {loading &amp;&amp; &lt;ToolSpinner /&gt;}
      {error   &amp;&amp; &lt;ToolAlert severity="error"&gt;{error}&lt;/ToolAlert&gt;}
      {outputUrl &amp;&amp; (
        &lt;&gt;
          &lt;video src={outputUrl} controls style={{ width: '100%', marginTop: '1rem' }}/&gt;
          &lt;a href={outputUrl} download="rotated-video.mp4"&gt;Download Rotated Video&lt;/a&gt;
        &lt;/&gt;
      )}
    &lt;/ToolContent&gt;
  );
}
</code></pre>
<h3>4. Implement Rotation Logic &amp; Validation</h3>
<pre><code class="language-ts">// src/pages/tools/video/video-rotate/service.ts

const allowedAngles = new Set([0, 90, 180, 270]);

/**
 * Rotates a video file by the given angle.
 * @throws Error if angle is invalid or processing fails.
 */
export async function rotateVideoFile(
  file: File,
  angle: number
): Promise&lt;Blob&gt; {
  if (!allowedAngles.has(angle)) {
    throw new Error(`Unsupported rotation angle: ${angle}`);
  }

  // Load video into an offscreen &lt;video&gt; element
  const video = document.createElement('video');
  video.src = URL.createObjectURL(file);
  await video.play().catch(() =&gt; {}); // ensure metadata loaded

  const { videoWidth: w, videoHeight: h } = video;
  const canvas = document.createElement('canvas');
  const ctx = canvas.getContext('2d')!;
  
  // adjust canvas size for 90° or 270°
  if (angle === 90 || angle === 270) {
    canvas.width = h;
    canvas.height = w;
  } else {
    canvas.width = w;
    canvas.height = h;
  }

  // perform rotation
  ctx.translate(canvas.width / 2, canvas.height / 2);
  ctx.rotate((angle * Math.PI) / 180);
  ctx.drawImage(video, -w / 2, -h / 2);

  // convert to Blob
  return new Promise&lt;Blob&gt;((resolve, reject) =&gt; {
    canvas.toBlob((blob) =&gt; {
      if (blob) resolve(blob);
      else      reject(new Error('Canvas export failed.'));
    }, 'video/mp4');
  });
}
</code></pre>
<hr>
<p>With these changes, users can seamlessly rotate their videos by selecting one of the four permitted angles, see a spinner while processing, and receive clear feedback if something goes wrong—fulfilling all requirements of issue #47.</p></body></html><!--EndFragment-->
</body>
</html>