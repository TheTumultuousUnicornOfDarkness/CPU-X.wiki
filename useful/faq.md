# Frequently asked questions (FAQ)

- [Frequently asked questions (FAQ)](#frequently-asked-questions-faq)
	- [Why CPU-X won't start?](#why-cpu-x-wont-start)
	- [Why some labels are empty?](#why-some-labels-are-empty)
	- [Why CPU usage is high?](#why-cpu-usage-is-high)
	- [What is the "daemon"?](#what-is-the-daemon)
	- [Why macOS is no more supported?](#why-macos-is-no-more-supported)
	- [Why RAM timings are not reported?](#why-ram-timings-are-not-reported)
	- [Why Compute Unit (CU) / Workgroup Processor (WGP) / Execution Unit (EU) / Streaming Multiprocessor (SM) are not reported in Graphics tab?](#why-compute-unit-cu--workgroup-processor-wgp--execution-unit-eu--streaming-multiprocessor-sm-are-not-reported-in-graphics-tab)
	- [Why the package naming is not consistent?](#why-the-package-naming-is-not-consistent)
	- [Why CPU multipliers are not accurate?](#why-cpu-multipliers-are-not-accurate)
	- [Why AppImage version does not use system theme?](#why-appimage-version-does-not-use-system-theme)
	- [Why all CPU architectures are not supported?](#why-all-cpu-architectures-are-not-supported)

***

## Why CPU-X won't start?

* First of all, check binary permissions (do a `chmod 755 cpu-x` if they are wrong).
* If this doesn't solve the problem, run CPU-X with `--verbose` argument, and read produced output in terminal. If you are confronted to a bug, please [open a new issue](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues/new/choose).

## Why some labels are empty?

* If you manually build CPU-X, check dependencies.
* CPU-X needs **root** privileges to run fine. Opening CPU-X as regular user will lead of blank labels. You can start the **daemon** to avoid to run the UI as root user (on a graphical environment, use the `Start daemon` button; you can read [how to start the daemon without asking password](../wiki/tips-and-tricks#start-daemon-without-asking-password)).
* If none of previous cases, your hardware is not recognized by a library.

## Why CPU usage is high?

* You can decrease refresh time with `--refresh` argument to avoid CPU-X high CPU usage.
* If current tab is **Caches** or **Bench** (and a benchmark is running), this is a normal behavior.

## What is the "daemon"?

Please refer to the following page: [Daemon purpose](daemon-purpose)

## Why macOS is no more supported?

macOS was supported until v2.2.2, back in 2015. Then, support was dropped since v3.0.0. The reason behind this is because it was difficult to build, and poorly tested.
You can find several issues about this topic: https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues?q=is%3Aissue+macos

## Why RAM timings are not reported?

It would have been a feature that would have had its place in CPU-X, but this is not feasible, read [#96](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues/96) for more information.

## Why Compute Unit (CU) / Workgroup Processor (WGP) / Execution Unit (EU) / Streaming Multiprocessor (SM) are not reported in Graphics tab?

This information is provided by OpenCL library, but OpenCL is known to crash on Linux (read [#318](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues/318)).

## Why the package naming is not consistent?

The *Package* label in CPU tab may be provided by the built-in dmidecode if available, otherwise it may be provided by a fallback [database](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/blob/master/src/databases.h).  
In case of dmidecode, information is decoded from SMBIOS table, in Processor Information (Type 4) structure, as *Socket Designation*, so the label may be not consistent across different board vendor.

## Why CPU multipliers are not accurate?

By default, CPU multipliers are reported by libcpuid and read from CPU MSR (reading MSR requires privileges, so it requires the daemon). It may reports  non-boost values.  
The scaling driver may use different values as minimum and maximum multipliers. You can use values provided by the kernel by setting the `CPUX_FORCE_CPU_FALLBACK=mult` environment variable. Please note bus clock value is required to compute multipliers; if bus clock is not reported by CPU-X, you can set it by setting the `CPUX_BCLK` environment variable (e.g. `CPUX_BCLK=100` for a 100MHz bus clock).

## Why CPU voltage is different than lm_sensors?

That is because the CPU-X daemon read the CPU voltage from CPUs MSRs, refer to [#381](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X/issues/381) for more details.

## Why all CPU architectures are not supported?

In [REAMDE.md](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X?tab=readme-ov-file#cpu-architectures), you can see that only some CPU ISA/architectures are supported.  
This is because CPU-X relies on libcpuid, and [libcpuid only support a few CPU architectures](https://github.com/anrieff/libcpuid?tab=readme-ov-file#cpu-architectures). The main reason is because libcpuid uses assembly instructions to detect CPU:
- x86: based on the `cpuid` instruction (e.g. [`exec_cpuid()`](https://github.com/anrieff/libcpuid/blob/ab2bb1e2a5eb9dfa80e39e3660b73522c8c92d23/libcpuid/asm-bits.c#L84))
- ARM: based on the `mrc` and `mrs` instructions (e.g. [`cpuid_read_sysreg()` (cpuid kernel module)](https://github.com/anrieff/libcpuid/blob/ab2bb1e2a5eb9dfa80e39e3660b73522c8c92d23/drivers/arm/linux/cpuid.c#L51-L57) and [`cpu_exec_mrs()` (trapped instruction by kernel)](https://github.com/anrieff/libcpuid/blob/ab2bb1e2a5eb9dfa80e39e3660b73522c8c92d23/libcpuid/asm-bits.h#L70-L80)).

In other words, supporting a CPU architecture requires code specific to this architecture, writing such code is complex, and testing requires specific hardware (or emulation).
