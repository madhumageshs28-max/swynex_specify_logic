VLSI Design Internship – Task 01
Specify Logic
1.Project Overview
This project implements and verifies the logic of asimulated digital controller
Using Verilog HDL
2.Input and Output signals
Signal | Description reset |Active-high reset Enable |Enable the operation input_a | input_b | out | output signal
3. Logic Specification
Out =~reset &enable &input_a&input_b
The output become high only when reset is low and enable ,input_a,input_b are high
4. Clock and Reset Assumptions
 Reset is assumed to be active HIGH.
 When reset = 1, output_y = 0.
 The supplied dataset does not contain a clock signal.
 Therefore, the specified logic is treated as combinational logic.
 No sequential or clock-dependent behavior is assumed.
5.Tools Used
 Verilog HDL
 Icarus Verilog
 Eda playground
6.Project Files
 "logic_spec.v" – RTL design.
 "tb_logic_spec.v" – Testbench.
 "truth_table.csv" – Truth table.
 "validation-template.csv" – Validation results.
7.Validation and Testing
The design is tested using the following cases:
 Normal input – all 16 binary input combinations are tested.
 Missing input – unknown (X) input behavior is checked.
 Constraint violation – additional invalid-state testing is documented separately.
Expected and observed results are recorded in the validation template, along with simulation evidence.
8.limitation
No timing data in dataset, so sync reset and registered output are assumptions. Validation is by software model, not HDL simulation. Practice data was transcribed from a screenshot; re-check against your original file.
