# 1-to-3 Packet Router (Verilog)

## 1. Project Overview

This project implements a synchronous **1-to-3 packet router** using
Verilog HDL.

The router has: - One 8-bit data input. - Three independent output
channels. - One FIFO buffer for each output channel. - A finite-state
machine (FSM) to control packet reception and transfer. - A
synchronizer/control block to select the destination FIFO. - Registers
for packet header, payload flow and parity checking.

The destination address in the packet header determines which output
FIFO receives the packet.

> This README describes the RTL currently present in this repository. It
> does not claim that the design has been synthesized on an FPGA or
> passed every possible verification scenario.

## 2. Architecture

``` text
                   data_in[7:0], pkt_valid
                            |
                            v
                    +---------------+
                    |  router_top   |
                    |  (Top module) |
                    +---------------+
                       |    |    |
             +---------+    |    +---------+
             |              |              |
             v              v              v
       +-----------+  +-----------+  +-------------+
       | router_fsm|  |router_sync|  |router_register|
       |           |  |           |  |              |
       | Packet    |  | FIFO      |  | Header/data  |
       | control   |  | selection |  | parity logic |
       +-----------+  +-----------+  +-------------+
                            |
                   write enable selection
                     /       |       \
                    v        v        v
                +------+ +------+ +------+
                |FIFO 0| |FIFO 1| |FIFO 2|
                +------+ +------+ +------+
                    |        |        |
                    v        v        v
                data_out_0 data_out_1 data_out_2
```

`router_top` instantiates the controller, synchronizer, register block
and three copies of the FIFO module.

## 3. Packet Format

The RTL uses an 8-bit header:

  Header bits   Meaning
  ------------- ------------------------------
  `[7:2]`       Payload length (6 bits)
  `[1:0]`       Destination address (2 bits)

Destination mapping:

  Address   Selected output
  --------- --------------------------------------------
  `2'b00`   FIFO 0
  `2'b01`   FIFO 1
  `2'b10`   FIFO 2
  `2'b11`   Not used as a valid destination by the FSM

After the header, the sender transmits the payload bytes and then one
parity byte.

The register logic calculates parity by XORing the header and payload
bytes. The received parity byte is compared with the calculated parity
to detect a mismatch.

## 4. Role of Every RTL File

### `router_top.v` --- Top-Level Integration

This is the top-level module of the complete router.

Responsibilities: - Receives the input packet through `data_in[7:0]` and
`pkt_valid`. - Receives independent read-enable signals for the three
output FIFOs. - Instantiates `router_fsm`. - Instantiates
`router_sync`. - Instantiates `router_register`. - Instantiates three
`router_fifo` modules. - Exposes three output data buses, three valid
signals, `error` and `busy`.

This file connects the submodules. It does not contain the detailed FIFO
storage or the complete FSM logic itself.

### `router_fsm.v` --- Finite-State Machine Controller

This module controls the packet reception sequence.

It defines eight states:

  -----------------------------------------------------------------------
  State                               Purpose
  ----------------------------------- -----------------------------------
  `DECODE_ADDRESS`                    Checks the destination address and
                                      selected FIFO status

  `LOAD_FIRST_DATA`                   Indicates that the header/first
                                      packet byte is being loaded

  `LOAD_DATA`                         Controls payload loading

  `WAIT_TILL_EMPTY`                   Waits for the selected FIFO to
                                      become available

  `FIFO_FULL_STATE`                   Handles a full selected FIFO

  `LOAD_PARITY`                       Controls parity-byte loading

  `CHECK_PARITY_ERROR`                Completes the parity-check sequence

  `LOAD_AFTER_FULL`                   Resumes packet loading after FIFO
                                      space becomes available
  -----------------------------------------------------------------------

Important control outputs:

-   `detect_add`: identifies the address-decode state.
-   `lfd_state`: identifies the first-data/header loading state.
-   `ld_state`: identifies the normal data-loading state.
-   `write_en_reg`: enables the synchronizer's FIFO write selection.
-   `full_state`: identifies the FIFO-full state.
-   `laf_state`: identifies the load-after-full state.
-   `rst_int_reg`: controls internal register reset timing.
-   `busy`: indicates that the controller is occupied with packet
    handling.

### `router_sync.v` --- FIFO Selection and Status Control

This module remembers the destination address when `detect_add` is
asserted.

Responsibilities: - Stores the two-bit destination address in
`temp_reg`. - Generates the three-bit FIFO write-enable bus. - Selects
the full flag of the addressed FIFO. - Generates `valid_out_0`,
`valid_out_1` and `valid_out_2` from the corresponding FIFO empty
flags. - Generates a soft-reset signal for each FIFO if it remains
non-empty without being read for the programmed timeout interval.

Write-enable mapping:

  Stored address   `write_en[2:0]`
  ---------------- -----------------
  `00`             `001`
  `01`             `010`
  `10`             `100`

Only one FIFO is selected for a valid destination address.

### `router_register.v` --- Packet and Parity Registers

This module handles packet-related data and parity information.

Main internal registers:

-   `header_reg`: stores the packet header.
-   `fifo_full_reg`: stores a byte used by the load-after-full path.
-   `internal_parity_reg`: accumulates XOR parity from the header and
    payload.
-   `packet_parity_reg`: stores the received parity byte.

Important outputs:

-   `data_out`: registered data sent towards the FIFO inputs.
-   `parity_done`: indicates completion of the parity sequence.
-   `low_pkt_valid`: indicates the packet-valid condition used by the
    controller.
-   `err`: indicates a parity mismatch.

### `router_fifo.v` --- FIFO Storage

This module implements the storage buffer used by each output channel.

The top module creates three instances of this module.

Key implementation details in the current RTL: - Memory declaration:
`reg [8:0] mem[0:15]`. - Storage depth: 16 entries. - Each entry is 9
bits wide. - The extra bit stores the `lfd_state` marker along with the
8-bit data byte. - Read and write pointers are 5 bits wide to support
wrap-around/full detection. - `empty` is asserted when the read and
write pointers are equal. - `full` is detected by comparing the write
pointer with the read pointer after the wrap bit is inverted. - `rd_en`
controls reading and `wr_en` controls writing. - `soft_rst` clears the
FIFO state and memory.

The FIFO also uses a counter to track the remaining packet length after
the header is read.

## 5. Role of Every Testbench File

A testbench supplies inputs to a design-under-test (DUT) and observes
its outputs in simulation. Testbench code is simulation-only; it is not
part of the synthesized hardware.

  ------------------------------------------------------------------------
  Testbench                Module tested           Main purpose
  ------------------------ ----------------------- -----------------------
  `router_top_tb.v`        `router_top`            Exercises packet
                                                   transfer through the
                                                   integrated router

  `router_fifo_tb.v`       `router_fifo`           Exercises FIFO reset,
                                                   write, read and soft
                                                   reset

  `router_fsm_tb.v`        `router_fsm`            Applies stimuli for FSM
                                                   state transitions

  `router_sync_tb.v`       `router_sync`           Exercises destination
                                                   selection, FIFO status
                                                   and soft-reset timing

  `router_register_tb.v`   `router_register`       Exercises header/data
                                                   handling and good/bad
                                                   parity sequences
  ------------------------------------------------------------------------

The testbenches use clock generation and procedural stimulus. The
top-level testbench also writes a VCD waveform file named `naveen.vcd`.

## 6. Example Packet Transmission: Destination FIFO 2

This example explains the intended packet format and routing sequence.

Assume: - Payload length = 3 bytes. - Destination address = `2'b10`,
selecting FIFO 2. - Payload bytes = `8'h12`, `8'h34`, `8'h56`.

### Step 1 --- Build the header

Header format:

``` text
[7:2]       [1:0]
Length      Destination
000011      10
```

Therefore:

``` verilog
header = 8'b00001110;  // 8'h0E
```

### Step 2 --- Calculate parity

The parity byte is the XOR of the header and all payload bytes:

``` text
Header       = 8'h0E
Payload 1    = 8'h12
Payload 2    = 8'h34
Payload 3    = 8'h56
--------------------------------
Parity       = 8'h7E
```

Calculation:

``` text
8'h0E ^ 8'h12 ^ 8'h34 ^ 8'h56 = 8'h7E
```

### Step 3 --- Transmit the packet bytes

The input sequence is:

    Order `data_in`   Meaning
  ------- ----------- ---------------------------------
        1 `8'h0E`     Header: length 3, destination 2
        2 `8'h12`     Payload byte 1
        3 `8'h34`     Payload byte 2
        4 `8'h56`     Payload byte 3
        5 `8'h7E`     Parity byte

The sender asserts `pkt_valid` for the header and payload phase, then
deasserts it when presenting the parity byte, following the control
convention used by this design.

### Step 4 --- Decode the destination

The FSM examines `data_in[1:0]` while in `DECODE_ADDRESS`.

For this packet:

``` text
data_in[1:0] = 2'b10
```

The synchronizer stores this address and selects FIFO 2:

``` text
write_en[2:0] = 3'b100
```

Thus: - FIFO 0 is not selected. - FIFO 1 is not selected. - FIFO 2 is
selected.

### Step 5 --- Store packet bytes

The FSM and register block coordinate the transfer of the header and
payload bytes to the FIFO input.

The selected FIFO receives the bytes through its `wr_en` input. The
other two FIFOs do not receive a write enable for this packet.

The FIFO stores the 9-bit entry `{lfd_state, data_in}`. The marker bit
identifies the first/header byte for the FIFO's packet-length handling.

### Step 6 --- Read from FIFO 2

When the receiver asserts `read_en_2`, FIFO 2 presents its stored data
on `data_out_2`.

The expected logical packet content is:

``` text
data_out_2:
0E -> 12 -> 34 -> 56 -> 7E
```

The output valid signal is derived from the FIFO empty flag:

``` verilog
valid_out_2 = ~fifo_empty_2;
```

The receiver should read while the FIFO is non-empty and follow the
design's read-enable timing.

> This is a logical walkthrough of the intended packet route. The
> current top-level testbench uses a 14-byte packet and drives the
> complemented parity value (`~parity`), so it is not the exact 3-byte
> example above. Also, the current testbench does not contain a complete
> self-checking comparison against the expected output sequence.

## 7. Simulation Using QuestaSim

Open QuestaSim in the project directory.

Compile the RTL files:

``` tcl
vlib work

vlog router_fifo.v
vlog router_sync.v
vlog router_register.v
vlog router_fsm.v
vlog router_top.v
```

Compile the top-level testbench:

``` tcl
vlog router_top_tb.v
```

Run the integrated simulation:

``` tcl
vsim -voptargs=+acc work.router_top_tb
add wave -r /*
run -all
```

To test an individual block, compile its testbench and select it as the
simulation top. For example:

``` tcl
vlog router_fifo_tb.v
vsim -voptargs=+acc work.router_fifo_tb
add wave -r /*
run -all
```

For the other blocks, use: - `work.router_fsm_tb` -
`work.router_sync_tb` - `work.router_register_tb`

If Questa reports compilation errors, resolve those before interpreting
the waveform. The commands above are a starting point; they do not imply
that the current source has already passed a clean compile in every
simulator version.

## 8. Signals Worth Observing in the Waveform

For a top-level packet transfer, inspect:

  Signal               What to check
  -------------------- ----------------------------------
  `clock`              Clock edges
  `resetn`             Active-low reset
  `data_in`            Header, payload and parity bytes
  `pkt_valid`          Packet-valid timing
  `busy`               Controller activity
  `detect_add`         Address decode
  `write_en`           Selected FIFO write enable
  `fifo_empty_0/1/2`   FIFO occupancy status
  `read_en_0/1/2`      Output read requests
  `data_out_0/1/2`     Data from each output FIFO
  `valid_out_0/1/2`    Output FIFO non-empty indication
  `error`              Parity error indication

## 9. Repository Structure

``` text
Router_1_to_3/
|
|-- router_top.v
|-- router_fsm.v
|-- router_sync.v
|-- router_register.v
|-- router_fifo.v
|
|-- router_top_tb.v
|-- router_fsm_tb.v
|-- router_sync_tb.v
|-- router_register_tb.v
|-- router_fifo_tb.v
|
|-- README.md
|
|-- simulation/       # Existing simulator/project output files
```

Generated simulator databases and waveform files are not required to
understand or compile the RTL. For a clean Git repository, consider
keeping source files, testbenches, useful waveforms and documentation,
while excluding temporary simulator databases and build outputs.

## 10. Design Limitations and Checks Before Release

A few points in the current source should be reviewed before describing
the project as fully verified:

1.  **Top-level signal declarations and connections:** Several internal
    nets used in `router_top.v` are not explicitly declared. Add
    explicit `wire` declarations and check that each output has one
    intended driver.
2.  **`low_pkt_valid` connection:** Both `router_fsm` and
    `router_register` expose a signal with this name. In `router_top.v`,
    the same net appears connected to both module outputs. Review this
    connection to avoid multiple drivers.
3.  **Parity test:** The top-level testbench drives `~parity`, which
    deliberately differs from the XOR parity value. Decide whether the
    test is intended to test an error case, and add separate good-parity
    and bad-parity checks.
4.  **Self-checking verification:** Add comparisons that check the exact
    expected output bytes and the expected `error` result. A waveform
    alone is not an automated pass/fail check.
5.  **FIFO boundary conditions:** Verify full, empty, simultaneous
    read/write, pointer wrap-around and reset behavior.
6.  **Soft-reset behavior:** Confirm that the timeout counter and soft
    reset behave as intended for all three FIFOs.
7.  **Invalid destination:** Define and verify the behavior for
    destination address `2'b11`.

These are review observations from the uploaded RTL, not proof that
every simulation fails. Resolve and re-run the relevant tests before
publishing performance or verification claims.

## 11. Skills Demonstrated

-   Verilog RTL design.
-   Finite-state machine design.
-   FIFO architecture and pointer management.
-   Packet header decoding and routing.
-   Register-based datapath design.
-   XOR parity generation and checking.
-   Modular RTL integration.
-   Testbench-based functional simulation.
-   Waveform-based debugging with QuestaSim.

## 12. Project Summary

The 1-to-3 router demonstrates how a packet-based digital system can
receive data through a shared input, decode a destination field, buffer
the packet in a selected FIFO and provide independent output read
interfaces.

The design is divided into reusable RTL modules, making it useful for
learning digital design, FSM control, FIFO implementation,
datapath/control integration and simulation-based verification.
