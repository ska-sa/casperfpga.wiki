# casperfpga #

`casperfpga` is a python library used to interact and interface with [**CASPER** Hardware](https://casper.berkeley.edu/wiki/Hardware). Functionality includes being able to reconfigure firmware, as well as read and write registers across the various communication interfaces.

This wiki builds on the following points mentioned in the README, and expands on the methods and utilities exposed to the end user:
1. Installation
2. Usage
   1. [Getting Started](https://casper.berkeley.edu/wiki/Tutorials)
   2. Methods and Utilities
3. Contributing

### NOTE to existing casperfpga users: ###

From commit [`a5e7dcc`](https://github.com/ska-sa/casperfpga/tree/a5e7dcc05d4b0234d05e808fc6b8ab91485b8051) and earlier the method of instantiating e.g. a SKARAB object was as follows:

> `In [1]: import casperfpga`

> `In [2]: skarab = casperfpga.SkarabFpga('skarab010103')`

> `In [3]: roach = casperfpga.katcp_fpga.KatcpFpga('roach020203')`

As of commit [`4adffc0`](https://github.com/ska-sa/casperfpga/commit/4adffc0994c56c38dafe6a395d3ed94e8e9477cc) the method of isntantiating a ROACH or SKARAB was altered to be done intelligently. `casperfpga` automatically works out whether the parameter given in its instantiation is a SKARAB or ROACH board.

> `In [1]: import casperfpga`

> `In [2]: skarab = casperfpga.CasperFpga('skarab010103')`

> `DEBUG:root:skarab010103 seems to be a SKARAB`

> `**`

> `INFO:casperfpga.transport_skarab:skarab010103: port(30584) created & connected.`

> `DEBUG:root:casperfpga.casperfpga:skarab010103: now a CasperFpga`

> `**`

> `In [3]: roach = casperfpga.CasperFpga('roach020203')`

> `DEBUG:root:roach020203 seems to be a ROACH`

> `**`

> `INFO:casperfpga.transport_katcp:roach020203: port(7147) created and connected.`

> `DEBUG:root:casperfpga.casperfpga:roach020203: now a CasperFpga`


## 1. Installation ##
First, you will need to clone the casperfpga repository. The **master** branch is home to the latest, most stable build of casperfpga.

It is most common to have SKARABs/ROACHs connected to a server, allowing multiple users to gain access remotely.

```
user@this-pc:~/home/user$ ssh user@some-server
user@some-server's password:
*
user@some-server:~/home/user$ git clone https://github.com/ska-sa/casperfpga.git
user@some-server:~/home/user$ cd casperfpga
user@some-server:~/home/user/casperfpga$ sudo python setup.py install
[sudo] password for user:
*
*
```
Given the user has admin privileges on the server, executing the steps above will install casperfpga for all users on this server.

## 2. Usage ##

### Getting Started: ###

[This tutorial](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_SKARAB) serves as a guide to the entire process of:
* Creating an FPGA design in Simulink using the CASPER and Xilinx Blocksets
* Building the design using the toolflow, and lastly
* Reconfiguring your SKARAB board with the generated .fpg file

`casperfpga` is written in python and mainly used to communicate with CASPER Hardware and reconfigure it's firmware. Hence the medium of communication is usually done through an ipython session, as shown below:

```
user@this-pc:~/home/user$ ipython

import casperfpga
fpga = casperfpga.CasperFpga('skarab_host or roach_name')
fpga.upload_to_ram_and_program('your_file.fpg')
```


### Methods and Utilities: ###
The following methods are part of the SKARAB transport layer, and are common to both ROACH/2 and SKARAB unless otherwise specified:

#### connect(timeout=None) ####
Establish a connection to the KATCP server on the device.
- *param timeout:* How many seconds to wait after making request. Best practice to use default value.
- *return:* None

------
#### disconnect() ####
Disconnect from the device server
- *return:* None

------
#### read(device_name, size, offset=0) ####
Return size (bytes) of binary data with carriage-return and escape_sequence.
- *param device_name:* Name of memory device from which to read
- *param size:* How many bytes to read
- *param offset:* Offset at which to read, in bytes
- *return:* Binary data string

------
#### blindwrite(device_name, data, offset=0) ####
Unchecked data write, i.e. Write data to device_name and don't wait for it to return.
- *param device_name:* Name of memory device to write to
- *param size:* Byte string to be written to device_name
- *param offset:* Offset at which to write, in bytes
- *return:* None

------
#### listdev() ####
Get a list of the memory bus items in this design.
- *return:* List of Memory Devices

------
#### deprogram() ####
Deprogram the FPGA connected by this transport and reset device_information.
- *return:* None

------
#### set_igmp_version(version) ####
- *param version:* Updated IGMP Version
- *return:* None

------
#### upload_to_ram_and_program(filename, port=-1, timeout=10, wait_complete=True) ####
Upload an FPG file to RAM and then program the FPGA.
- *param filename:* Input file to be uploaded to the FPGA
- *param port:* The port to use on the rx end, -1 means a random port
- *param timeout:* How long to wait, in seconds
- *param wait_complete:* Wait for the transaction to complete
- *return:* Boolean - True/False - Success/Fail

------
#### is_connected() ####
'Pings' the SKARAB board to see if it is connected and running
by attempting to read a register.
- *return:* Boolean - True/False

------
#### is_running() ####
Is the FPGA programmed and running?
- *return:* Boolean - True/False

------
#### _reset_device_info() ####
Reset information of devices this FPGA knows about.
- *return:* None

------
#### test_connection() ####
Write-to and read-from the scratchpad to test the connection to the ROACH/2 Board.
- *return:* Boolean - Success/Fail

------
#### read_dram(size, offset=0) ####
Reads data from a ROACH's DRAM. Reads are done up to 1MB at a time. The 64MB indirect address register is automatically incremented as necessary.

It returns a string, as per the normal 'read' function. ROACH has a fixed device name for the DRAM.
- *param size:* Amount of data to be read, in bytes
- *param offset:* Offset at which to read, in bytes
- *return:* Binary data string

------
#### write_dram(data, offset=0) ####
Writes data to a ROACH's DRAM. Writes are done up to 512KiB at a time.
The 64MB indirect address register is automatically incremented as necessary.
ROACH has a fixed device name for the DRAM (dram memory) and so the user 
does not need to specify the write register.
- *param data:* Packed binary data string to write
- *param offset:* Offset at which to write, in bytes
- *return:* None

------
#### write(device_name, data, offset=0) ####
Write data, then read it to confirm a successful write.
- *param device_name:* Name of memory device to write data to
- *param data:* Packed binary data string to write
- *param offset:* Offset at which to write, in bytes
- *return:* None

------
#### read_int(device_name, word_offset=0) ####
Read an integer from a memory device. i..e Calls **3. read(device_name, size=4, offset-0)**
and uses struct library to unpack result into an integer.
- *param device_name:* Name of memory device to read from
- *param word_offset:* 32-bit word offset to read from
- *return:* **Signed* 32-bit integer

------
#### read_uint(device_name, integer, blindwrite=False, word_offset=0) ####
Writes an integer to the device specified at the offset specified. Blindwrite is optional.
- *param device_name:* Name of memory device to read from
- *param integer:* Integer value to be written
- *param blindwrite:* True for Blindwrite, default False
- *param word_offset:* 32-bit word offset to write to
- *return:* None

------
####  write_int(device_name, data, offset=0) ####
Write data, then read it to confirm a successful write.
- *param device_name:* Name of memory device to write data to
- *param data:* Packed binary data string to write
- *param offset:* Offset at which to write, in bytes
- *return:* None

------
#### _create_memory_device(device_dict, memorymap_dict) ####
Create memory devices from dictionaries of design information.
- *param device_dict:* Raw dictionary of information from tagged blocks in 
Simulink design, keyed on device name
- *param memorymap_dict:* Dictionary of info that would have been in coreinfo.tab - memory bus info
- *return:* None

------
#### _create_memory_device(device_dict, memorymap_dict) ####
Create memory devices from dictionaries of design information.
- *param device_dict:* Raw dictionary of information from tagged blocks in 
Simulink design, keyed on device name
- *param memorymap_dict:* Dictionary of info that would have been in coreinfo.tab - memory bus info
- *return:* None

------
#### _create_other_devices(device_dict) ####
Store non-memory device information in a dictionary.
- *param device_dict:* Raw dictionary of information from tagged blocks in 
Simulink design, keyed on device name
- *return:* None

------
#### device_names_by_container(container_name) ####
Return a list of devices in an input container.
- *param container_name:* Input container to be analysed
- *return:* List of devices in input *container_name*

------
#### devices_by_container(container) ####
Get devices using container type.
- *param container:* Input container to be analysed
- *return:* Devices associated with input *container*

------
#### get_system_information(filename=None, fpg_info=None) ####
Get information about the design running on the FPGA.

If filename is given, get it from the input file; otherwise query the host via KATCP
- *param filename:* Of input fpg file to be analysed
- *param fpg_info:* A tuple containing device_info and coreinfo dictionairies
- *return:* None, the information is populated in the class

------
#### estimate_fpga_clock() ####
Get the estimated clock frequency in MHz of the running FPGA.
- *return:* Clock Frequency in MHz

------
#### check_tx_raw(wait_time=0.2, checks=10) ####
Check to see whether this host is transmitting packets without error on all its GbE interfaces.
- *param wait_time:* In seconds, to wait between checks
- *param checks:* Number of times to check data
- *return:* Boolean - True/False - Success/Fail - No errors/Errors

------
#### get_version_info() ####
Get version of casperfpga library.
- *return:* casperfpga version number

------

## 3. Contributing ##

Nothing figured out just yet!

