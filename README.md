# Serial System Bus

A custom **bit-serial system bus** in Verilog: 2 masters, 4 slaves, split transactions, and a UART bridge to a second board.

Full design report: [`docs/System_Bus_Final_Report.pdf`](docs/System_Bus_Final_Report.pdf)
Running it on your own FPGA: [`docs/FPGA_GUIDE.md`](docs/FPGA_GUIDE.md)

## Architecture

![System architecture](images/system_architecture.png)

| Component | Role |
|---|---|
| Master 0 | General-purpose master |
| Master 1 | Bus-bridge master: issues transactions relayed in from the other board |
| Slave 0, Slave 2 | Plain memory-mapped slaves (4K and 2K) |
| Slave 1 | Memory-mapped slave (4K) with split-transaction reads |
| Slave 3 | Bridge slave, with no storage. It relays every access to the other board over UART |

Key ideas:
- **One wire per direction.** A whole transaction is sent as one serial frame, with a start strobe.
- **Early address decode.** The slave is selected from the first bits of the frame, before the rest arrives.
- **Arbiter with park/resume.** Master 0 has priority. When a slave asks for a split, the other master gets the bus until the slave resumes.

## Packet formats

![Write-data request frame (24 bits) and read-data response frame (8 bits)](images/wdata_rdata_packet.png)

The request frame is 24 bits: a 15-bit address, a write-enable bit and 8 bits of write data. The response frame is 8 bits of read data.

## Address map

| Slave | Size | Address `[14:0]` |
|---|---|---|
| Slave 0 | 4K | `0 00 XXXX XXXX XXXX` |
| Slave 1 (split) | 4K | `0 01 XXXX XXXX XXXX` |
| Slave 2 | 2K | `0 10 0 XXX XXXX XXXX` |
| Bridge (Slave 3) | – | `1 XX XXX XXXX XXXX` (bit 14 = 1 means the other board) |

## Repository layout

```
rtl/           Verilog sources 
tb/            Testbenches
constraints/   Pin constraints (pin.xdc)
images/        Figures used in this README
docs/          Final report and FPGA guide
```

Main modules: `serial_system_bus.v` (interconnect), `arbiter.v`, `addr_decoder.v` / `addr_redirect.v`, `master.v`, `slave.v`, `slave_split.v`, `bb_slave_core.v` / `bb_master_core.v` (bridge), `uart_frame_tx.v` / `uart_frame_rx.v`.

- **`serial_bus_top`** is the full design from the report, including the bridge master.
- **`serial_2bus_top`** is a single bus with two ordinary local masters. It is used to test arbitration and split transactions.


## Team

| Name | Index |
|---|---|
| Anuradha D.M.B.P. | 220036L |
| Dharmadhasa M.A.A.K. | 220115E |
| Dineshara M.C. | 220128V |

Built for **EN4021 – Advanced Digital Systems**, University of Moratuwa.
