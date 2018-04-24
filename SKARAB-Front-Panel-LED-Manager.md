Functionality has been added to both [the Toolflow](https://github.com/ska-sa/mlib_devel/) and `casperfpga` to manage the signals that drive the Front Panel LEDs on [SKARAB boards](https://github.com/casper-astro/casper-hardware/wiki/SKARAB). This page serves as a short introduction to how this can be managed in `casperfpga`. The following points are worth noting before continuing:
1. These additions were made as of [this mlib_devel commit](https://github.com/ska-sa/mlib_devel/commit/cb17807cb85748b691fee14719b714f2ecfe11ff) - F/W v2.7 - and [this `casperfpga` commit](https://github.com/ska-sa/casperfpga/commit/a5660b21a18b38d97e6deac40f8070561d5b9c9a)
2. Images built/compiled for SKARAB default to LED control via the BSP, and **not** the DSP design. This is (obviously) subject to change.

## What do the LEDs signify under BSP Control? ##

For your (and my) convenience, [this document](https://github.com/ska-sa/skarab_docs/blob/master/general/SKARAB_LED_Manager.pdf) describes this in some detail. I would definitely recommend giving this a read before proceeding. It outlines what each LED signifies and what controls it (albeit at a high level). That being said if all you're concerned with is function-calls, soldier on.

## Function calls ##
Of course, this control of the Front Panel LEDs is specific to the SKARAB platform, therefore the methods required to enact this control is done via the SKARAB Transport layer - [transport_skarab.py](https://github.com/ska-sa/casperfpga/blob/master/src/transport_skarab.py). Here, the reading and writing of the wishbone register, aptly named `dsp_override`, that dictates this control is packaged neatly into two functions.

### [control_front_panel_leds_read()](https://github.com/ska-sa/casperfpga/blob/master/src/transport_skarab.py#L2343) ###
This function reads the previously-mentioned wishbone register (at address 0x34) and returns 'who' is in control of the Front Panel LEDs, e.g.:
```shell
$ ipython
*
```
```python
In  [1]: import casperfpga
In  [2]: skarab = casperfpga.SkarabFpga('skarab010103')
In  [3]: skarab.transport.control_front_panel_leds_read()
Board Support Package is controlling FrontPanel LEDs...
*
```


### [control_front_panel_leds_write(dsp_override=True)](https://github.com/ska-sa/casperfpga/blob/master/src/transport_skarab.py#L2318) ###
This function writes a zero or one (0/1) to the wishbone register at address 0x34, depending on the parameter it is given. The dsp_override parameter has a default value of True, meaning a function call with no arguments (or manually dsp_override=True) will instruct the board to switch the LEDs' driving signals to those specified in the DSP Simulink Design. No need to pay too much attention to the returned Boolean, it is just there to confirm that the function call was successful:
```python
*
In  [4]: skarab.transport.control_front_panel_leds_write()
Successfully changed control of FrontPanel LEDs to DSP Design...
Out [4]: True

In  [5]: skarab.transport.control_front_panel_leds_read()
DSP Design is controlling FrontPanel LEDs...
*
```

Conversely, giving the function an argument of `False` will switch the LEDs' driving signals to those of the inherent Board Support Package (BSP):
```python
*
In  [6]: skarab.transport.control_front_panel_leds_write(dsp_override=False)
Successfully changed control of FrontPanel LEDs to Board Support Package...
Out [6]: True
*
```
