# tt-cluster-fw

## Overview
tt-cluster-fw is the firmware for the Tenstorrent RISC-V cluster. It
runs on the microcontroller inside the Cluster Power Logic (CPL), the
block that manages a cluster of Tenstorrent RISC-V cores.

The firmware is responsible for:

* boot and reset of the cores and other cluster components
* initialisation of the cluster
* power management
* frequency control

### Hardware Support

tt-cluster-fw currently targets the Ascalon cluster as used in the
Atlantis SoC.

## Using

tt-cluster-fw is in early development. Build and test instructions will
be added here as the code lands.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for information on how to contribute to this project.

## License

This project is licensed under the terms described in:

* [LICENSE](LICENSE) – code license
* [LICENSE_understanding.txt](LICENSE_understanding.txt) – license summary and clarification
