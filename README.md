# 4-Stage Pipelined Processor

## Instructions Supported
- ADD
- SUB
- LOAD

## Pipeline Stages
1. Instruction Fetch (IF)
2. Instruction Decode (ID)
3. Execute (EX)
4. Write Back (WB)

## Tools Required
- VS Code
- Icarus Verilog
- GTKWave

## Compile
iverilog -o pipeline processor.v processor_tb.v

## Run
vvp pipeline

## View Waveform
gtkwave pipeline.vcd
