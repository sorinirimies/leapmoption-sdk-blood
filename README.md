# leapmotion

Early Blood-language foundation for an independent Leap Motion SDK. The implementation is Blood, not Rust, and does not wrap Ultraleap's tracking runtime.

## Status

The Blood library identifies compatible USB IDs and discovers devices through Linux sysfs. `blood run` runs a read-only diagnostic: it prints matching bus entries, exits 1 if none are found, and reports filesystem errors. It does not open the camera or require the Ultraleap runtime. No streaming, calibration, hand tracking, or permissions management is implemented yet.

On the development machine, the diagnostic found controller `f182:0003` at `1-10`. Linux `uvcvideo` exposes `/dev/video0` (YUYV video) and `/dev/video1` (metadata); both granted the current user read/write access. `v4l2-ctl` enumerated video formats and started streaming, but the default-mode smoke test timed out after eight seconds without dequeuing a frame. The raw USB node was root-writable only. The V4L2 tool was used for manual verification, not by the SDK.

## Development

Blood is pre-alpha; compiler behavior and safety guarantees may change. The installed compiler used for the initial checks was `blood 0.0.25` on Linux x86_64. Official latest release metadata reported `v0.0.26`; that version has not yet been tested here. No compiler is pinned.

```sh
blood --version
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
BLOOD_NO_VERDICT_CACHE=1 blood test --release
blood run
blood build --release -o ./leapmotion-doctor
./leapmotion-doctor
```

SDK and diagnostic sources are entirely Blood. No Rust, C shim, shell subprocess, or vendor tracking runtime is required by the implementation. Linux discovery uses OS facilities via Blood's standard library. The package has no external Blood dependencies and does not expose a C ABI. Linux x86_64 discovery is verified on hardware; other targets are untested.

## Next steps

1. Validate protocol details from [Ultraleap's LeapUVC examples](https://github.com/leapmotion/leapuvc/tree/ba2121254aaf0859c407e483922ceaeaddbacad2) and independent references [OpenMotion](https://github.com/coleman-sagil/OpenMotion/tree/29b3ead5eb4ab23fa24f9451b8d682088c1d3c4c) and [OpenLeap](https://github.com/elinalijouvni/OpenLeap/tree/01552c175fa9f8a34eaa0217e6b6b8d37de57bb7). These are research references, not dependencies; their reported capture and tracking results were not reproduced here.
2. Map each discovered controller to its specific video nodes and report access problems.
3. Identify the device's stream-start requirements; implement and validate Blood camera capture, controls, and calibration.
4. Build and independently evaluate a tracking pipeline against recorded ground truth before claiming hand tracking.
