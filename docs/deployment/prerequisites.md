# Prerequisites

## Controller

To deploy the DSE Controller, you need to prepare the following:

* `x64 host` – a bare metal host or a virtual machine
* `8 CPU cores`, `8 GB RAM`, `80 GB storage`, if local file system is used for DSE storage
* `Linux OS`: `Ubuntu 22.04 LTS`, `Ubuntu 24.04 LTS`, `Debian 12`, `RHEL 9.4`, `Rocky Linux 9.4`, `CentOS Stream 9`

## Keysight Hardware

Use this option if you plan to use AresONE hardware to emulate RoCEv2 NICs:

* [AresONE-S 400GE][aresone_s_product_page] and [AresONE-M 800GE][aresone_m_product_page] hardware models are supported.
* Multiple AresONE hardware units in one single trial must be connected via  sync cables or synchronized via [Metronome Timing System][metronome_product_page].

[aresone_s_product_page]: https://www.keysight.com/us/en/products/ethernet-traffic-emulation/hardware-accelerators-for-protocol-and-load-test/aresone.html
[aresone_m_product_page]: https://www.keysight.com/us/en/products/ethernet-traffic-emulation/hardware-accelerators-for-protocol-and-load-test/aresone.html
[metronome_product_page]: https://www.keysight.com/us/en/products/ethernet-traffic-emulation/hardware-accelerators-for-protocol-and-load-test/metronome-timing-system.html

## Servers with RDMA NICs

Use this option if you plan to use x86 servers with RDMA NICs to run Data Flow Emulation (DFE). Server requirements:

* `x86-64` host with  RDMA NICs connected via PCI-E 5.0 (or above).
* Recommended `16 CPU cores`, `32 GB RAM`, `16 GB storage`
* RDMA RoCEv2 NICs: `Broadcom Thor-1 / Thor-2` and `Nvidia Connect-X 5 / ConnectX-6 / ConnectX-7` up to 400G. Other RoCEv2 NICs may work but were not tested.
* `Linux OS`: `Ubuntu 22.04 LTS`, `Ubuntu 24.04 LTS`, `Debian 12`, `RHEL 9.4`, `Rocky Linux 9.4`, `CentOS Stream 9`
* It is critical to have high precision time synchronization between the DFE hosts for accurate measurements. It is recommended to use PTP for this purpose.
* On RHEL-based systems please install the EPEL repository:

    ```bash
    sudo dnf install -y epel-release
    ```

