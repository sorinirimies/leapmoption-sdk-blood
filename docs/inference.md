# Native inference preparation

`leapmotion.inference.prepare_grayscale` is a pure Blood preprocessing primitive,
not an inference engine, hand detector, tracker, or model-specific adapter. It
accepts a tightly packed row-major grayscale `u8` plane, its dimensions, a
rectangular ROI in input pixels, and output dimensions. It returns an owned,
row-major, single-channel `Vec<f32>` normalized by division by 255. Input is
borrowed and never mutated. Use the stereo decoder to select a plane explicitly;
this module makes no claim about camera/eye identity or physical orientation.

The ROI is `[x, x + width) × [y, y + height)` and must lie wholly inside the
image. Dimensions must be nonzero. Both source and output are limited to
4,194,304 pixels; source length must exactly equal width × height. Validation
occurs before destination allocation and returns `InvalidSize`,
`InvalidPlaneLength`, or `InvalidRoi`; invalid input is not an empty tensor.
The destination sample at `(x,y)` maps to source
`(roi.x + floor((2*x+1)*roi.width/(2*out.width)),
roi.y + floor((2*y+1)*roi.height/(2*out.height)))`. This is nearest-neighbor
sampling at pixel centers, with an exact center tie selecting right/bottom.
These choices are deterministic, but **not** known to match any particular
model: many models require bilinear interpolation, RGB, a different range,
rotation, aspect-ratio-preserving padding, or different sensor normalization.
Do not use this function as a model contract without validating it against that
model's reference implementation.

## Model and implementation decision still open

Candidate families for evaluation include [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe)
(palm detection plus landmarks) and [Monado's Mercury hand tracking](https://gitlab.freedesktop.org/monado/monado)
(stereo-oriented). These are research leads, not dependencies, selected models,
or claims of real-time performance or device compatibility. Their code, model
weights, model distribution licenses, training/data rights and transitive assets
must each be checked from primary sources for the exact version before use; no
license compatibility has been established here, and no model or weights are
included. A permissive source-code license alone does not establish a right to
redistribute the associated weights. No model files were downloaded as part of
this change.

A native Blood implementation would require a bounded, validated model-format
reader and Blood implementations of every selected graph operator, including
precise tensor layouts, quantization and numerics; it cannot rely on a foreign
inference runtime. The feasibility, memory use, latency and any hardware
acceleration are unmeasured. Alternative: train and license a suitable small
model explicitly for the Leap stereo infrared images. Neither approach turns the
current preprocessing into hand observations by itself.

Before claiming hand tracking, obtain permission for representative infrared
stereo sequences and ground-truth labels; pin authorized reference weights;
create independent golden fixtures for image preprocessing, every operator and
end-to-end landmark outputs; evaluate orientation, occlusion, multiple hands,
lighting, accuracy, false positives and real-time latency on the target device.
No physical camera, hand data, models or real-world accuracy were tested here.
