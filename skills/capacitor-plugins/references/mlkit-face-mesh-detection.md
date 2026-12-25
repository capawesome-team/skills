# MLKit Face Mesh Detection

Unofficial Capacitor plugin for ML Kit Face Mesh Detection. Generates 468 3D face mesh points.

**Package:** `@capacitor-mlkit/face-mesh-detection`

**Platforms:** Android only
**Documentation:** https://capawesome.io/docs/sdks/capacitor/mlkit/face-mesh-detection.md

## Installation

```bash
npm install @capacitor-mlkit/face-mesh-detection@9
npx cap sync
```

This installs version 9, the version for Capacitor 9. In a Capacitor 8 project, use `@8`. For Capacitor 7 or 6, use `@7` or `@6`.

## Configuration

### Android

No configuration required.

## Usage

```typescript
import { FaceMeshDetection, UseCase } from '@capacitor-mlkit/face-mesh-detection';

const { faceMeshs } = await FaceMeshDetection.processImage({
  path: 'path/to/image.jpg',
  useCase: UseCase.FaceMesh,
});
```

## Notes

- Android only. The plugin ships no iOS code. On iOS and on the Web `processImage()` rejects with the error code `UNIMPLEMENTED`.
- `FaceMesh` use case detects at most 2 faces; `BoundingBoxOnly` has no limit.
- SDK version is still beta.
