# C and x86-64 Assembly Performance Results

**Members:**
- Jehann Cedrick H. Abar
- Marc Adrian V. Bobadilla

**Section:** S30B

## 1. Execution Time and Performance Analysis

The assembly function `imgCvtGrayIntToDouble()` was tested using three different image dimensions. Each benchmark was executed 30 times, and the average execution time was calculated.

### Execution Time Results

| Image Size | Average Execution Time |
|---|---:|
| 10 × 10 | 0.000000446 seconds |
| 100 × 100 | 0.000042506 seconds |
| 1000 × 1000 | 0.004387101 seconds |

### Performance Analysis

The execution time increases as the image dimensions increase because more pixels need to be processed. The 10 × 10 image has the shortest execution time, while the 1000 × 1000 image takes the longest.

The results show that execution time increases approximately proportionally to the number of pixels. This is expected because the assembly function processes each pixel individually using scalar SIMD floating-point instructions.

## 2. Program Output and Correctness Check

The screenshot below shows the program output, including the converted grayscale pixel values, average execution times, and correctness verification.

![Program Output](Grayscale/screenshots/program-output.png)

All three image dimensions successfully passed the correctness checks.

## 3. Demonstration Videos

The following videos demonstrate the source code, compilation, and execution of the C and x86-64 Assembly programs.

- **Video 1 – Source Code and Explanation:** [Insert Video Link]
- **Video 2 – Compilation and Execution:** [Insert Video Link]