[README_1.md](https://github.com/user-attachments/files/36705768/README_1.md)
# 2D Fluid Simulation Accelerated on FPGA (PYNQ-Z2)

Port of Jos Stam's fluid solver (*Real-Time Fluid Dynamics for Games*) from Python to a hardware accelerator on the **PYNQ-Z2** board (Zynq-7000 SoC, `xc7z020clg400-1`).

```
Python (NumPy) → synthesizable C++ → Vitis HLS → IP → Vivado → bitstream → PYNQ (Jupyter)
```

| | |
|---|---|
| **Authors** | `<First name Last name>`, `<First name Last name>` |
| **Course** | *Embedded Systems*, UMONS |
| **Date** | December 2026 |
| **Demo video** | [Watch the full workflow](<VIDEO_LINK>) (11 min, English subtitles) |


---

## Table of contents

1. [What the project does](#1-what-the-project-does)
2. [Quick start on the PYNQ-Z2](#2-quick-start-on-the-pynq-z2)
3. [Why each stage is useful](#3-why-each-stage-is-useful)
4. [System architecture](#4-system-architecture)
5. [Repository structure](#5-repository-structure)
6. [Requirements](#6-requirements)
7. [Rebuilding the project from scratch](#7-rebuilding-the-project-from-scratch)
8. [Results](#8-results)
9. [Known limitations](#9-known-limitations)
10. [Optimization roadmap](#10-optimization-roadmap)
11. [References](#11-references)

---

## 1. What the project does

**Goal.** Simulating a fluid (smoke, for example) needs a lot of computation for every image. This project moves that computation from the processor, where it runs in Python, to a circuit built for it on the FPGA. The processor only starts the circuit and displays the images. We then compare the two versions: image and computation time.

**How the simulation works**

- The fluid is simulated on a grid of **100 × 100 cells**, plus one boundary cell on each side, so every array is **102 × 102**.
- At each frame, five sources inject density (200) and velocity (50) on a circle of radius N/4. In the Python reference, the sources rotate slowly: their angle increases by `frame × DT × 0.1` radian.
- One frame runs the standard Stam steps:
  - `vel_step`: `add_source`, `diffuse` (20 iterations), `project` (50 iterations), `advect`, `project`;
  - `dens_step`: `add_source`, `diffuse`, `advect`.
- Parameters: `N = 100`, `DT = 0.1`, `DIFF = 0.0`, `VISC = 0.0001`.
- On the FPGA, numbers are fixed-point `ap_fixed<32,16>` (16 integer bits, 16 fractional bits). The density is multiplied by 16 and sent as a 32-bit integer.

> **Grid size.** The project statement gives `N = 50` (52 × 52) as its example. This project uses `N = 100` (102 × 102) in the Python reference, the C++ code and the PYNQ notebook.

---

## 2. Quick start on the PYNQ-Z2

This runs the accelerator with the bitstream already provided. Vitis and Vivado are not needed.

1. Power the board and open its Jupyter page in a browser.
2. Create a folder and upload these three files into it:
   - `pynq/overlay/tuto_fluid.bit`
   - `pynq/overlay/tuto_fluid.hwh`
   - `pynq/fluidsimulation_hard.ipynb`
3. Open `fluidsimulation_hard.ipynb` and check two lines:
   - cell 1: `Overlay("tuto_fluid.bit")`, the same name as the uploaded file;
   - cell 3: the submitted notebook has `FRAME_REGISTER = 0x10`, as in the video. It runs, but the sources do not rotate. Use `0x18` to send the frame number to the right register (see [section 9](#9-known-limitations)).
4. Run the cells in order.

| Cell | What it does | What you should see |
|---|---|---|
| 1 | Loads the overlay | `IP blocks : ['fluidsimulation_comp_0', 'axi_dma_0', 'processing_system7_0']` |
| 2 | Gets the IP and the DMA receive channel | no output |
| 3 | Allocates the buffer, defines `process_fpga()` | no output |
| 4 | Computes one test frame | `(102, 102)`, `int32`, `0 188`, `non zero = 11`, and an image with five small sources |
| 5 | Runs 200 frames | an animation; the title shows the time of each frame |

To restart from an empty fluid, run cell 1 again: it reloads the bitstream and resets the grids stored in the IP. Then run cells 2 and 3 again before computing frames.

---

## 3. Why each stage is useful

| Stage | Why we need it |
|---|---|
| **Python reference** | Shows what the simulation should look like, and gives a result and a time to compare with. |
| **C++ port** | Vitis HLS synthesizes C/C++, not Python. Fixed array sizes and fixed-point numbers map to hardware. |
| **C simulation** | Checks that the C++ code runs and sends complete frames before any hardware is generated. |
| **C synthesis and packaging** | Turns the C++ function into RTL, then into an IP block that Vivado can import. |
| **Vivado block design** | Connects the IP to the processor, the DMA and the DDR memory. |
| **AXI DMA** | Writes each frame to DDR without the processor copying it word by word. |
| **Bitstream and `.hwh`** | The `.bit` configures the FPGA. The `.hwh` tells PYNQ which blocks exist and at which addresses. |
| **PYNQ notebook** | Controls the accelerator and displays the frames from Python, without writing a Linux driver. |

---

## 4. System architecture

![Vivado block design](vivado/block_design.png)

### PS / PL split

| Part | Role |
|---|---|
| **PS** (ARM Cortex-A9, PYNQ Linux) | Runs Jupyter, loads the overlay, configures the DMA, writes the IP registers, displays the frames. |
| **PL** (programmable logic) | `fluidsimulation_comp_0` (IP generated by Vitis HLS) stores the grids and computes one frame per call. `axi_dma_0` writes the output stream to DDR. |

### Data paths

| Path | Protocol | Details |
|---|---|---|
| PS → IP | AXI4-Lite | Control and `frame` registers, through `ps7_0_axi_periph` on `M_AXI_GP0`. |
| PS → DMA | AXI4-Lite | DMA registers, through the same interconnect. |
| IP → DMA | AXI4-Stream | `output_stream` → `S_AXIS_S2MM`: 102 × 102 32-bit words per frame. `TLAST` marks the last word. |
| DMA → DDR | AXI4 | `M_AXI_S2MM` → `axi_interconnect_0` → `S_AXI_HP0` port of the PS. |

### Main settings

- Vivado project on the `pynq-z2` board, part `xc7z020clg400-1`, tools version 2023.2.
- One clock, `FCLK_CLK0`, at 100 MHz.
- DMA in simple mode: Scatter Gather **off**, read channel **off**, write channel **on**, buffer length register on **26 bits**.
- The IP and DMA interrupts are not connected. The notebook waits for the end of the transfer with `dma_recv.wait()`.

> **Why 26 bits?** One frame is 102 × 102 × 4 = **41,616 bytes**. With the default 14-bit register, one DMA transfer is limited to 16,383 bytes, so a frame would not fit.

### Address map and registers

| Block | Base address |
|---|---|
| `fluidsimulation_comp_0` (`s_axi_control`) | `0x4000_0000` |
| `axi_dma_0` (`S_AXI_LITE`) | `0x41E0_0000` |

| IP offset | Register | Access |
|---|---|---|
| `0x00` | `CTRL` (bit 0 = ap_start, bit 1 = ap_done, bit 2 = ap_idle) | read / write |
| `0x04` | `GIER` | read / write |
| `0x08` | `IP_IER` | read / write |
| `0x0C` | `IP_ISR` | read / write |
| `0x10` | `ap_return` | **read only** |
| `0x18` | `frame` | **write only** |

### One frame, step by step

1. The PS starts the DMA receive channel on a buffer of 102 × 102 `int32`.
2. The PS writes the frame number, then `0x01` to `CTRL` (ap_start).
3. The IP computes the frame and sends density × 16 on the stream.
4. The DMA writes the stream to DDR. The PS waits for the end of the transfer, copies the buffer and displays it.

The notebook displays the **raw integers**, so its colour bar shows density × 16. Divide by 16 to get the density back.

The IP keeps its grids between two calls. This is what makes the fluid evolve from one frame to the next.

---

## 5. Repository structure

```
.
├── README.md
├── software/
│   └── fluidsimulation_soft.ipynb    # Python reference (NumPy, float64)
├── hls/
│   ├── src/
│   │   ├── fluidsimulation.h         # parameters, fixed-point type, stream packet
│   │   └── fluidsimulation.cpp       # solver and top function
│   └── tb/
│       └── fluidsimulation_test.cpp  # C testbench
├── vivado/
│   ├── block_design.png              # block design screenshot
│   └── fluid_wrapper_impl.tcl        # implementation run script generated by Vivado
├── pynq/
│   ├── fluidsimulation_hard.ipynb    # accelerator control
│   └── overlay/
│       ├── tuto_fluid.bit            # bitstream
│       └── tuto_fluid.hwh            # hardware description read by PYNQ
└── results/
    ├── soft.png                      # frame 200, Python version
    ├── hard.png                      # frame 200, FPGA version
    └── debut_hard.png                # first FPGA frame
```

The top function is `fluidsimulation_compute()`. The other functions in `fluidsimulation.cpp` are `swap`, `set_bnd`, `add_source`, `diffuse`, `advect`, `project`, `vel_step` and `dens_step`.

---

## 6. Requirements

**Hardware**

- PYNQ-Z2 board with an SD card holding a PYNQ image. Our notebooks ran with Python 3.10.4.
- Network connection between the PC and the board, to reach Jupyter.

**Software on the PC (only to rebuild the project)**

- AMD Vitis Unified IDE / Vitis HLS **2023.2**
- AMD Vivado **2023.2**, with the PYNQ-Z2 board files installed

---

## 7. Rebuilding the project from scratch

The demo video shows these steps in the same order, with one exception: the `S_AXI_HP0` port (step 6).

### Step 1. Software reference

1. Upload `software/fluidsimulation_soft.ipynb` to the board, or open it on a PC with NumPy and Matplotlib.
2. Run the two cells. The second one computes and displays 200 frames.
3. Check: the image is 102 × 102 and the five sources rotate around the centre.

### Step 2. Vitis HLS component

1. In Vitis 2023.2, open a workspace and create an empty HLS component.
2. Select the part **`xc7z020clg400-1`**. Keep the default clock (10 ns, 100 MHz).
3. In the configuration file, add the synthesis sources `fluidsimulation.cpp` and `fluidsimulation.h`.
4. Choose the top function `fluidsimulation_compute`.
5. Add the testbench `fluidsimulation_test.cpp`.

> Do not pick `xc7z010clg400-1`, which is close to it in the list. It has the same package but is a smaller chip.

### Step 3. C simulation

Run **C Simulation**. Expected console output:

- `Frame 0` to `Frame 99`, each followed by `Return value = 0`;
- `Saved fluidsimulation_output.pgm`, then `CSIM finished successfully`;
- `CSim done with 0 errors`.

It took about 17 minutes on our PC.

> The testbench does not compare the result with the Python version. A successful C simulation proves that the code runs and that the stream is complete, not that the values are correct.

### Step 4. C synthesis and IP packaging

1. Run **C Synthesis**. In the report, check the estimated clock period, the latency and the resources.
2. Run **Package** to export the design as a Vivado IP.
3. Note the output folder `<component>/hls/impl/ip`. This is the IP repository for Vivado.

C/RTL co-simulation is optional and was not run in the video. With 100 frames it would be slow: reduce `frames` in the testbench first.

### Step 5. Vivado project

1. Create an RTL project named `tuto_fluid` and select the **PYNQ-Z2** board.
2. Create a block design, also named `tuto_fluid`.
3. In *Settings → IP → Repository*, add the folder from step 4.

### Step 6. Block design

1. Add `ZYNQ7 Processing System` and run **Block Automation**.
2. **Then** open the Zynq settings and enable *PS-PL Configuration → HP Slave AXI Interface → S AXI HP0*.
3. Add `Fluidsimulation_compute` (our IP) and `AXI Direct Memory Access`.
4. Configure the DMA:
   - uncheck *Enable Scatter Gather Engine*;
   - set *Width of Buffer Length Register* to **26**;
   - uncheck *Enable Read Channel* and keep *Enable Write Channel*.
5. Run **Connection Automation** for the two AXI4-Lite ports (`S_AXI_LITE` and `s_axi_control`).
6. Connect the IP `output_stream` to the DMA `S_AXIS_S2MM`.
7. Add an `AXI Interconnect` with one slave and one master interface. Connect the DMA `M_AXI_S2MM` to its `S00_AXI`.
8. Run **Connection Automation** again for the clocks and for `S_AXI_HP0`.
9. Run **Validate Design**. It must report no errors or critical warnings.

> Enable `S_AXI_HP0` *after* Block Automation. The board preset overwrites the current Zynq settings, so a port enabled before is lost. In the video, it had to be enabled twice.

### Step 7. Bitstream

1. Create the HDL wrapper, then generate the output products.
2. Click **Generate Bitstream**. Synthesis took about 14 minutes and implementation about 16 minutes on our PC.
3. In *Design Runs*, check that **WNS ≥ 0** and **WHS ≥ 0**.
4. Collect the two files and give them the same base name:
   - `tuto_fluid.runs/impl_1/tuto_fluid_wrapper.bit` → rename to `tuto_fluid.bit`;
   - `tuto_fluid.hwh` (search for `.hwh` in the project folder).

### Step 8. Run on the board

Follow the [quick start](#2-quick-start-on-the-pynq-z2).

---

## 8. Results

### What works

- The full chain runs: the overlay loads, the DMA receives 102 × 102 words per frame, and the notebook displays 200 frames.
- First FPGA frame: 11 non-zero cells, maximum raw value 188.

| Python, frame 200 | FPGA, frame 200 |
|---|---|
| ![Python result](results/soft.png) | ![FPGA result](results/hard.png) |

![First FPGA frame](results/debut_hard.png)

The two images are **different**: on the FPGA, the sources stayed at their starting positions because of limitation 1 below. The fluid still evolves from one frame to the next.

### Computation time

| Version | Time for frame 200 | Source |
|---|---|---|
| Python (NumPy, float64) | 0.927 s | figure title, `fluidsimulation_soft.ipynb` |
| FPGA (100 MHz) | 0.636 s | figure title, `fluidsimulation_hard.ipynb` |

The FPGA version is about **1.5 times faster** (0.927 / 0.636 ≈ 1.46).

- Both notebooks ran on the Jupyter server of the PYNQ-Z2, as the video shows. The Python time is therefore the time on the board's ARM processor, not on a PC.
- The FPGA time includes the computation, the DMA transfer and the buffer copy in Python.
- These are single measurements with `time.time()`, not averages. The FPGA times visible in the video are very stable (0.6357 to 0.6359 s).
- The two versions do not compute exactly the same thing (see section 9), so this is an order of magnitude and not a strict benchmark.

### Timing and resources after implementation

Read in the Vivado *Design Runs* table shown in the video. The capacity is that of the `xc7z020`.

| Metric | Value | Capacity | Use |
|---|---|---|---|
| WNS (setup slack) | +0.264 ns | must be ≥ 0 | met |
| WHS (hold slack) | +0.023 ns | must be ≥ 0 | met |
| LUT | 29,039 | 53,200 | 55 % |
| FF | about 24,700 | 106,400 | 23 % |
| BRAM (36 Kb blocks) | 129 | 140 | **92 %** |
| DSP | 137 | 220 | 62 % |
| Estimated power | 2.468 W | | |

These numbers cover the whole design (IP, DMA and interconnects). The FF value is cut off on screen, so it is approximate. The HLS latency report was not archived, so the number of cycles per frame is not given here.

### Compared with the project statement

| Requirement | Status |
|---|---|
| Working 2D simulation in software, several frames | Done |
| Algorithm synthesizable with Vitis HLS, checked by C simulation | Done |
| IP generated from `fluidsimulation_compute()` and used in a block design | Done |
| AXI4-Lite control, AXI4-Stream output, AXI DMA to DDR | Done |
| Control from Python with PYNQ, frames displayed | Done |
| Result visually consistent with the software version | **Partial**: the sources do not rotate on the FPGA (limitation 1) |

---

## 9. Known limitations

### Known bugs in the submitted version

These bugs are not corrected in the submitted files. The proposed fixes were not tested on the board.

| # | Problem | Effect | Proposed fix |
|---|---|---|---|
| 1 | The notebook writes the frame number to `0x10`, which is `ap_return` (read only). The `frame` register is at `0x18`. | The IP always computes with `frame = 0`, so the sources do not rotate. | `FRAME_REGISTER = 0x18` in cell 3 of the notebook. The bitstream does not change. |
| 2 | In the video, the HLS component targets `xc7z010clg400-1` instead of `xc7z020clg400-1`. | HLS checks the resources against the wrong chip. The Vivado project uses the right part, so the bitstream is valid for the board. | Select `xc7z020clg400-1`, then synthesize, package and rebuild. |
| 3 | The notebook calls frame 0 once in cell 4, before the loop of cell 5. | The loop starts at the second simulation step. | Reload the overlay before the loop. |
| 4 | The testbench image uses `(pixel + 255) / 2`, limited to 255. | The PGM image saturates and its background is grey. | Scale the image with the real minimum and maximum. |

### Design limitations

| # | Limitation | Effect | Possible improvement |
|---|---|---|---|
| 5 | Python updates the whole grid at once (**Jacobi**). The C++ updates cell by cell in place (**Gauss-Seidel**). | With a fixed number of iterations, the results differ even without fixed-point. | Use the same method in both versions. |
| 6 | The testbench stops with an error if the stream is incomplete, but it does not compare values with a reference. | The C simulation does not prove that the computation is correct. | Compare each frame with exported Python data (maximum and mean error). |
| 7 | Fixed-point numbers wrap around on overflow and lose precision in `project()`. | No visible problem in our runs, but the error was not measured. | Measure the error against a floating-point version. |
| 8 | `fluid_wrapper_impl.tcl` only contains the implementation run, with absolute Windows paths. | It cannot recreate the block design. | Export it with *File → Export → Export Block Design*. |

---

## 10. Optimization roadmap

The current IP is a baseline: most loops have pipelining and unrolling disabled in the source code. Ideas to try **one at a time**, measuring latency and resources each time:

- **Free some BRAM first.** The design already uses 92 % of it. Reusing `u_prev` and `v_prev` instead of the separate `p` and `div_` arrays, as the Python version does, saves two 102 × 102 arrays.
- **Pipeline the inner loops** (`#pragma HLS PIPELINE II=1`). With Gauss-Seidel, each cell depends on the previous one, which limits the gain. Jacobi or red-black ordering removes this dependency.
- **Replace the copies in `swap`** (six per frame) with an index swap.
- **Skip the density `diffuse` step** when `DIFF = 0`: its 20 iterations only copy the array.
- **Array partitioning** gives more parallel reads but costs BRAM, so there is little room for it today.

---

## 11. References

- J. Stam, *Real-Time Fluid Dynamics for Games*, GDC 2003.
- PYNQ documentation: <https://pynq.readthedocs.io>
- AMD, *Vitis High-Level Synthesis User Guide* (UG1399), version 2023.2.
