# Frequently asked questions (FAQ)

- [Frequently asked questions (FAQ)](#frequently-asked-questions-faq)
	- [What is the "daemon"?](#what-is-the-daemon)
	- [Why macOS is no more supported?](#why-macos-is-no-more-supported)
	- [Why RAM timings are not reported?](#why-ram-timings-are-not-reported)
	- [Why Compute Unit (CU) / Workgroup Processor (WGP) / Execution Unit (EU) / Streaming Multiprocessor (SM) are not reported in Graphics tab?](#why-compute-unit-cu--workgroup-processor-wgp--execution-unit-eu--streaming-multiprocessor-sm-are-not-reported-in-graphics-tab)
	- [Why the package naming is not consistent?](#why-the-package-naming-is-not-consistent)
	- [Why CPU multipliers are not accurate?](#why-cpu-multipliers-are-not-accurate)
	- [Why AppImage version does not use system theme?](#why-appimage-version-does-not-use-system-theme)

***

## What is the "daemon"?

Please refer to the following page: [Daemon purpose](daemon-purpose)

## Why macOS is no more supported?

macOS was supported until v2.2.2, back in 2015. Then, support was dropped since v3.0.0. The reason behind this is because it was difficult to build, and poorly tested.
You can find several issues about this topic: https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues?q=is%3Aissue+macos

## Why RAM timings are not reported?

It would have been a feature that would have had its place in CPU-X, but this is not feasible, read [#96](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues/96) for more information.

## Why Compute Unit (CU) / Workgroup Processor (WGP) / Execution Unit (EU) / Streaming Multiprocessor (SM) are not reported in Graphics tab?

This information is provided by OpenCL library. OpenCL support was disabled by default since v4.5.3, read [#318](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues/318).  
You can still enable OpenCL support by setting `-DWITH_OPENCL=1` during CMake invocation, but if CPU-X crashes during start-up, you will have to disable it again.

## Why the package naming is not consistent?

The *Package* label in CPU tab may be provided by the built-in dmidecode if available, otherwise it may be provided by a fallback [database](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/blob/master/src/databases.h).  
In case of dmidecode, information is decoded from SMBIOS table, in Processor Information (Type 4) structure, as *Socket Designation*, so the label may be not consistent across different board vendor.

## Why CPU multipliers are not accurate?

By default, CPU multipliers are reported by libcpuid and read from CPU MSR (reading MSR requires privileges, so it requires the daemon). It may reports  non-boost values.  
The scaling driver may use different values as minimum and maximum multipliers. You can use values provided by the kernel by setting the `CPUX_FORCE_CPU_FALLBACK=mult` environment variable. Please note bus clock value is required to compute multipliers; if bus clock is not reported by CPU-X, you can set it by setting the `CPUX_BCLK` environment variable (e.g. `CPUX_BCLK=100` for a 100MHz bus clock).

## Why AppImage version does not use system theme?

Read [#323](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues/323).
