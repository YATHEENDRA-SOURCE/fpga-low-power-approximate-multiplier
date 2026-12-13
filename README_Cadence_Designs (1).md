# README – Cadence Virtuoso Design Files

## 1. Project Location

**Cadence working directory**
```text
/home/kiran/Work/UMC28_test/cds/
```

**Main design library**
```text
/home/kiran/Work/UMC28_test/cds/assign_vlsi/
```

All the design folders listed below are libraries/cells inside the `assign_vlsi` library. The headings in this README are only for documentation; they do not mean that the Cadence folders have been moved or renamed.

---

## 2. Exact Radix-8 Partial Product Generator (PPG)

The following supporting blocks are used in the Exact Radix-8 PPG:

| Cell / folder | Purpose |
|---|---|
| `shared_selector/` | Generates the required selection signals |
| `mixed_calculator_1/` | Supporting mixed-calculator logic |
| `mixed_calculator_2/` | Additional mixed-calculator logic |

**Location**
```text
/home/kiran/Work/UMC28_test/cds/assign_vlsi/shared_selector/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/mixed_calculator_1/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/mixed_calculator_2/
```

The main Exact Radix-8 PPG cell is:
```text
/home/kiran/Work/UMC28_test/cds/assign_vlsi/radix_8_booth_ppg/
```

---

## 3. Radix-16 and Approximate Radix-8 PPG Blocks

These are the PPG designs and supporting partial-product blocks used to generate the partial products.

| Cell / folder | Purpose |
|---|---|
| `radix_16_booth_ppg/` | Radix-16 Booth PPG |
| `radix_8_booth_ppg/` | Radix-8 Booth PPG |
| `ppg_inputs/` | Input block for the PPG stage |
| `ppg_pp0/` | Partial-product block PP0 |
| `ppg_pp1/` | Partial-product block PP1 |
| `ppg_pp2/` | Partial-product block PP2 |
| `ppg_pp3/` | Partial-product block PP3 |
| `ppg_pp4/` | Partial-product block PP4 |

**Locations**
```text
/home/kiran/Work/UMC28_test/cds/assign_vlsi/radix_16_booth_ppg/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/radix_8_booth_ppg/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/ppg_inputs/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/ppg_pp0/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/ppg_pp1/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/ppg_pp2/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/ppg_pp3/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/ppg_pp4/
```

---

## 4. Common Basic Building Blocks

These logic cells are shared by the PPG and PPA circuits.

| Cell / folder | Function |
|---|---|
| `xor_3ip/` | Three-input XOR |
| `and_3ip/` | Three-input AND |
| `or_gate_3ip/` | Three-input OR |
| `majority_3ip/` | Three-input majority function |

**Locations**
```text
/home/kiran/Work/UMC28_test/cds/assign_vlsi/xor_3ip/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/and_3ip/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/or_gate_3ip/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/majority_3ip/
```

---

## 5. Partial Product Accumulation (PPA) Blocks

The following cells are the supporting implementations for the PPA structures.

| Cell / folder | Purpose |
|---|---|
| `type_a_ppg/` | Type-A PPA implementation |
| `type_b_ppg/` | Type-B PPA implementation |
| `type_a_1_ppg/` | Starting implementation of Type-A* PPA |
| `ppa_1/` | Stage 2, Step 1 implementation |

**Locations**
```text
/home/kiran/Work/UMC28_test/cds/assign_vlsi/type_a_ppg/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/type_b_ppg/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/type_a_1_ppg/
/home/kiran/Work/UMC28_test/cds/assign_vlsi/ppa_1/
```

The common basic building blocks used by these PPA circuits are listed in Section 4.

---

## 6. Complete 16×16 Multiplier

The complete 16×16 multiplier implementation is available in:

**Cell / folder:** `ppa_2_new/`

**Location**
```text
/home/kiran/Work/UMC28_test/cds/assign_vlsi/ppa_2_new/
```

Open this cell to access the complete multiplier schematic.

---

## 7. How to Open a Design in Cadence Virtuoso

1. Start Cadence Virtuoso using the project's usual launch procedure.
2. Open **Library Manager**.
3. Select the library `assign_vlsi`.
4. Find the required cell using the folder/cell names listed in this README.
5. Select the `schematic` view and open it.

For example, to open the complete multiplier, select:
```text
Library: assign_vlsi
Cell:    ppa_2_new
View:    schematic
```

For a PPG or PPA block, use its corresponding cell name from Sections 2–5.

---
