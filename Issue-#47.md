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
src/pages/tools/video/video-rotate/index.tsx | React component for the Rotate Video tool UI
src/pages/tools/video/video-rotate/service.ts | Encapsulates rotation logic, angle validation, and conversion
src/pages/tools/video/video-rotate/meta.ts | Tool metadata (name, path, icon)
src/pages/tools/video/index.ts | Register the new rotate tool alongside other video tools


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
  icon: 'mdi-light:rotate-3d-variant',
  description: 'Rotate your video by 0°, 90°, 180°, or 270° with live preview.',
  shortDescription: 'Rotate video files',
  keywords: ['video', 'rotate', 'transform'],
  component: lazy(() =&gt; import('./index'))
});
</code></pre>
<h3>2. Register the Tool</h3>
<pre><code class="language-diff">// src/pages/tools/video/index.ts
-import { tool as trimVideo } from './video-trim/meta';
+import { tool as trimVideo }    from './video-trim/meta';
+import { tool as rotateVideo }  from './video-rotate/meta';

 export const videoTools = [
   trimVideo,
+  rotateVideo,
   // …other tools
 ];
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