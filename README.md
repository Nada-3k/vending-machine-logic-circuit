# Vending Machine Logic Circuits

Two vending machines designed as combinational logic circuits in Logisim. The user selects a row and a column, and a green or red light shows whether the item is available.

![Control panel](images/control-panel.jpg)

## The machines

| Machine | Rows | Items |
|---|---|---|
| 1 | A to C | Chips, chocolate, juice |
| 2 | A to D | Chips, chocolate, juice, water |

Each row has four slots.

| Signal | Meaning |
|---|---|
| `POWER` | The machine is on |
| `R1 R0` | Selected row |
| `C1 C0` | Selected column |
| `A1`, `B1`, ... | The item in that slot is in stock |
| Green / Red | Available / sold out |

## Design steps

1. Write the [truth tables](truth-tables).
2. Simplify the functions with Karnaugh maps.
3. Build and test the circuits in Logisim.

Example, for the chips in the first column: `G = R1'·R0'·C1'·C0'`

![Karnaugh map](images/kmap-chips-col1-green.jpg)

## Run it

Open a file from `circuits/` in Logisim 2.7.1, choose the poke tool, and click the inputs.

## About

Group project (four students) for CS 105, Princess Nourah bint Abdulrahman University, 2025.
