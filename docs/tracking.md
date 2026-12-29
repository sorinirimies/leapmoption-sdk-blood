# Rectified-stereo landmark geometry

`leapmotion.tracking` is a transport-independent geometry primitive, **not a hand detector or tracker**. It accepts a pair of caller-supplied 2D landmark observations and returns one 3D landmark or a typed `TriangulationError`. It does not read hardware, use the vendor runtime, infer landmarks from images, track identity over time, calculate confidence, or construct a hand skeleton.

## Contract

- Inputs have the same caller-defined landmark ID and the same frame timestamp in nanoseconds from one clock domain. The left input must have `.Left` eye and the right `.Right`. Exact timestamp equality is only a matching rule: the caller must establish that both images are physically synchronized.
- Coordinates are already undistorted and rectified pixel coordinates with origin at the image's top left, positive X right and positive Y down. Coordinates must lie in `[0, width)` and `[0, height)`.
- `Calibration` represents two rectified pinhole cameras with shared focal lengths `fx_px` and `fy_px`, separate principal points, and a positive horizontal baseline in metres. The right optical center is `baseline_m` metres along the left camera's positive X. Calibration must be independently measured, and the same image resolution, crop, orientation, camera ordering and rectification must be used at runtime. There are no built-in Leap calibration constants.
- Dimensions are 1 to 1,000,000 pixels; focal lengths are 0.000001 to 1,000,000 pixels; principal-point components are -1,000,000 to 1,000,000 pixels; baseline is 0.000001 to 1,000 metres; minimum disparity is 0.000001 to 1,000,000 pixels; vertical error limit is 0 to 1,000,000 pixels. These implementation bounds are inclusive and are not statements about a physical device. Non-finite values are rejected.
- Let `lx = left.x - left_cx`, `rx = right.x - right_cx`, and `ly`, `ry` be the similarly principal-point-corrected Y coordinates. `d = lx - rx` must be at least `min_disparity_px`, so zero, reversed and insufficient disparity fail. The absolute vertical difference `|ly - ry|` must be at most `max_vertical_error_px`.
- On success, `Z = fx * baseline / d`, `X = lx * Z / fx`, and `Y = ((ly + ry) / 2) * Z / fy`, in metres in the left-camera frame: positive X right, Y down, Z forward. The mean Y is used because noisy rectified observations can differ within the permitted threshold. The output retains the timestamp and landmark ID.
- Errors distinguish invalid calibration, invalid image coordinates, mismatched eye/ID/timestamp, incompatible vertical coordinates and insufficient positive disparity. A geometric success **does not** prove the observations belong to the same physical feature or even to a hand; incorrect stereo association can produce a plausible point. No uncertainty or accuracy guarantee is provided.

## Verification and remaining work

Analytic synthetic test cases check 3D coordinates, distinct principal points, threshold equality, reversed and small disparity, bad coordinates, non-finite numbers, mismatched observations and invalid calibration. They do **not** validate optical calibration, real sensor correspondence, synchronization, detector accuracy, device orientation or performance.

For an end-to-end hand-pose system, acquire and rectify actual synchronized stereo frames, obtain validated device-specific camera calibration and pixel ordering, implement a Blood-native landmark detector and association layer, and turn triangulated landmarks into temporally tracked hand poses. Validate against independent measured targets at known positions and hand-pose ground truth across distances, occlusions, motion and lighting, reporting error, missed detections, latency and failure rates. This module has not been tested with physical-device imagery.
