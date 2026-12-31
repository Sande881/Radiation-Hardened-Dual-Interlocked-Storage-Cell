name=zap only_toplevel=false value=
"
.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.include /foss/pdks/sky130A/libs.ref/sky130_fd_sc_hd/spice/sky130_fd_sc_hd.spice

Vdd_dice VDD     0 1.8
Vdd_std  VDD 0 1.8
Vd       D       0 1.8
Vdnorm   Dnorm   0 1.8
Vclk     CLK     0 PULSE(0 1.8 1n 50p 50p 3n 20n)

* Simultaneous Strike on Q and x1.X3 (Same-State Pair)
.param ipeak_dnu = 100u
Vmeas_dnu Q Q_sense 0
I_dnu1    Q_sense 0 EXP(0 {ipeak_dnu} 8n 20p 8.05n 200p)
I_dnu2    x1.X3   0 EXP(0 {ipeak_dnu} 8n 20p 8.05n 200p)

.control
  echo I_peak_per_node , Q_per_node_C , Total_DNU_Q_C , DICE_Q_14ns > dnu_results.csv

  foreach ip 50u 100u 150u 200u 250u 300u 400u
    alterparam ipeak_dnu = $ip
    reset
    tran 50p 15n

    meas tran q_node  integ i(Vmeas_dnu) from=7.9n to=12n
    meas tran vq_end  find  v(q)         at=14n
    let q_total = 2 * q_node
    echo $ip , $&q_node , $&q_total , $&vq_end >> dnu_results.csv
  end

  echo ------------------------------------------------------------
  shell cat dnu_results.csv
  echo ------------------------------------------------------------
  plot v(q) v(x1.x3) v(qnot) v(x1.x4)
.endc
"
