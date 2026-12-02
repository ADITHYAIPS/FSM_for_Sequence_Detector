# FSM for Sequence Detector – 1011

## EXP NO: 6.A – Sequence Detector Using Moore Machine and Mealy Machine

### AIM

To design and simulate a Finite State Machine (FSM) for the sequence detector **1011** using Verilog HDL, and verify its functionality through a testbench in the Vivado 2023.1 environment.

### APPARATUS REQUIRED

- Vivado 2023.1

### PROCEDURE

1. **Launch Vivado 2023.1:** Open Vivado and create a new project.
2. **Design the Verilog Code:** Write the Verilog code for the Mealy and Moore sequence detectors.
3. **Create the Testbench:** Write separate testbenches to simulate the sequence detection behavior. The testbenches should apply various input sequences and monitor the corresponding outputs.
4. **Create the Verilog Files:** Add both the design modules and their respective testbenches to the Vivado project.
5. **Run Simulation:** Run behavioral simulation to verify the sequence detection outputs.
6. **Observe the Waveforms:** Analyze the output waveforms in the simulation window and verify the correct detection of the sequence 1011.
7. **Save and Document Results:** Capture screenshots of the waveforms and save the simulation logs. These will be included in the lab report.

---

## 1. Mealy Model – Sequence Detector 1011

### Verilog Code

```verilog
module mealy_1011(
    input clk,
    input rst,
    input x,
    output reg y
);

reg [1:0] state,next;

parameter S0=2'd0,
          S1=2'd1,
          S2=2'd2,
          S3=2'd3;

always @(posedge clk or posedge rst)
begin
    if(rst)
        state<=S0;
    else
        state<=next;
end

always @(*)
begin
    y=0;

    case(state)

    S0:
    begin
        if(x==1)
            next=S1;
        else
            next=S0;
    end

    S1:
    begin
        if(x==1)
            next=S1;
        else
            next=S2;
    end

    S2:
    begin
        if(x==1)
            next=S3;
        else
            next=S0;
    end

    S3:
    begin
        if(x==1)
        begin
            next=S1;
            y=1;
        end
        else
            next=S2;
    end

    default:
    begin
        next=S0;
        y=0;
    end

    endcase
end

endmodule
```

### Testbench – Mealy Model

```verilog
module tb_mealy_1011;

reg clk,rst,x;
wire y;

mealy_1011 uut(
    .clk(clk),
    .rst(rst),
    .x(x),
    .y(y)
);

always #5 clk=~clk;

initial
begin
    clk=0;
    rst=1;
    x=0;

    #10 rst=0;

    x=1; #10;
    x=0; #10;
    x=1; #10;
    x=1; #10;
    x=0; #10;
    x=1; #10;
    x=1; #10;
    x=0; #10;

    #20;
    $finish;
end

endmodule
```

### Output Waveform – Mealy Model

<img width="1920" height="1080" alt="Mealy Model Output Waveform" src="https://github.com/user-attachments/assets/18bb4211-8b99-4e62-a019-57a59489f484" />

---

## 2. Moore Model – Sequence Detector 1011

### Verilog Code

```verilog
module moore_1011(
    input clk,
    input rst,
    input x,
    output reg y
);

reg [2:0] state,next;

parameter S0=3'd0,
          S1=3'd1,
          S2=3'd2,
          S3=3'd3,
          S4=3'd4;

always @(posedge clk or posedge rst)
begin
    if(rst)
        state <= S0;
    else
        state <= next;
end

always @(*)
begin
    case(state)

    S0:
    begin
        if(x==1)
            next=S1;
        else
            next=S0;
    end

    S1:
    begin
        if(x==1)
            next=S1;
        else
            next=S2;
    end

    S2:
    begin
        if(x==1)
            next=S3;
        else
            next=S0;
    end

    S3:
    begin
        if(x==1)
            next=S4;
        else
            next=S2;
    end

    S4:
    begin
        if(x==1)
            next=S1;
        else
            next=S2;
    end

    default:
        next=S0;

    endcase
end

always @(*)
begin
    if(state==S4)
        y=1;
    else
        y=0;
end

endmodule
```

### Testbench – Moore Model

```verilog
module tb_moore_1011;

reg clk,rst,x;
wire y;

moore_1011 uut(
    .clk(clk),
    .rst(rst),
    .x(x),
    .y(y)
);

always #5 clk=~clk;

initial
begin
    clk=0;
    rst=1;
    x=0;

    #10 rst=0;

    x=1; #10;
    x=0; #10;
    x=1; #10;
    x=1; #10;
    x=0; #10;
    x=1; #10;
    x=1; #10;
    x=0; #10;

    #20;
    $finish;
end

endmodule
```

### Output Waveform – Moore Model

<img width="1920" height="1080" alt="Moore Model Output Waveform" src="https://github.com/user-attachments/assets/75c1c51e-7eda-450b-a485-1e7f412f403b" />

---

## CONCLUSION

The Mealy and Moore state machines for the sequence 1011 were designed and successfully simulated using Verilog HDL. The testbenches verified the sequence detection functionality by applying input sequences and observing the corresponding output waveforms. The experiment demonstrates the implementation of sequence detectors using both Mealy and Moore finite state machines.
