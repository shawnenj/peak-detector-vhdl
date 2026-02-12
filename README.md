# BCD-Based Peak Detector (VHDL)
peak-detector-vhdl
## 1. Project Overview

This project implements a high-performance Synchronous Peak Detector in VHDL. The module monitors an incoming stream of 8-bit signed data to identify the maximum value (the "Peak") and captures a temporal window of the signal surrounding that peak.

Unlike a simple maximum-value holder, this design utilizes a 7-stage shift register pipeline. This allows the system to output not only the peak but also the three samples immediately preceding it and the three samples immediately following it, providing a complete 56-bit snapshot of the signal's behavior during the event.

## 2. Key Features
   
Temporal Windowing: Captures a 7-byte "snapshot" (3 previous bytes, 1 peak, 3 bytes after).

BCD Integration: Supports Binary Coded Decimal (BCD) for the input word count `(numWords)` and the output peak location `(maxIndex)`.

Finite State Machine (FSM) Control: Managed via a robust state machine `(IDLE, PROCESS, COOLDOWN, DONE)` to ensure reliable data synchronization.

Synchronous Handshaking: Utilizes `start` and `dataReady` signals to interface with standard Data Generators.


## 3. The Data Pipeline (7-Stage Window)

The core of the system is a 7-stage shift register pipeline. Data flows from $R_0$ to $R_6$. The "Middle Seat" ($R_3$) is where the comparison logic identifies the peak.

| Register | Category | Relative Time | Function |
| :--- | :--- | :---: | :--- |
| **$R_6$** | History | $t-3$ | Oldest sample in the window |
| **$R_5$** | History | $t-2$ | |
| **$R_4$** | History | $t-1$ | Sample immediately before the peak |
| **$R_3$** | **Peak** | **$t$** | **The sample currently being evaluated** |
| **$R_2$** | Future | $t+1$ | Sample immediately after the peak |
| **$R_1$** | Future | $t+2$ | |
| **$R_0$** | Future | $t+3$ | Newest sample (Input from `byte`) |

### Window Snapshot Layout
When a peak is detected at $R_3$, the system captures all 56 bits. The `dataResults` output is mapped as follows:
`[R6][R5][R4][R3][R2][R1][R0]`
Detection Logic: When a value in $R_3$ exceeds the current "Champion" register, the system triggers a snapshot of all 7 registers and records the current index.

## 4. Port Interface

| Signal | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| **clk** | In | 1 | System clock |
| **reset** | In | 1 | Synchronous system reset |
| **start** | In | 1 | Initiates a new detection cycle |
| **numWords** | In | 12 | Total bytes to process (3-digit BCD format) |
| **dataReady** | In | 1 | Indicates valid data on the `byte` line |
| **byte** | In | 8 | Incoming 8-bit signed data word |
| **maxIndex** | Out | 12 | Position of the detected peak (3-digit BCD format) |
| **dataResults**| Out | 56 | Concatenated 7-byte signal snapshot |
| **seqDone** | Out | 1 | Asserted when the process is complete |

## 5. Engineering Challenges Addressed
The Plateau Problem: Uses a strict "Greater Than" (>) comparison to ensure the first peak in a sequence of identical maximum values is prioritized, reducing unnecessary register switching.

The Cooldown Phase: Implemented a 3-cycle "Cooldown" state to allow the final bytes of a stream to reach the "Middle Seat" ( **$R_3$** ), ensuring peaks at the very end of a file are not missed.

BCD to Binary Conversion: Handles internal arithmetic in binary for speed and efficiency while maintaining a BCD-compliant external interface.
