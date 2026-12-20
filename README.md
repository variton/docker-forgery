# Docker Forgery

This repository contains Dockerfiles for developing, testing, and packaging
Variton projects. Follow the directory links for each image's build instructions
and configuration files.

## Development environments

| Directory | Purpose |
| --- | --- |
| [absp/local](absp/local/) | Develop the ABSP Python package locally. |
| [back-end/xaw-pbe](back-end/xaw-pbe/) | Develop the XAW-PBE backend. |
| [cxx-core/debian](cxx-core/debian/) | Build C++ software on Debian with GCC 14. |
| [cxx-core/ubuntu](cxx-core/ubuntu/) | Build C++ software on Ubuntu with the distribution's default compiler. |
| [embedded/pico](embedded/pico/) | Develop firmware for Raspberry Pi Pico. |
| [perfalgo](perfalgo/) | Develop perfalgo. |
| [py-core](py-core/) | Build core Python packages. |
| [streaming/mdev](streaming/mdev/) | Develop video streaming software. |
| [web-client/svelte-kit](web-client/svelte-kit/) | Develop the SvelteKit web client. |
| [xcicd/dev](xcicd/dev/) | Develop xcicd. |
| [xphide](xphide/) | Develop xphide. |
| [xpylib](xpylib/) | Build higher-level Python packages. |

## CI and packaging

| Directory | Purpose |
| --- | --- |
| [ci/slim](ci/slim/) | Run GitHub and GitLab CI jobs with Python 3.14. |
| [xcicd/ci](xcicd/ci/) | Run CI jobs for xcicd. |
| [fpm](fpm/) | Build Debian packages, RPMs, and tar archives with FPM. |

## XAW-PBE application image

The [absp/xaw-pbe Dockerfile](absp/xaw-pbe/Dockerfile) runs XAW-PBE on
port 7777. Use the XAW-PBE project root as the Docker build context.
The Dockerfile copies `pyproject.toml`, `uv.lock`, `src/`, `tests/`, and
`nr-tests/` from that directory.
