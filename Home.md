`casperfpga` is a python library used to interact and interface with [**CASPER** Hardware](https://casper.berkeley.edu/wiki/Hardware). Functionality includes being able to reconfigure firmware, as well as read and write registers across the various communication interfaces.

This wiki builds on the following points mentioned in the README, and expands on the methods and utilities exposed to the end user:
1. [Installation](#installation)
2. [Usage](#usage)
   1. [Getting Started](https://casper.berkeley.edu/wiki/Tutorials)
   2. [Methods and Utilities](#methods-and-utilities)
3. [Contributing](#contributing)

### NOTE to existing casperfpga users: ###

From commit [`a5e7dcc`](https://github.com/ska-sa/casperfpga/tree/a5e7dcc05d4b0234d05e808fc6b8ab91485b8051) and earlier the method of instantiating e.g. a SKARAB object was as follows:

```python
In [1]: import casperfpga
In [2]: skarab = casperfpga.SkarabFpga('skarab010103')
In [3]: roach = casperfpga.katcp_fpga.KatcpFpga('roach020203')
```

As of commit [`4adffc0`](https://github.com/ska-sa/casperfpga/commit/4adffc0994c56c38dafe6a395d3ed94e8e9477cc) the method of instantiating a ROACH or SKARAB was altered to be done intelligently. `casperfpga` automatically works out whether the parameter given in its instantiation is a SKARAB or ROACH board.

```python
In [1]: import casperfpga
In [2]: skarab = casperfpga.CasperFpga('skarab010103')
DEBUG:root:skarab010103 seems to be a SKARAB
INFO:casperfpga.transport_skarab:skarab010103: port(30584) created & connected.
DEBUG:root:casperfpga.casperfpga:skarab010103: now a CasperFpga
In [3]: roach = casperfpga.CasperFpga('roach020203')
DEBUG:root:roach020203 seems to be a ROACH
INFO:casperfpga.transport_katcp:roach020203: port(7147) created and connected.
DEBUG:root:casperfpga.casperfpga:roach020203: now a CasperFpga
```

## Installation ##
There are a number of prerequisites required for the casperfpga package.

```shell
$ sudo apt-get install python-pip
$ sudo pip install ply tornado futures futures unittest2 mock ProxyTypes numpy
$ # mock might give some warnings, they are not critical and can be ignored.
```

Then clone the casperfpga repository. The **master** branch is home to the latest, most stable build of casperfpga.

```shell
$ git clone https://github.com/ska-sa/casperfpga.git
$ cd casperfpga
$ sudo python setup.py install
[sudo] password for user:
*
```

To check that casperfpga has been installed correctly open an ipython session and import casperfpga.
```shell
$ ipython
*
```
```python
In [1]: import casperfpga
*
```

If you receive any errors after this please feel free to contact anyone on the [CASPER Mailing List](mailto:casper@lists.berkeley.edu), or check the [Mailing List Archive](http://www.mail-archive.com/casper@lists.berkeley.edu/) to see if your issue has been resolved already.

## Usage ##

### Getting Started: ###
The introductory tutorials for [ROACH](https://casper.berkeley.edu/wiki/Introduction_to_Simulink), [ROACH2](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_ROACH2) and [SKARAB](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_SKARAB) serve as a guide to the entire process of:
* Creating an FPGA design in Simulink using the CASPER and Xilinx Blocksets
* Building the design using the toolflow, and lastly
* Reconfiguring your SKARAB board with the generated .fpg file

`casperfpga` is written in python and mainly used to communicate with CASPER Hardware and reconfigure it's firmware. Hence the medium of communication is usually done through an ipython session, as shown below:

```python
import casperfpga
fpga = casperfpga.CasperFpga('skarab_host or roach_name')
fpga.upload_to_ram_and_program('your_file.fpg')
```

It is also worth noting at this moment that existing ROACH/2 users are familiar with the generated .bof files being stored on the ROACH's Network File System (NFS). This however is **not** the case with SKARAB, where an fpg file is stored on and programmed/uploaded from the **client-side**. 

This in turn means that if you connect to a board and want to find out what registers are available to you, you would need the fpg file that was written to it in order to [parse](https://github.com/ska-sa/casperfpga/wiki/API-Documentation#get_system_information) the information again (and access via [fpga.listdev()](https://github.com/ska-sa/casperfpga/wiki/API-Documentation#listdev)). This is because the Register-Memory Mapping is not stored on the SKARAB, and is kept local to the ipython session in which it was last programmed/reconfigured.

### Methods and Utilities: ###
[The methods described here](https://github.com/ska-sa/casperfpga/wiki/API-Documentation) are part of the `casperfpga` transport layer, and are common to [**CASPER** Hardware](https://casper.berkeley.edu/wiki/Hardware) unless otherwise specified. The descriptions below aim to clarify implementation of commonly-used methods, and assumes the following:
1. You are working on a machine that has casperfpga and its associated requirements installed
2. You are working on a machine that supports an interactive python (ipython) session
3. You are in an ipython session and have imported casperfpga, as described above

#### Instantiating your casperfpga object: casperfpga.CasperFpga() ####

```python
In [1]: import casperfpga
In [2]: fpga = casperfpga.CasperFpga('skarab_host or roach_name')
*
```

#### Reconfiguring firmware with .fpg files: fpga.upload_to_ram_and_program() ####

In the case of reconfiguring SKARAB firmware, ensure that the fpg file is in the on the machine/server that is connected to your SKARAB.

```python
In [3]: filename = 'your_file.fpg'
In [4]: fpga.upload_to_ram_and_program(filename)
*
```

#### Estimating the FPGA's clock speed: fpga.estimate_clock_speed() ####

```python
In [5]: fpga.estimate_clock_speed()
*
```

## Contributing ##

Fork this repo, add your changes and issue a pull request.

