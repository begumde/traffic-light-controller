# Traffic Light Controller

Verilog FSM for a four-way intersection (E / W / N / S). The clock input is assumed to be **1 Hz** (one tick per second).

## Files

| File | Description |
|------|-------------|
| `verilog/traffic_controller.v.txt` | Top module: `traffic_controller_1hz` |
| `verilog/tb_traffic_controller.v.txt` | Simulation testbench |

## Timing (summary)

- **Yellow (PRE/POST):** 2 s  
- **Green (East/West):** 20 s  
- **Green (North/South):** 15 s  

Direction order: E → W → N → S.

## Simulation

Rename extensions to `.v` (or add them to your tool flow) and compile with iverilog, ModelSim, Vivado, or similar, then run the testbench. The testbench maps each “second” to a short simulation interval for faster runs.

## Requirements

- A Verilog-2001-capable simulator or synthesis tool  
- (Optional) Git for version control
