# TASK-3-PIPELINE-PROCESSOR-Basic-Ide
Program 
module fir_filter(
    input clk,
    input [7:0] x,
    output reg [15:0] y
);

reg [7:0] h[3:0]; 
reg [7:0] shift_reg[3:0];

initial begin
    h[0]=1; h[1]=2; h[2]=3; h[3]=4;
end

always @(posedge clk) begin
    shift_reg[3] <= shift_reg[2];
    shift_reg[2] <= shift_reg[1];
    shift_reg[1] <= shift_reg[0];
    shift_reg[0] <= x;

    y <= h[0]*shift_reg[0] +
         h[1]*shift_reg[1] +
         h[2]*shift_reg[2] +
         h[3]*shift_reg[3];
end

endmodule
