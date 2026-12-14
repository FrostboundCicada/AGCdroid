# Kernel configuration required by the AGCdroid module workflow

The workflow `.github/workflows/build-kagc.yml` deliberately refuses to build unless this directory contains:

```
kernel-config/.config
```

Use the configuration exposed by the phone's currently running kernel as the starting point. In a root shell on the phone:

```sh
zcat /proc/config.gz > /sdcard/Download/.config
```

Then add that file to this repository at `kernel-config/.config` and commit it.

The workflow also checks that the generated kernel release exactly equals the phone's `uname -r`. A mismatch stops the build rather than producing a module for a different release.

**Important:** `/proc/config.gz` is the running kernel's exported configuration, not proof of the exact original build tree. The kernel source revision must also match the source used to build the running kernel. The workflow's default source revision is pinned for reproducibility, but the original kernel build downloaded a moving branch archive and did not record its commit SHA. Therefore, a successful release/vermagic check alone does not prove that the internal `struct module` layout is identical. Do not try loading the result until the source revision and configuration have been confirmed against the original build.
