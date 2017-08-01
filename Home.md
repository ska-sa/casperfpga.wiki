# Welcome to the casperfpga wiki!

Un/Fortunately the wiki is currently **under construction**, but will hopefully be in an *increasingly viewable state* over the coming weeks.

## Until then ##
The following methods are part of the SKARAB transport layer, and are common to both ROACH/2 and SKARAB unless otherwise specified:

### 1. connect(timeout=None) ###
Establish a connection to the KATCP server on the device.
- *:param* timeout: How many seconds to wait after making request. Best practice to use default value.
- *:return:* None

------
### 2. disconnect() ###
Disconnect from the device server
- *:return:* None

------
### 3. read(device_name, size, offset=0) ###
Return size (bytes) of binary data with carriage-return and escape_sequence.
- *:param device_name:* Name of memory device from which to read
- *:param size:* How many bytes to read
- *:param offset:* Offset at which to read, in bytes
- *:return:* Binary data string

------
### 4. blindwrite(device_name, data, offset=0) ###
Unchecked data write, i.e. Write data to device_name and don't wait for it to return.
- *:param device_name:* Name of memory device to write to
- *:param size:* Byte string to be written to device_name
- *:param offset:* Offset at which to write, in bytes
- *:return:* None

------
### 5. listdev() ###
Get a list of the memory bus items in this design.
- *:return:* List of Memory Devices

------
### 6. deprogram() ###
Deprogram the FPGA connected by this transport and reset device_information.
- *:return:* None

------
### 7. set_igmp_version(version) ###
- *:param version:* Updated IGMP Version
- *:return:* None

------
### 8. upload_to_ram_and_program(filename, port=-1, timeout=10, wait_complete=True) ###
Upload an FPG file to RAM and then program the FPGA.
- *:param filename:* Input file to be uploaded to the FPGA
- *:param port:* The port to use on the rx end, -1 means a random port
- *:param timeout:* How long to wait, in seconds
- *:param wait_complete:* Wait for the transaction to complete
- *:return:* Boolean - True/False - Success/Fail

------
### 9. is_connected() ###
'Pings' the SKARAB board to see if it is connected and running
by attempting to read a register.
- *:return:* Boolean - True/False

------
### 10. is_running() ###
Is the FPGA programmed and running?
- *:return:* Boolean - True/False

------
### 11. _reset_device_info() ###
Reset information of devices this FPGA knows about.
- *:return:* None

------
### 12. test_connection() ###
Write-to and read-from the scratchpad to test the connection to the ROACH/2 Board.
- *:return:* Boolean - Success/Fail

------
### 13. read_dram(size, offset=0) ###
Reads data from a ROACH's DRAM. Reads are done up to 1MB at a time. The 64MB indirect address register is automatically incremented as necessary.

It returns a string, as per the normal 'read' function. ROACH has a fixed device name for the DRAM.
- *:param size:* Amount of data to be read, in bytes
- *:param offset:* Offset at which to read, in bytes
- *:return:* Binary data string

------
### 14. write_dram(device_name, data, offset=0) ###
Write data, then read it to confirm a successful write.
- *:param device_name:* Name of memory device to write data to
- *:param size:* Packed binary data string to write
- *:param offset:* Offset at which to write, in bytes
- *:return:* None

------
