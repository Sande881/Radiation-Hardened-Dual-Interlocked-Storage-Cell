name=zap only_toplevel=false value="

.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.include /foss/pdks/sky130A/libs.ref/sky130_fd_sc_hd/spice/sky130_fd_sc_hd.spice

*  Supply and Load 
Vdd VDD 0 1.8
Vd D 0 1.8
Vdnorm Dnorm 0 1.8
Vclk CLK 0 PULSE(0 1.8 1n 50p 50p 3n 20n)

*  Single-Event Upset 
I_seu Q 0 EXP(0 500u 8n 20p 8.05n 200p)
I_seu_norm Qnorm 0 EXP(0 500u 8n 20p 8.05n 200p)

*  Simulation and Plotting 
.control
.save all
tran 10p 30n
plot v(CLK) v(D)
plot v(Qnorm) v(Qnorm_n)
plot v(Q) v(Qnot) v(x1.X3) v(x1.X4)
.endc
