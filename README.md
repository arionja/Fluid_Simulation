# 2D Fluid Simulation Accelerated on FPGA (PYNQ-Z2)

| | |
|---|---|
| **Authors** | Arionja Andrianombana, Trésor Bakatupenda Nsenda |
| **Course** | Embedded Systems, UMONS |
| **Date** | December 2026 |
| **Demo video** | [Complete implementation, step by step (11 min)](https://youtu.be/JXZ6bVPfREs) |

**Summary.** A 2D fluid simulation written in Python was ported to C++, converted into a hardware block (IP) with Vitis HLS, integrated in a Vivado design, and executed on the FPGA of a PYNQ-Z2 board. The time per frame went from **0.927 s in Python to 0.636 s on the FPGA**, a speed-up of about 1.5. The complete chain works, from the Python reference to the display of the frames computed by the FPGA.

---

## 1. Objective

Simulating a fluid requires many calculations for every image. The objective of this project is to move these calculations from the processor to the FPGA, while keeping the control and the display in Python.

The work follows the complete development flow of a hardware accelerator:

**Python → C++ → Vitis HLS → Vivado → bitstream → PYNQ**

---

## 2. Simulation principle

The algorithm is the solver described by Jos Stam in *Real-Time Fluid Dynamics for Games* [1]. The fluid is represented by a grid. Each cell stores a density (quantity of fluid) and a velocity in two directions.

For each frame, five sources placed on a circle inject density and velocity. Four operations are then applied:

| Operation | Role | Iterations |
|---|---|---|
| `add_source` | Adds the injected fluid | 1 |
| `diffuse` | Spreads the values to the neighbouring cells | 20 |
| `advect` | Moves the values along the velocity field | 1 |
| `project` | Corrects the velocity so that the fluid is neither created nor lost | 50 |

After each operation that needs it, `set_bnd` applies the conditions at the borders of the grid.

| Parameter | Value |
|---|---|
| Active grid `N` | 100 × 100 |
| Grid with borders `SIZE` | 102 × 102 |
| Time step `DT` | 0.1 |
| Diffusion `DIFF` | 0.0 |
| Viscosity `VISC` | 0.0001 |
| Number of frames displayed | 200 |

The same grid and the same parameters are used in the Python and the C++ versions.

---

## 3. Equipment and files

**Hardware:** PYNQ-Z2 board (Zynq-7000, part `xc7z020clg400-1`), PC, network connection to the board.

**Software:** Vitis HLS 2023.2, Vivado 2023.2 with the PYNQ-Z2 board files, Jupyter Notebook on the board (Python 3.10.4).

| File | Role |
|---|---|
| `fluidsimulation_soft.ipynb` | Python version, used as reference |
| `fluidsimulation.h` | Parameters, number format and output packet format |
| `fluidsimulation.cpp` | Solver in C++ and top function `fluidsimulation_compute` |
| `fluidsimulation_test.cpp` | Testbench for the C simulation (100 frames) |
| `tuto_fluid.bit` | Bitstream, configures the FPGA |
| `tuto_fluid.hwh` | Description of the hardware, read by PYNQ |
| `fluidsimulation_hard.ipynb` | Controls the FPGA and displays the frames |

---

## 4. System architecture

![Architecture of the project](images/architecture.png)

The Zynq chip contains two parts:

- **PS (Processing System):** ARM processor running Linux and Jupyter. The PS sends the commands and displays the frames.
- **PL (Programmable Logic):** FPGA containing the custom IP and the AXI DMA.

| Link | Protocol | Content |
|---|---|---|
| PS → IP and DMA | AXI4-Lite | Commands and frame number |
| IP → DMA | AXI4-Stream | Computed frame, 102 × 102 integers of 32 bits |
| DMA → DDR memory | AXI4, through `S_AXI_HP0` | Storage of the frame |

### Adaptation of the algorithm to hardware

The C++ version keeps the same steps as the Python version, with the following changes:

| Element | Python | C++ for FPGA |
|---|---|---|
| Number format | `float64` | Fixed-point `ap_fixed<32,16>`: 16 bits for the integer part, 16 bits for the fractional part. Some intermediate calculations use `float`. |
| Arrays | NumPy arrays | 8 static arrays of 102 × 102, stored inside the IP |
| Grid update | All cells at once | Cell by cell |
| Output | Array returned by the function | Density × 16, sent as integers on an AXI4-Stream |

The arrays are declared `static`, so the state of the fluid is kept from one frame to the next. The last value of each frame carries the `TLAST` signal, which tells the DMA that the frame is complete.

---

## 5. Implementation protocol

Every manipulation is shown in the [demo video](https://youtu.be/JXZ6bVPfREs). This section gives the order of the steps, the settings that matter and the checks.

| Step | Tool | Video |
|---|---|---|
| 1. Python reference | Jupyter | 0:00 – 0:08 |
| 2. IP creation | Vitis HLS | 0:08 – 3:14 |
| 3. Block design | Vivado | 3:14 – 8:18 |
| 4. Bitstream generation | Vivado | 8:18 – 9:58 |
| 5. Execution on the board | Jupyter / PYNQ | 9:58 – 10:59 |

### Step 1: Python reference

Run `fluidsimulation_soft.ipynb` to obtain the expected behaviour of the fluid and the computation time in software.

### Step 2: IP creation with Vitis HLS

1. Create an empty HLS component for the part `xc7z020clg400-1`, with the default 10 ns clock.
2. Add `fluidsimulation.cpp` and `fluidsimulation.h` as source files, and `fluidsimulation_test.cpp` as testbench.
3. Select `fluidsimulation_compute` as top function.
4. Run the **C Simulation**, then the **C Synthesis**, then **Package**.

**Check:** the C simulation ends with `CSim done with 0 errors`. The generated IP is in `<component>/hls/impl/ip`.

### Step 3: Block design with Vivado

1. Create a project named `tuto_fluid` for the PYNQ-Z2 board, then a block design with the same name.
2. Add the folder of the generated IP in **Settings → IP → Repository**.
3. Add the **ZYNQ7 Processing System** and run **Block Automation**.
4. Enable the **S_AXI_HP0** port in the Zynq settings.
5. Add the custom IP and the **AXI DMA**, and apply the DMA settings below.
6. Run **Connection Automation** for the AXI4-Lite control ports.
7. Connect `output_stream` (IP) to `S_AXIS_S2MM` (DMA).
8. Add an **AXI Interconnect** with one slave and one master interface, and connect `M_AXI_S2MM` (DMA) to its slave port.
9. Run **Connection Automation** for the clocks, then for `S_AXI_HP0`.
10. Run **Validate Design**.

| DMA setting | Value | Reason |
|---|---|---|
| Scatter Gather Engine | Disabled | One simple transfer per frame |
| Width of Buffer Length Register | 26 bits | One frame is 102 × 102 × 4 = 41,616 bytes. The default value of 14 bits is limited to 16,383 bytes. |
| Read Channel | Disabled | No data is sent from the memory to the IP |
| Write Channel | Enabled | The frames are written to the memory |

> **Order of operations.** Block Automation resets the Zynq settings. `S_AXI_HP0` must therefore be enabled after Block Automation. In the video, the port was enabled before, then had to be enabled a second time.

**Check:** the validation reports no errors or critical warnings.

### Step 4: Bitstream generation

1. Create the **HDL wrapper**, then generate the **output products**.
2. Run **Generate Bitstream**, which also launches the synthesis and the implementation.
3. Copy `tuto_fluid_wrapper.bit` from `tuto_fluid.runs/impl_1` and rename the file `tuto_fluid.bit`.
4. Find `tuto_fluid.hwh` in the project folder and copy the file next to the `.bit` file.

**Check:** the slack values WNS and WHS are positive in the **Design Runs** tab.

### Step 5: Execution on the board

The `.bit` and `.hwh` files are uploaded to the board and used by `fluidsimulation_hard.ipynb`, as described in the next section.

---

## 6. Running the project

The provided bitstream can be used directly. Vitis and Vivado are not required.

1. Open the Jupyter page of the PYNQ-Z2.
2. Upload `tuto_fluid.bit`, `tuto_fluid.hwh` and `fluidsimulation_hard.ipynb` to the same folder. The `.bit` and `.hwh` files must have the same name.
3. Run the cells of the notebook in order.

| Cell | Action | Expected output |
|---|---|---|
| 1 | Loads the bitstream | `IP blocks : ['fluidsimulation_comp_0', 'axi_dma_0', 'processing_system7_0']` |
| 2 | Accesses the IP and the DMA | None |
| 3 | Allocates the memory buffer and defines `process_fpga` | None |
| 4 | Computes a first test frame | Size `(102, 102)`, minimum 0, maximum 188, 11 non-zero cells |
| 5 | Computes and displays 200 frames | Animation with the time of each frame |

---

## 7. Results

### 7.1 Functional result

The first frame computed by the FPGA shows the five sources at their starting positions.

![First frame computed by the FPGA](images/debut_hard.png)

*Figure 1: first frame computed by the FPGA.*

| Python, iteration 200 | FPGA, iteration 200 |
|---|---|
| ![Python result](images/soft.png) | ![FPGA result](images/hard.png) |

*Figure 2: density after 200 iterations. The values displayed for the FPGA are multiplied by 16.*

### 7.2 Computation time

| Version | Time at iteration 200 | Frames per second |
|---|---|---|
| Python, on the ARM processor of the board | 0.927 s | 1.08 |
| FPGA, 100 MHz | 0.636 s | 1.57 |
| **Speed-up** | **1.46** | |

Both notebooks were executed on the same board. The FPGA time includes the computation, the transfer to memory and the copy of the frame in Python.

### 7.3 FPGA resources and timing

Values read in Vivado after implementation:

| Resource | Used | Available | Use |
|---|---|---|---|
| LUT | 29,039 | 53,200 | 55 % |
| BRAM | 129 | 140 | 92 % |
| DSP | 137 | 220 | 62 % |

| Timing | Value | Condition |
|---|---|---|
| WNS (setup) | +0.264 ns | Positive: met |
| WHS (hold) | +0.023 ns | Positive: met |

---

## 8. Analysis

### 8.1 Comparison of the images

Both versions show the same behaviour: the fluid starts from five sources, spreads over the grid and forms swirls. The images are not identical, for the following reasons:

1. **Position of the sources.** In Python, the sources rotate slowly around the centre. On the FPGA, the sources keep their initial position, because the frame number is not yet transmitted to the `frame` register of the IP.
2. **Update of the grid.** Python updates all cells at once from the previous values (Jacobi method). The C++ code updates the cells one by one and immediately reuses the new values (Gauss-Seidel method).
3. **Precision.** Python uses 64-bit floating-point numbers, while the IP uses 32-bit fixed-point numbers, which are better suited to an FPGA.
4. **Number of steps.** A test frame is computed before the loop, so the FPGA simulation is one step ahead.

The comparison between the two versions is visual.

### 8.2 Computation time

The speed-up of 1.46 is moderate, for a reason visible in the source code: pipelining is disabled (`#pragma HLS PIPELINE off`) in the main calculation loops. The cells are computed one after the other, so the parallelism of the FPGA is barely used.

An estimate confirms this. For each frame, `diffuse` is called 3 times with 20 iterations and `project` 2 times with 50 iterations, on 10,000 cells:

(3 × 20 + 2 × 50) × 10,000 = **1.6 million cell updates per frame**

At 100 MHz, 0.636 s corresponds to 63.6 million clock cycles, which gives about **40 cycles per cell update**. This value is an upper estimate, because the measured time also includes the other operations and the transfer.

The times are single measurements, displayed by the notebooks for each frame. No average was calculated.

### 8.3 Resources

The memory blocks (BRAM) are the limiting resource, with 92 % used. The IP stores 8 arrays of 102 × 102 values of 32 bits. A larger grid would therefore be difficult to implement without reducing the number of arrays. The LUT and DSP blocks still have some margin.

The timing slack is positive, so the design respects the 100 MHz clock.

---

## 9. Possible improvements

The project provides a working base that can be extended in several ways:

| Improvement | Expected benefit |
|---|---|
| Transmit the frame number to the `frame` register (address `0x18`) | Rotation of the sources on the FPGA, as in the Python version |
| Enable pipelining in the main loops, with an update method without dependency between neighbouring cells | Fewer clock cycles per cell and a higher speed-up |
| Reuse `u_prev` and `v_prev` instead of the separate arrays `p` and `div_` | Lower memory use, and room for a larger grid |
| Replace the copy of the arrays in `swap` | Less time spent moving data |
| Use the `xc7z020` part in Vitis HLS, as in Vivado | Resource estimates matching the board from the first synthesis |

---

## 10. Conclusion

The fluid simulation was successfully moved from Python to the FPGA of the PYNQ-Z2. The complete flow was carried out: C++ code, IP generation, block design, bitstream and control from a Jupyter notebook. The FPGA version computes a frame in 0.636 s instead of 0.927 s, and the design respects the 100 MHz clock.

The analysis also shows where the design can progress: transmitting the frame number to make the sources rotate, and pipelining the main loops to use more of the parallelism of the FPGA.

---

## Reference

[1] J. Stam, *Real-Time Fluid Dynamics for Games*, Game Developers Conference, 2003.
