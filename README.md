# Gray Code Converter and Counter (8085 Assembly)

CET221 Computer Organization, Fall 2026, Project 11.

**Team:** Selim, Mohamed Hossam, Danial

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

1. Open or paste `src/gray_code_project.txt`, keep the load address at 4200H, and click **Assemble**.
2. Set the inputs in memory: 8200H = 05, 8202H = 07, 8206H = 01, 8207H = 00.
3. Click **Execute**.
4. Expected results: 8201H = 07, 8203H = 05, 8204H = 00, 8230H = 10, 8231H = 10, 8232H = 01. Port 00H ends at 08.

LED sequence: `00 01 03 02 06 07 05 04 0C 0D 0F 0E 0A 0B 09 08`
