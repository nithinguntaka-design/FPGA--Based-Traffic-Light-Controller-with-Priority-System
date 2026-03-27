# FPGA--Based-Traffic-Light-Controller-with-Priority-System
Top Module (Traffic Controller)
module traffic_controller(
    input clk,
    input rst,
    input emergency,          // Emergency input (1 = active)
    output reg [2:0] NS,      // North-South lights {R,Y,G}
    output reg [2:0] EW       // East-West lights {R,Y,G}
);

// State encoding
parameter S0 = 2'b00; // NS Green, EW Red
parameter S1 = 2'b01; // NS Yellow, EW Red
parameter S2 = 2'b10; // NS Red, EW Green
parameter S3 = 2'b11; // NS Red, EW Yellow

reg [1:0] state;
reg [3:0] timer;

// Timing parameters
parameter GREEN_TIME  = 10;
parameter YELLOW_TIME = 3;

// State transition
always @(posedge clk or posedge rst) begin
    if (rst) begin
        state <= S0;
        timer <= 0;
    end else begin
        if (emergency) begin
            state <= S0; // Give priority to NS road
            timer <= 0;
        end else begin
            case (state)
                S0: if (timer < GREEN_TIME) timer <= timer + 1;
                    else begin state <= S1; timer <= 0; end

                S1: if (timer < YELLOW_TIME) timer <= timer + 1;
                    else begin state <= S2; timer <= 0; end

                S2: if (timer < GREEN_TIME) timer <= timer + 1;
                    else begin state <= S3; timer <= 0; end

                S3: if (timer < YELLOW_TIME) timer <= timer + 1;
                    else begin state <= S0; timer <= 0; end
            endcase
        end
    end
end

// Output logic
always @(*) begin
    case (state)
        S0: begin // NS Green, EW Red
            NS = 3'b001; // Green
            EW = 3'b100; // Red
        end

        S1: begin // NS Yellow
            NS = 3'b010;
            EW = 3'b100;
        end

        S2: begin // EW Green
            NS = 3'b100;
            EW = 3'b001;
        end

        S3: begin // EW Yellow
            NS = 3'b100;
            EW = 3'b010;
        end

        default: begin
            NS = 3'b100;
            EW = 3'b100;
        end
    endcase
end

endmodule

Clock Divider (Optional but Recommended)
module clock_divider(
    input clk,
    input rst,
    output reg slow_clk
);

reg [25:0] count;

always @(posedge clk or posedge rst) begin
    if (rst) begin
        count <= 0;
        slow_clk <= 0;
    end else begin
        count <= count + 1;
        if (count == 50000000) begin // adjust based on FPGA freq
            slow_clk <= ~slow_clk;
            count <= 0;
        end
    end
end

endmodule

Testbench (Simulation)
`timescale 1ns/1ps

module tb_traffic;

reg clk;
reg rst;
reg emergency;
wire [2:0] NS;
wire [2:0] EW;

// Instantiate module
traffic_controller uut (
    .clk(clk),
    .rst(rst),
    .emergency(emergency),
    .NS(NS),
    .EW(EW)
);

// Clock generation
always #5 clk = ~clk;

initial begin
    clk = 0;
    rst = 1;
    emergency = 0;

    #10 rst = 0;

    // Normal operation
    #200;

    // Emergency triggered
    emergency = 1;
    #50;

    emergency = 0;
    #200;

    $stop;
end

endmodule
