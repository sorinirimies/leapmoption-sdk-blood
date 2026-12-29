# leapmotion

Early Blood-language foundation for an independent Leap Motion SDK. The implementation is Blood, not Rust, and does not wrap Ultraleap's tracking runtime.

## Status

`blood run` discovers compatible USB devices through Linux sysfs without opening the camera. To try one frame through Blood's Linux x86_64 V4L2 path, use `blood run -- --capture /dev/video0` (replace the node with your controller's video node, not its metadata node). The probe uses the existing camera format and does not change firmware or run a vendor initialization sequence. Its 3-second timeout bounds polling, not kernel ioctls.

On the development machine, discovery found `f182:0003` at `1-10`. Linux `uvcvideo` exposes `/dev/video0` (YUYV video) and `/dev/video1` (metadata); both grant the user read/write access. Both `v4l2-ctl` and Blood reached stream start but timed out without receiving a frame. The independent `v4l2-ctl` probe also timed out requesting a single frame in YUYV modes 752×120 and 640×480. The raw USB node is root-writable only. Ultraleap's LeapUVC documentation says its stock UVC path requires a Windows firmware unlock; we have not established this unit's unlock state or proven the cause. OpenMotion documents a separate raw USB bring-up path. Neither an unlock nor raw USB initialization was attempted.

There are independently tested Blood modules for [stereo byte decoding](docs/stereo.md), [grayscale preprocessing](docs/inference.md), and [3D landmark triangulation](docs/tracking.md). They are not yet a live pipeline: V4L2 bytes have not been verified to match the decoder, and the SDK does not yet detect hands, match landmarks, or load device calibration.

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

SDK and diagnostic sources are entirely Blood. Linux discovery uses Blood's standard library; capture calls libc and the Linux V4L2 ABI directly. No Rust, C shim, shell subprocess, or vendor runtime is used. Linux x86_64 discovery is verified on hardware; successful capture and other targets are unverified.

`blood lint` currently reports `unwired_export` for the decoder, preprocessor, and triangulation APIs. These warnings remain visible until real callers can use them with verified data.

## Next steps

1. Validate protocol details from [Ultraleap's LeapUVC examples](https://github.com/leapmotion/leapuvc/tree/ba2121254aaf0859c407e483922ceaeaddbacad2) and independent references [OpenMotion](https://github.com/coleman-sagil/OpenMotion/tree/29b3ead5eb4ab23fa24f9451b8d682088c1d3c4c) and [OpenLeap](https://github.com/elinalijouvni/OpenLeap/tree/01552c175fa9f8a34eaa0217e6b6b8d37de57bb7). These are research references, not dependencies; their reported capture and tracking results were not reproduced here.
2. Map each discovered controller to its specific video nodes and report access problems.
3. Identify the device's stream-start requirements; implement and validate Blood camera capture, controls, and calibration.
4. Build and independently evaluate a tracking pipeline against recorded ground truth before claiming hand tracking.
