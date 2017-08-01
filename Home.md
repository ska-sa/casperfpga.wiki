# Welcome to the casperfpga wiki!

Un/Fortunately the wiki is currently **under construction**, but will hopefully be in an *increasingly viewable state* over the coming weeks.

## Until then ##
The following methods are part of the SKARAB transport layer, and are common to both ROACH/2 and SKARAB unless otherwise specified:

### 1. connect(timeout=None) ###
Establish a connection to the KATCP server on the device.
- *param timeout:* How many seconds to wait after making request. Best practice to use default value.
- *return:* None

------
### 2. disconnect() ###
Disconnect from the device server
- *return:* None

------
### 3. read(device_name, size, offset=0) ###
Return size (bytes) of binary data with carriage-return and escape_sequence.
- *param device_name:* Name of memory device from which to read
- *param size:* How many bytes to read
- *param offset:* Offset at which to read, in bytes
- *return:* Binary data string

------
### 4. blindwrite(device_name, data, offset=0) ###
Unchecked data write, i.e. Write data to device_name and don't wait for it to return.
- *param device_name:* Name of memory device to write to
- *param size:* Byte string to be written to device_name
- *param offset:* Offset at which to write, in bytes
- *return:* None

------
### 5. listdev() ###
Get a list of the memory bus items in this design.
- *return:* List of Memory Devices

------
### 6. deprogram() ###
Deprogram the FPGA connected by this transport and reset device_information.
- *return:* None

------
### 7. set_igmp_version(version) ###
- *param version:* Updated IGMP Version
- *return:* None

------
### 8. upload_to_ram_and_program(filename, port=-1, timeout=10, wait_complete=True) ###
Upload an FPG file to RAM and then program the FPGA.
- *param filename:* Input file to be uploaded to the FPGA
- *param port:* The port to use on the rx end, -1 means a random port
- *param timeout:* How long to wait, in seconds
- *param wait_complete:* Wait for the transaction to complete
- *return:* Boolean - True/False - Success/Fail

------
### 9. is_connected() ###
'Pings' the SKARAB board to see if it is connected and running
by attempting to read a register.
- *return:* Boolean - True/False

------
### 10. is_running() ###
Is the FPGA programmed and running?
- *return:* Boolean - True/False

------
### 11. _reset_device_info() ###
Reset information of devices this FPGA knows about.
- *return:* None

------
### 12. test_connection() ###
Write-to and read-from the scratchpad to test the connection to the ROACH/2 Board.
- *return:* Boolean - Success/Fail

------
### 13. read_dram(size, offset=0) ###
Reads data from a ROACH's DRAM. Reads are done up to 1MB at a time. The 64MB indirect address register is automatically incremented as necessary.

It returns a string, as per the normal 'read' function. ROACH has a fixed device name for the DRAM.
- *param size:* Amount of data to be read, in bytes
- *param offset:* Offset at which to read, in bytes
- *return:* Binary data string

------
### 14. write_dram(data, offset=0) ###
Writes data to a ROACH's DRAM. Writes are done up to 512KiB at a time.
The 64MB indirect address register is automatically incremented as necessary.
ROACH has a fixed device name for the DRAM (dram memory) and so the user 
does not need to specify the write register.
- *param data:* Packed binary data string to write
- *param offset:* Offset at which to write, in bytes
- *return:* None

------
### 15. write(device_name, data, offset=0) ###
Write data, then read it to confirm a successful write.
- *param device_name:* Name of memory device to write data to
- *param data:* Packed binary data string to write
- *param offset:* Offset at which to write, in bytes
- *return:* None

------
### 16. read_int(device_name, word_offset=0) ###
Read an integer from a memory device. i..e Calls **3. read(device_name, size=4, offset-0)**
and uses struct library to unpack result into an integer.
- *param device_name:* Name of memory device to read from
- *param word_offset:* 32-bit word offset to read from
- *return:* **Signed* 32-bit integer

------
### 17. read_uint(device_name, integer, blindwrite=False, word_offset=0) ###
Writes an integer to the device specified at the offset specified. Blindwrite is optional.
- *param device_name:* Name of memory device to read from
- *param integer:* Integer value to be written
- *param blindwrite:* True for Blindwrite, default False
- *param word_offset:* 32-bit word offset to write to
- *return:* None

------
### 18. write_int(device_name, data, offset=0) ###
Write data, then read it to confirm a successful write.
- *param device_name:* Name of memory device to write data to
- *param data:* Packed binary data string to write
- *param offset:* Offset at which to write, in bytes
- *return:* None

------
### 19. _create_memory_device(device_dict, memorymap_dict) ###
Create memory devices from dictionaries of design information.
- *param device_dict:* Raw dictionary of information from tagged blocks in 
Simulink design, keyed on device name
- *param memorymap_dict:* Dictionary of info that would have been in coreinfo.tab - memory bus info
- *return:* None

------
### 20. _create_memory_device(device_dict, memorymap_dict) ###
Create memory devices from dictionaries of design information.
- *param device_dict:* Raw dictionary of information from tagged blocks in 
Simulink design, keyed on device name
- *param memorymap_dict:* Dictionary of info that would have been in coreinfo.tab - memory bus info
- *return:* None

------
### 21. _create_other_devices(device_dict) ###
Store non-memory device information in a dictionary.
- *param device_dict:* Raw dictionary of information from tagged blocks in 
Simulink design, keyed on device name
- *return:* None

------
### 22. device_names_by_container(container_name) ###
Return a list of devices in an input container.
- *param container_name:* Input container to be analysed
- *return:* List of devices in input *container_name*

------
### 23. devices_by_container(container) ###
Get devices using container type.
- *param container:* Input container to be analysed
- *return:* Devices associated with input *container*

------
### 24. get_system_information(filename=None, fpg_info=None) ###
Get information about the design running on the FPGA.

If filename is given, get it from the input file; otherwise query the host via KATCP
- *param filename:* Of input fpg file to be analysed
- *param fpg_info:* A tuple containing device_info and coreinfo dictionairies
- *return:* None, the information is populated in the class

------
### 25. estimate_fpga_clock() ###
Get the estimated clock frequency in MHz of the running FPGA.
- *return:* Clock Frequency in MHz

------
### 26. check_tx_raw(wait_time=0.2, checks=10) ###
Check to see whether this host is transmitting packets without error on all its GbE interfaces.
- *param wait_time:* In seconds, to wait between checks
- *param checks:* Number of times to check data
- *return:* Boolean - True/False - Success/Fail - No errors/Errors

------
### 29. get_version_info() ###
Get version of casperfpga library.
- *return:* casperfpga version number

------
