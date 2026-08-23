# Generate-constrained-random-tests-vectors-for-an-ALU
A constrained-random verification environment was developed to automatically generate different ALU input combinations and operation codes within valid ranges. The testbench applies these random vectors to the ALU and compares the actual output with the expected result to identify functional errors and improve test coverage.

Code:
// Code your design here
module alu (
    input logic [3:0] A,
    input logic [3:0] B,
    input logic [2:0] opcode,
    output logic [3:0] result,
    output logic carry
);

    always_comb begin

        result = 4'b0000;
        carry  = 1'b0;

        case (opcode)

            // Addition
            3'b000: begin
                {carry, result} = A + B;
            end

            // Subtraction
            3'b001: begin
                result = A - B;
            end

            // AND
            3'b010: begin
                result = A & B;
            end

            // OR
            3'b011: begin
                result = A | B;
            end

            // XOR
            3'b100: begin
                result = A ^ B;
            end

            // NOT
            3'b101: begin
                result = ~A;
            end

            // Shift Left
            3'b110: begin
                result = A << 1;
            end

            // Shift Right
            3'b111: begin
                result = A >> 1;
            end

            default: begin
                result = 4'b0000;
                carry  = 1'b0;
            end

        endcase

    end

endmodule

module alu_random_tb;

    logic [3:0] A;
    logic [3:0] B;
    logic [2:0] opcode;

    logic [3:0] result;
    logic       carry;

    integer i;
    integer pass_count;
    integer fail_count;

    //==================================================
    // DUT
    //==================================================

    alu DUT (
        .A      (A),
        .B      (B),
        .opcode (opcode),
        .result (result),
        .carry  (carry)
    );

    //==================================================
    // EXPECTED RESULT
    //==================================================

    function automatic [4:0] calculate_expected;

        input [3:0] a;
        input [3:0] b;
        input [2:0] op;

        begin

            case (op)

                3'b000:
                    calculate_expected = a + b;

                3'b001:
                    calculate_expected = {1'b0, (a - b)};

                3'b010:
                    calculate_expected = {1'b0, (a & b)};

                3'b011:
                    calculate_expected = {1'b0, (a | b)};

                3'b100:
                    calculate_expected = {1'b0, (a ^ b)};

                3'b101:
                    calculate_expected = {1'b0, (~a)};

                3'b110:
                    calculate_expected = {1'b0, (a << 1)};

                3'b111:
                    calculate_expected = {1'b0, (a >> 1)};

                default:
                    calculate_expected = 5'b00000;

            endcase

        end

    endfunction

    //==================================================
    // TEST
    //==================================================

    initial begin

        pass_count = 0;
        fail_count = 0;

        // VCD waveform
        $dumpfile("dump.vcd");
        $dumpvars(0, alu_random_tb);

        $display("");
        $display("==============================================");
        $display("       CONSTRAINED RANDOM ALU TEST");
        $display("==============================================");
        $display("");

        // Generate 20 random test vectors
        for (i = 0; i < 20; i = i + 1) begin

            // 4-bit random A
            A = 4'($urandom_range(0, 15));

            // 4-bit random B
            B = 4'($urandom_range(0, 15));

            // 3-bit opcode
            opcode = 3'($urandom_range(0, 7));

            // Wait for combinational logic
            #1;

            $display(
                "Test %02d | A=%2d | B=%2d | OP=%03b | RESULT=%2d | CARRY=%b",
                i + 1,
                A,
                B,
                opcode,
                result,
                carry
            );

            //==================================================
            // CHECK
            //==================================================

            if ({carry, result} == calculate_expected(A, B, opcode)) begin

                $display("         STATUS = PASS");

                pass_count = pass_count + 1;

            end
            else begin

                $display("         STATUS = FAIL");

                $display(
                    "         Expected = %05b",
                    calculate_expected(A, B, opcode)
                );
                $display(
                    "         Actual   = %05b",
                    {carry, result}
                );
                fail_count = fail_count + 1;
            end
            $display("----------------------------------------------");
        end
        //==================================================
        // SUMMARY
        //==================================================
        $display("");
        $display("==============================================");
        $display("             TEST SUMMARY");
        $display("==============================================");
        $display("Total Tests : %0d", pass_count + fail_count);
        $display("Passed      : %0d", pass_count);
        $display("Failed      : %0d", fail_count);

        if (fail_count == 0) begin
            $display("");
            $display("ALL TESTS PASSED!");
        end
        else begin
            $display("");
            $display("SOME TESTS FAILED!");
        end
        $display("==============================================");
        $finish;
    end
endmodule


