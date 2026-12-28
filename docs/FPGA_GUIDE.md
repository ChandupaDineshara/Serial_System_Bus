# Running the Serial System Bus on your FPGA

The design is plain Verilog with no vendor IP, so it works on any FPGA with enough logic and a clock. We built it in Vivado for a Xilinx Zynq-7010 (XC7Z010) with a 125 MHz clock. The design is small, using about 540 LUTs and 1,060 flip-flops, so almost any FPGA will fit it.

## 1. Create a project

1. Create a new RTL project for your device in Vivado, Quartus or another tool.
2. Add every file in `rtl/` as a design source.
3. Set the top module:
   - `serial_bus_top` for the full design, including the bridge master.
   - `serial_2bus_top` for a single bus with two local masters. This is the easiest one to try on one board.

## 2. Set the clock

The UART bridge derives its baud rate from two parameters:

```
CLK_FREQ_HZ = 125000000   // your board clock in Hz
BAUD_RATE   = 2000000     // bridge link speed
```

These are in `bb_slave_core.v` and `bb_master_core.v`. The UART primitives in `uart_frame_tx.v` and `uart_frame_rx.v` have their own defaults. If your board clock is not 125 MHz, change `CLK_FREQ_HZ` in those files. You can lower `BAUD_RATE` if your wiring is long or noisy.

## 3. Assign pins

`constraints/pin.xdc` is for our board and **will not match yours**. Write your own constraints for these top-level ports:

| Port | Direction | Suggested connection |
|---|---|---|
| `clk` | in | Board clock |
| `rst` | in | Push button (**active high**; the design inverts it internally) |
| `m0_pkt_sel_i[3:0]` | in | 4 switches: which entry of Master 0's transaction table to send |
| `pkt_valid_i` (or `m0_pkt_valid_i`, `m1_pkt_sel_i`, `m1_pkt_valid_i` in `serial_2bus_top`) | in | Switch or button: the selection is valid |
| `led_o[3:0]` | out | 4 LEDs |
| `sc_uart_tx_o` / `sc_uart_rx_i` | out / in | Header pins for the bridge slave's UART |
| `mc_uart_tx_o` / `mc_uart_rx_i` | out / in | Header pins for the bridge master's UART (`serial_bus_top` only) |

Use the 3.3 V I/O standard (`LVCMOS33`) unless your board says otherwise.

## 4. Build and program

Run synthesis, implementation and bitstream generation, then program the board.

## 5. Try it

1. Release reset.
2. Pick a transaction number on `m0_pkt_sel_i`, then assert the valid input.
3. Master 0 sends that entry from its built-in transaction table (see `master.v`) over the bus.
4. `led_o` shows the last frame seen on the slave side of the bus:
   - `led_o[3]` is 1 for a write and 0 for a read.
   - `led_o[2:0]` is the low three data bits. For a write they show the write data immediately. For a read they show the read data once the response returns.

In `serial_2bus_top`, Master 1 has its own selector (`m1_pkt_sel_i`, `m1_pkt_valid_i`). Drive both masters together to watch arbitration and split transactions.

## 6. Two-board bridge test (optional)

To test the bridge you need two boards, each running `serial_bus_top`. Cross-connect the UART pins:

| Board A | Board B |
|---|---|
| `mc_uart_tx_o` | `sc_uart_rx_i` |
| `mc_uart_rx_i` | `sc_uart_tx_o` |
| `sc_uart_tx_o` | `mc_uart_rx_i` |
| `sc_uart_rx_i` | `mc_uart_tx_o` |

Connect it the same way in both directions, and join the two boards' grounds. A transaction with address bit 14 set on one board is then carried out on the other board's slaves.

## Troubleshooting

- **Nothing happens.** Check that reset is active high on your pin and that it is released.
- **Bridge reads hang.** The far board is not connected or not running. A read waits for the reply byte.
- **Garbled bridge data.** The clock or baud parameters do not match your board, or the grounds are not shared.
