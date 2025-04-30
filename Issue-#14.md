# 🔧 Issue #14: GIF result not well defined

## 🆔 Issue Details
**ID**: #14 – BugFix: GIF speed-up output rendering issues  
**Type**: Bug Fix  
**Status**: Assigned → Partially Resolved → Reassigned  

## 📝 Description

### Initial Problem
The original implementation of the GIF speed-up feature produced output with an unwanted black border around the GIF. The proposed solution was to refactor the code to use FFmpeg (a powerful multimedia framework for handling audio/video processing) instead of the current implementation, since the project already used FFmpeg for video speed-up functionality.

![gif-bug-black-border](https://github.com/user-attachments/assets/aa201db2-6fe3-43c1-9136-15dc2ad0b537)

### Development Progress
While investigating the black border issue and working on the FFmpeg implementation:
1. The repository owner independently fixed the black border issue
2. The owner also migrated the implementation to use FFmpeg
3. These changes occurred within the same week the issue was assigned to us

### New Issue Discovery
After the FFmpeg migration, a new rendering issue emerged:
- Speed-up operations on GIFs using FFmpeg introduced an unwanted yellow border around transparent areas
- Root causes identified:
  - Incorrect palette handling during speed adjustment (`setpts`)
  - Loss of transparency during the re-encoding process

The issue was subsequently reassigned to us to address these new FFmpeg-related rendering problems.

![gif-bug-yellow-border](https://github.com/user-attachments/assets/d1c7f353-5e20-4472-93b0-4beae37ef4af)

## ✅ Requirements

**Platform**: Command-line tool / Library (Primarily FFmpeg-based processing)

**Feature Requirements**:

- Input: GIF file (with transparency support)
- Output: Sped-up version of input GIF (2x, 4x, 8x speed options)
- Processing Requirements:
  - Maintain original dimensions and transparency
  - No visual artifacts (black/yellow borders)
  - Preserve animation quality
- FFmpeg Parameters:
  - Proper palette handling during speed adjustment (`setpts`)
  - Correct alpha channel preservation
  - Optimized output file size

**Quality Requirements**:
- Output validation checklist:
  - ✅ No border artifacts (black or yellow)
  - ✅ Maintained transparency
  - ✅ Smooth animation at target speed
  - ✅ File size ≤ 150% of original

This feature/issue can be translated into a user story as follows:
```
As a content creator, I want to speed up GIF animations without introducing visual artifacts or losing transparency, so I can create better optimized animated content for my projects.
```

**Technical Constraints**:
- Must use existing FFmpeg implementation (no additional dependencies)
- Backward compatible with current video processing pipeline
- Maximum processing time: 2x original GIF duration


## 📂 Source Code Files

Considering the existing structure of the project, the following file will be modified:

| File | Purpose |
|------|---------|
| `src/pages/tools/video/gif/change-speed/index.tsx` | Page component for handling input/output and speed-up gif |

## 📐 Design of the Fix

### Problem Analysis
The core issue stemmed from **two distinct artifacts** in the GIF speed-up process:
1. **Black borders**: Caused by incorrect frame scaling/padding in the original implementation
2. **Yellow borders**: Emerged after switching to FFmpeg due to:
   - Improper transparency handling during palette regeneration
   - Color space mismatches during re-encoding

### Solution Concept
We designed a **two-stage processing pipeline** to address both artifacts while maintaining speed-up functionality:

#### 1. Frame Processing Stage
- **Dynamic Timing Adjustment**  
  Use FFmpeg's `setpts` to modify playback speed *without altering individual frames*
- **Parallel Stream Splitting**  
  Split the sped-up frames into two processing paths:
  - **Color Analysis Path**: Generates an optimized palette
  - **Frame Preservation Path**: Keeps raw frame data intact

#### 2. Palette Reconciliation Stage
- **Smart Palette Regeneration**  
  Create a unified color map (including transparency) from *all frames* using `palettegen`
- **Lossless Recomposition**  
  Reapply the new palette to the original frames via `paletteuse`, ensuring:
  - No color distortion
  - Preserved transparency
  - No artificial borders

![FFmpeg Filtergraph Concept](https://trac.ffmpeg.org/attachment/wiki/FilteringGuide/ffmpeg-filtergraph-simple.png)  
*Conceptual filtergraph for parallel processing (Adapted from FFmpeg docs)*

### Key Design Goals
- **Artifact Elimination**  
  Target 100% border-free outputs for transparent GIFs
- **Backward Compatibility**  
  Maintain support for existing speed multipliers (2x, 4x, etc.)
- **Quality Preservation**  
  No perceptible loss in animation smoothness or color fidelity

### Validation Strategy
- **Visual Inspection**  
  Verify absence of borders under different transparency scenarios
- **Metadata Checks**  
  Confirm preserved alpha channels via FFmpeg's `ffprobe`
- **Performance Benchmarking**  
  Compare processing time/file size against legacy implementation

## 🛠️ Implementation

### Core Fix: FFmpeg Filtergraph Optimization
The solution focused on replacing the basic `setpts` filter with an advanced `filter_complex` pipeline to handle both speed adjustment and palette preservation simultaneously.

#### Original Problematic Implementation
```typescript
await ffmpeg.exec([
  '-i',
  'input.gif',
  '-filter:v',
  `setpts=${1 / newSpeed}*PTS`, // Basic speed adjustment only
  '-f',
  'gif',
  'output.gif'
]);
```

#### Improved Implementation
```typescript
await ffmpeg.exec([
  '-i',
  'input.gif',
  '-filter_complex',
  `[0:v]setpts=${1 / newSpeed}*PTS,split[a][b];[a]palettegen[p];[b][p]paletteuse`,
  '-f',
  'gif',
  'output.gif'
]);
```

### Filtergraph Breakdown:

The complex filter addresses three critical aspects:

#### 1. Frame Timing Adjustment (`setpts`)