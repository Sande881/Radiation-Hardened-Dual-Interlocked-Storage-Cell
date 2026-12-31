name=zap only_toplevel=false value=
"
.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.include /foss/pdks/sky130A/libs.ref/sky130_fd_sc_hd/spice/sky130_fd_sc_hd.spice

* Supply and Load
Vdd VDD 0 1.8
Vd D 0 1.8
Vdnorm Dnorm 0 1.8
Vclk CLK 0 PULSE(0 1.8 1n 50p 50p 3n 20n)
Vmeas1 Qnorm Qnorm_sense 0
Vmeas2 VDD VDD_sense 0

* Single-Event Upset 
.param ipeak1 = 100u
.param ipeak2 = 0

I_seu_latch1 Qnorm_sense 0 EXP(0 {ipeak1} 8n 20p 8.05n 200p)
I_seu_dice1  Q           0 EXP(0 {ipeak1} 8n 20p 8.05n 200p)

I_seu_latch2 VDD_sense Qnorm_n EXP(0 {ipeak2} 8n 20p 8.05n 200p)
I_seu_dice2  VDD       Qnot    EXP(0 {ipeak2} 8n 20p 8.05n 200p)

* Simulation
.control
  echo I_peak , Deposited_Q_C , Latch_14ns , DICE_14ns > results1.csv
  alterparam ipeak2 = 0
  foreach ip 50u 100u 150u 200u 300u 500u 750u 1m
    alterparam ipeak1 = $ip
    reset
    tran 50p 15n
    meas tran q_dep1     integ i(Vmeas1) from=7.9n to=12n
    meas tran vstd_end1  find  v(qnorm)  at=14n
    meas tran vdice_end1 find  v(q)      at=14n
    echo $ip , $&q_dep1 , $&vstd_end1 , $&vdice_end1 >> results1.csv
  end

  echo I_peak , Deposited_Q_C , Latch_n_14ns , DICE_n_14ns > results2.csv
  alterparam ipeak1 = 0
  foreach ip 50u 100u 150u 200u 300u 500u 750u 1m
    alterparam ipeak2 = $ip
    reset
    tran 50p 15n
    meas tran q_dep2     integ i(Vmeas2)  from=7.9n to=12n
    meas tran vstd_end2  find  v(qnorm_n) at=14n
    meas tran vdice_end2 find  v(qnot)    at=14n
    echo $ip , $&q_dep2 , $&vstd_end2 , $&vdice_end2 >> results2.csv
  end

  * --- Print Tables ---
  echo ------------------------------------------------------------
  shell cat results1.csv
  echo ------------------------------------------------------------

  echo ------------------------------------------------------------
  shell cat results2.csv
  echo ------------------------------------------------------------

  plot v(qnorm) v(q)
  plot v(qnorm_n) v(qnot)
.endc
"
