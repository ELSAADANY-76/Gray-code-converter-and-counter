# Gray Code Converter and Counter (8085 Assembly)

CET221 Computer Organization, Fall 2026, Project 11.

**Team:** Selim, Mohamed Hossam, Danial, Lojain

## What it does

- `BIN2GRAY` converts an 8-bit binary value to Gray code: `G = B XOR (B >> 1)`.
- `GRAY2BIN` converts Gray code back to binary: `B = G XOR G>>1 XOR ... XOR G>>7`.
- The main program counts 00H to 0FH and shows the Gray code of each value on the LEDs (port 00H), about half a second per step.
- For every step it records which LED changed (Gray(n) XOR Gray(n-1)) and checks that exactly one LED changed, including the 0FH to 00H wrap-around.

## Files

| Path | Content |
|---|---|
| `src/gray_code_project.txt` | 8085 assembly source (GNUSim8085) |
| `docs/Gray_Code_Project_Report.docx` / `.pdf` | Project report |
| `docs/Discussion_QA.docx` / `.pdf` | Discussion questions and answers |
| `docs/Gray_Code_Presentation.pptx` | Presentation for the discussion |
| `docs/screenshots/` | Screenshots of a GNUSim8085 run |

## Memory map

| Address | In/Out | Meaning |
|---|---|---|
| 8200H | IN | Binary value to convert (test: 05H) |
| 8201H | OUT | Gray code of 8200H (expect 07H) |
| 8202H | IN | Gray value to convert back (test: 07H) |
| 8203H | OUT | Binary value of 8202H (expect 05H) |
| 8204H | OUT | Round-trip check: 00H = OK, FFH = error |
| 8205H | IN | Mode: 00H = count once, other = repeat forever |
| 8206H-8207H | IN | Delay count (low, high). 0000H gives about 0.5 s at 3 MHz, 0001H is fast for the simulator |
| 8210H-821FH | OUT | Gray code of 00H-0FH |
| 8220H-822FH | OUT | Changed-LED mask for each step |
| 8230H | OUT | Steps where exactly one LED changed (expect 10H) |
| 8231H | OUT | Values where Gray to binary gave n back (expect 10H) |
| 8232H | OUT | Verdict: 01H = all checks passed |

## How to run (GNUSim8085)

1. Open or paste `src/gray_code_project.txt`, type 4200 in **Load me at**, and choose **Assembler → Assemble** (F8). GNUSim asks you to save the file first. The message panel then shows "Program assembled successfully".
2. Enter the inputs with the **Memory** panel on the left. **This panel reads the address in decimal**, so 8200H is typed as 33280. Click **Update Memory** after each entry:

   | Address (hex) | Type as (decimal) | Value |
   |---|---|---|
   | 8200H | 33280 | 5 |
   | 8202H | 33282 | 7 |
   | 8206H | 33286 | 1 |
   | 8207H | 33287 | 0 |

3. Choose **Assembler → Execute** (F9).
4. Open the **Memory** tab on the right, type `8200h` in **Start** (with the `h`), and click OK. The Data column is shown in decimal.
5. Expected results: 8201H = 7, 8203H = 5, 8204H = 0, 8230H = 16 (10H), 8231H = 16 (10H), 8232H = 1. Port 00H ends at 08.

LED sequence: `00 01 03 02 06 07 05 04 0C 0D 0F 0E 0A 0B 09 08`

## Screenshots (GNUSim8085 run)

| | |
|---|---|
| ![Assembled](docs/screenshots/1_assembled.png) Assembled with no errors | ![Inputs](docs/screenshots/2_inputs_before_run.png) Inputs before the run |
| ![8200h](docs/screenshots/3_results_8200h.png) 8201H = 7, 8203H = 5, 8204H = 0 | ![8210h](docs/screenshots/4_results_8210h.png) Gray code table |
| ![8220h](docs/screenshots/5_results_8220h.png) Changed-LED masks (one bit each) | ![8230h](docs/screenshots/6_results_8230h.png) Self-check: 16, 16, 1 |
