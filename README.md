# abb_librws — RWS 2.0 / RobotWare 7

[![RWS](https://img.shields.io/badge/RWS-2.0-blue.svg)](https://developercenter.robotstudio.com/api/RWS)
[![RobotWare](https://img.shields.io/badge/RobotWare-7.2.0-blue.svg)](https://developercenter.robotstudio.com/)
[![branch](https://img.shields.io/badge/branch-rws__v2-orange.svg)](https://github.com/phenomenon-robotics/abb_librws/tree/rws_v2)
[![GitHub Issues](https://img.shields.io/github/issues/phenomenon-robotics/abb_librws.svg)](https://github.com/phenomenon-robotics/abb_librws/issues)
[![license - BSD 3-Clause](https://img.shields.io/\:license-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

## Important Notes

This repository is a fork of the original [ros-industrial/abb_librws](https://github.com/ros-industrial/abb_librws) project.

The original library was developed for **Robot Web Services (RWS) 1.0** and RobotWare 6.x. Starting with RobotWare 7, ABB replaced RWS 1.0 with **RWS 2.0**, making the original implementation incompatible with newer controllers.

The `rws_v2` branch of this fork adapts `abb_librws` to **RWS 2.0** and has been developed against:

* **RobotWare 7.2.0**
* **Robot Web Services 2.0**
* ABB controllers using the RWS 2.0 HTTPS interface

For RobotWare 6.x / RWS 1.0 systems, use the original [ros-industrial/abb_librws](https://github.com/ros-industrial/abb_librws) repository.

> **Project status:** This branch is currently under development. Although the library has been adapted and used with RobotWare 7.2.0, not every API exposed by the original `abb_librws` library has necessarily been validated against RWS 2.0.

## RWS 2.0 Changes

The `rws_v2` branch contains changes required for communication with RobotWare 7.x controllers through RWS 2.0.

The main changes include:

* HTTPS communication using POCO `HTTPSClientSession`.

* RWS 2.0 response negotiation using:

  `Accept: application/xhtml+xml;v=2.0`

* RWS 2.0 form requests using:

  `Content-Type: application/x-www-form-urlencoded;v=2.0`

* Updated RWS resource and service URLs.

* Updated I/O signal access and write endpoints.

* Updated RAPID symbol access paths.

* Updated RAPID start and stop execution endpoints.

* Support for requesting and releasing **EDIT mastership** when modifying RAPID symbols.

* Updated XML/XHTML identifiers and parsing for RWS 2.0 responses.

* HTTPS/WebSocket communication support required by the newer RWS interface.

The objective is to preserve as much as possible of the public API of the original `abb_librws` library while adapting the underlying communication to RWS 2.0.

## Overview

`abb_librws` is a C++ library for interfacing with ABB robot controllers through **Robot Web Services (RWS)**.

This fork targets **RWS 2.0**, used by RobotWare 7.x controllers.

ABB's current RWS documentation is available here:

[ABB Robot Web Services documentation](https://developercenter.robotstudio.com/api/RWS)

See also [abb_libegm](https://github.com/ros-industrial/abb_libegm) for a companion library that interfaces with ABB's **Externally Guided Motion (EGM)** functionality.

Please note that this package has not been productized. It is provided **as-is**, and only limited support should be expected.

### Sketch

The following conceptual sketch from the original project illustrates how the RWS library interacts with an ABB robot controller and the EGM companion library.

![RWS sketch](docs/images/rws_sketch.png)

## Requirements

This branch is intended for:

* RobotWare **7.x**
* Robot Web Services **2.0**
* Tested during development with RobotWare **7.2.0**
* A controller with RWS access enabled
* HTTPS access to the robot controller

### Dependencies

* [POCO C++ Libraries](https://pocoproject.org)

  * Foundation
  * Net
  * NetSSL
  * Util
  * XML
* CMake
* A C++ compiler with support for the project

POCO `>= 1.4.3` is required due to WebSocket support.

## HTTPS Connection

RWS 2.0 uses HTTPS.

When connecting to a RobotWare 7 controller, the HTTPS port should be specified when necessary. ABB controllers normally expose the RWS HTTPS interface on port `443`.

For example:

```cpp
abb::rws::RWSClient client(
    "192.168.125.1",
    443,
    "<username>",
    "<password>");
```

### TLS Certificate Verification

The current implementation creates the POCO SSL context with certificate verification disabled.

This is convenient when communicating with controllers using ABB/self-signed certificates, but it means that the server certificate is **not authenticated by the client**.

This configuration should therefore only be used on trusted robot networks. Production deployments should consider enabling proper certificate verification.

## Building

Pull request [abb_librws#69](https://github.com/ros-industrial/abb_librws/pull/69) converted the original project from a Catkin package into a plain CMake package.

ROS users can therefore build it using several approaches:

* ROS 1: `catkin_make_isolated` or [catkin_tools](https://catkin-tools.readthedocs.io/en/latest/index.html)
* ROS 2: [colcon](https://colcon.readthedocs.io/en/released/)
* Standalone: CMake

To build the RWS 2.0 branch directly:

```bash
git clone --branch rws_v2 https://github.com/phenomenon-robotics/abb_librws.git
cd abb_librws

mkdir build
cd build

cmake ..
make -j$(nproc)
```

## Supported Functionality

RWS provides access to many resources in the robot controller.

The library exposes functionality for:

* Reading and writing I/O signals.
* Reading and writing RAPID data.
* Reading RAPID data properties.
* Starting, stopping and resetting RAPID execution.
* Subscriptions and WebSocket notifications.
* Uploading, downloading and removing files.
* Reading controller state.
* Reading controller operation mode.
* Reading mechanical unit joint and Cartesian values.
* Registering as a local/remote user.
* Turning controller motors on/off.
* Reading and setting the RAPID speed ratio.
* Reading the current RobotWare system information.
* Reading available RAPID tasks.

Because RWS changed significantly between version 1.0 and 2.0, the presence of an API in the library does **not automatically imply that it has been fully validated against RobotWare 7.2.0**.

Please report RWS 2.0 compatibility issues through the repository's [issue tracker](https://github.com/phenomenon-robotics/abb_librws/issues).

## Usage Hints

This is a generic library that can be used together with different RAPID programs and robot system configurations.

The primary classes are:

* [POCOClient](include/abb_librws/rws_poco_client.h)
  Sets up and manages HTTPS and WebSocket communication. It is unaware of the higher-level RWS protocol.

* [RWSClient](include/abb_librws/rws_client.h)
  Inherits from `POCOClient` and provides methods for accessing RWS services and resources.

* [RWSInterface](include/abb_librws/rws_interface.h)
  Encapsulates an `RWSClient` instance and provides higher-level convenience methods.

* [RWSStateMachineInterface](include/abb_librws/rws_state_machine_interface.h)
  Inherits from `RWSInterface` and provides the original integration with the ROS-Industrial StateMachine Add-In.

## StateMachine Add-In

The original `abb_librws` project contains support for the ROS-Industrial **StateMachine Add-In** through `RWSStateMachineInterface`.

This code is retained in this fork for compatibility with the original library.

However, **StateMachine Add-In compatibility with RobotWare 7.x has not been validated as part of the RWS 2.0 migration**.

Users depending on `RWSStateMachineInterface` should therefore verify the Add-In and RAPID configuration independently before relying on it with RobotWare 7 controllers.

For information about the original implementation, refer to the [upstream abb_librws repository](https://github.com/ros-industrial/abb_librws).

## Recommendations

* Test applications using RobotStudio and a Virtual Controller before connecting them to a real robot.
* Validate every RWS operation required by your application against the exact RobotWare version used in production.
* Be familiar with ABB robot safety requirements before remotely controlling controller functionality.
* Consider network and cyber-security implications before exposing a robot controller to external networks.
* Do not expose the RWS interface directly to untrusted networks.
* Consider enabling TLS certificate verification for production systems.

## Compatibility

| Branch / project                        | RWS version | RobotWare | Status                           |
| --------------------------------------- | ----------: | --------: | -------------------------------- |
| `ros-industrial/abb_librws`             |         1.0 |       6.x | Original upstream implementation |
| `phenomenon-robotics/abb_librws:rws_v2` |         2.0 |       7.x | Development branch               |
| `rws_v2` tested target                  |         2.0 |     7.2.0 | Tested during development        |

## Contributing

Contributions and RWS 2.0 compatibility fixes are welcome.

When reporting an issue, please include:

* RobotWare version.
* Controller type.
* RWS request URI.
* HTTP method.
* HTTP response code.
* Relevant RWS response body.
* A short code example reproducing the problem.

Issues can be submitted through:

[phenomenon-robotics/abb_librws/issues](https://github.com/phenomenon-robotics/abb_librws/issues)

## Upstream Project

This project is based on:

[ros-industrial/abb_librws](https://github.com/ros-industrial/abb_librws)

The original project and its contributors provided the architecture and implementation on which this RWS 2.0 adaptation is based.

## Acknowledgements

The **core development** of the original `abb_librws` project was supported by the European Union's Horizon 2020 project [SYMBIO-TIC](http://www.symbio-tic.eu/).

The SYMBIO-TIC project received funding from the European Union's Horizon 2020 research and innovation programme under grant agreement no. 637107.

<img src="docs/images/symbio_tic_logo.png" width="250">

The **open-source process** was supported by the European Union's Horizon 2020 project [ROSIN](http://rosin-project.eu/).

The ROSIN project received funding from the European Union's Horizon 2020 research and innovation programme under grant agreement no. 732287.

<img src="docs/images/rosin_logo.png" width="250">

The opinions expressed reflect only the authors' views and in no way reflect the opinions of the European Commission. The European Commission is not responsible for any use that may be made of the contained information.

### Special Thanks

Special thanks to [gavanderhoorn](https://github.com/gavanderhoorn) for guidance regarding open-source practices and ROS-Industrial conventions.

## License

This project retains the **BSD 3-Clause License** of the original `abb_librws` project.

See [LICENSE](LICENSE) for details.
