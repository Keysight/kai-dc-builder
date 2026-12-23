# Index of Releases

Software and release notes for every release are on the [KAI Data Center Builder download page][downloads]. Downloads need a Keysight login.

### 27.0 December 2026 Release
* [`27.0`][downloads] – DSE 2.35.31-1, DFE 2.39.4-43
* Requires IxOS 27.0.2701.16 and IxNetwork Web 27.0.2712.30 (AresONE-M/S), or KCOS 27.0.161 and IxNetwork Web Helm chart 27.0.1350 (AresONE 1600GE); License Server 4.4.0-305
* Trials with more than 32 ranks need IxNetwork installed off chassis; see the release notes on the download page
* Deployment kit: `aidc/env.2.35.31` (named after the DSE version), DSE container behind the Ingress Controller 1.2.23 (started by default). Download "KAI Distributed System Experiments (DSE) Ingress Controller - Docker" from the download page and load it with `docker load -i`.

### 26.2 October 2026 Release
* [`26.2`][downloads] – DSE 2.28.27-3, DFE 2.37.0-7
* Requires IxOS 26.6.1000.15 and IxNetwork Web 26.6.2680.79 (AresONE-M/S), or KCOS 26.6.97 and IxNetwork Web Helm chart 26.6.1135 (AresONE 1600GE); License Server 4.4.0-305
* Trials with 32 or more ranks need IxNetwork installed off chassis; see the release notes on the download page
* Deployment kit: `aidc/env.2.28.27` (named after the DSE version), DSE container behind the Ingress Controller 1.2.18 (started by default). Download "KAI Distributed System Experiments (DSE) Ingress Controller - Docker" from the download page and load it with `docker load -i`.

### 2.22 August 2026 Release
* [`2.22.8`][downloads] – DSE 2.22.8-4, DFE 2.26.0-53
* Requires IxOS 26.5.2601.26 and IxNetwork Web 26.5.2655.79 (AresONE-M/S), or KCOS 26.5.151 and IxNetwork Web Helm chart 26.5.1135 (AresONE 1600GE); License Server 4.4.0-305
* Deployment kit: `aidc/env.2.22.8` with `aidc/compose.v2.yml`, a single DSE container. The optional Ingress Controller 1.2.9 from the download page is not part of this kit.

### 2.11 April 2026 Release
* [`2.11.3`][downloads] – DSE 2.11.3-5, DFE 2.13.1-14
* Requires IxOS 26.1.2611.19 and IxNetwork Web 26.1.2650.133 with AresONE hardware; License Server 4.4.0-305
* Deployment kit: `aidc/env.2.11.3`

### 2.2 February 2026 Release
* [`2.2.5`][downloads]
* Breaking changes
    * [Migration to Storage v2](./2.0/migrate-storage.md)

### 1.0 July 2025 Release
* [`1.0.2`][downloads]

[downloads]: https://www.keysight.com/us/en/lib/software-detail/computer-software/kai-data-center-builder.html
