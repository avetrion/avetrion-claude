---
name: block-library
description: A map of the Avetrion block library for work through the MCP tools - how to look a block up, the conventions every block follows (port numbering, parameter formats, vector signals, sample times), which blocks change their ports with their parameters, which blocks record what, every block type by category, the parameter keys of the everyday blocks, how the physical, electrical, vehicle and finite-element blocks connect, subsystems, and custom code blocks. Use when choosing blocks for a model, looking up ports or parameter keys, wiring physical-domain or vector blocks, or when a block type, port or parameter is refused.
---

# The block library

The library has more than 600 block types in 30 categories. The tools are the
reference: `search_blocks` finds a type, `get_block` gives its ports and parameters.
This skill is the map: what exists, how blocks behave in general, and the things that
are the same for every block and so are said nowhere on a single block.

## 1. Looking a block up

| Tool | Gives |
|---|---|
| `list_block_categories` | the categories with their block counts and subgroups |
| `search_blocks` | block types by words: `query` (every word must occur in the type, name, category or description), `category` (the exact name of a category or subgroup), `limit` (25; at most 200). Each hit: `type`, `name`, `category`, `description`, the number of `inputs` and `outputs`, and `portsFollowParameters` when they are not fixed |
| `get_block` | the full entry of up to 12 `types` in one call |

What `get_block` returns per block:

- `inputs` and `outputs`: each port with `port` (its number), `label`, `name`, a `unit`
  where one is defined, and a `description`.
- `params`: each with `key` (what the tools take), `label` (what the web application
  shows), `kind`, `default`, the `options` of a choice, and a `hint` on the format.
- `portRule`: present when the ports follow the parameters (section 3).
- `overview`, `behavior`, `portGuide`: what the block computes and how to wire it.
- With `detail: "full"`: `tips`, worked `examples`, an `engineeringNote` and
  `references`. Ask for it when a block is unfamiliar or central to the model.

Search with few words, and by what the block does as well as by what it is called
(*delay*, *limit*, *lookup*, *motor*). Look blocks up in batches: one `get_block` call
with every type the model needs.

## 2. What holds for every block

**Ports**

- Ports are numbered from 0, inputs and outputs separately, in the order `get_block`
  lists them. A wire end is `"blockId:port"`; port 0 may be left out.
- The descriptions in the library count from 1 in their prose. *Passes input 1 when
  control input 2 …* (the Switch) means ports 0 and 1; *port 2* of an enabled
  subsystem is port 1. Trust the `port` numbers, not the prose.
- An output can feed any number of inputs. An input takes one wire.
- An input left unconnected reads 0 (or the block's own default), with a warning.

**Parameters**

- Set them by `key`. A key the block does not have is refused, and the message lists
  the keys it has. Parameters left out keep their defaults.
- `number`: a number, or an expression as text that may use the simulation's
  variables (`"2*pi*f0"`); the `simulation-architecture` skill covers variables.
- `select`: exactly one of the `options`, spelled as listed: `"u2 >= threshold"`,
  `"Co-Simulation"`, `"Measured (inputs u, y)"`.
- `text`: a format given by the `hint`. The common ones:

  | What | Format | Example |
  |---|---|---|
  | polynomial coefficients | highest power first, separated by spaces | `"1 2 1"` for s² + 2s + 1 |
  | a matrix | rows separated by `;` | `"0 1; -2 -3"` |
  | a list of numbers | spaces or commas | `"-1 0 1"` |
  | roots | spaces; complex as `a+bi` | `"-1+2i -1-2i"` |
  | limits | lower and upper | `"-10 10"` |
  | signs, operators | one character per input | `"++-"`, `"*/"` |
  | names | commas (bus signals), or one per line (port lists) | `"speed,torque"` |

- `code`: program or model text (Python, Modelica, a state chart, a table).
- File kinds (`datafile`, `fem_mesh`, `fmu`, …): the `files-and-cosimulation` skill.
- `get_block` also lists what a block reads that the web application sets outside
  its parameter form: the port name lists of the blocks whose ports are lists of
  names (section 3), a Modelica or FMU block's `parameters`, `initials` and `probes`,
  and a Subsystem's inline `graph`.

**Signals**

- A signal is one number per time step. A Mux bundles several into a vector; a block
  that takes one signal per port (a Scope, a Gain) then uses only the first channel. Take
  a vector apart with a Demux or a Selector before recording or scaling its channels.
- Truth values are numbers: 0 is false, anything else true; logic blocks output 0 or 1.
- Units are SI unless a block says otherwise; angles are radians in the general
  blocks (a Sine wave's `phase`), and some domain blocks use degrees: read the port's
  `unit`. A Unit conversion block (type `unit_conversion`) converts.

**Time**

- Continuous blocks follow the solver. Sampled blocks have a sample time `ts` (0.1 s
  by default in the Discrete category) and change only at its multiples, whatever the
  solver and its step.
- On analysis sinks and the Python block, `ts` 0 means every solver step.
- A loop of blocks whose outputs depend directly on their inputs (gains, sums,
  functions) is an algebraic loop and stops the run. A block with memory in the loop
  breaks it: an integrator, a transfer function with more poles than zeros, a delay,
  a Unit delay or Memory.

## 3. Blocks whose ports follow their parameters

For these the number of ports is set by a parameter. Set the parameter first; a wire
to a port that does not exist yet is refused. The count parameters go up to 16.

| Block types | Inputs | Outputs |
|---|---|---|
| `sum`, `elec_capacitor` | one per `+` or `-` in `signs` | |
| `divide` | one per `*` or `/` in `ops` | |
| `mux`, `minmax`, `expression`, `comb_logic`, `vector_norm`, `vector_concat`, `merge` | `inputs` | |
| `multiport_switch` | 1 (the selector) + `inputs` | |
| `demux` | | `outputs` |
| `tapped_delay`, `delay_line`, `lidar_2d` | | `taps`, `length`, `beams` |
| `network_channel`, `udp_socket`, `tcp_socket` | `width`, `send_count` | |
| `python` | `inputs` | `outputs` |
| `state_space`, `discrete_state_space` | one per column of `b` | one per row of `c` |
| `subsystem`, `onnx_inference` | one per line of `input_names` | one per line of `output_names` |
| `fmi2`, `fmi3` | one per line of `inputs` | one per line of `outputs` |
| `jsbsim` | one per line of `input_props` | one per line of `output_props` |
| `px4_sitl`, `ros2_node`, `ros2_container` | one per line of `input_signals` | one per line of `output_signals` |
| `ros2_dds_pub`, `ros2_mcap_writer` / `ros2_dds_sub`, `ros2_mcap_reader` | `input_signals` | `output_signals` |
| `mdf_file`, `ld_file`, `parquet_file`, `protobuf_file` | | one per line of `value_signals` |

- **A `subsystem`, `fmi2` or `fmi3` block gets its name lists from what it runs**:
  when the block is added or its `fmu`, `diagram` or `graph` is set, the tools read
  the FMU or the child diagram and fill the lists that were not given. The answer
  says so under `portsSet` (`block`, `inputs`, `outputs`, `from`), and the block can
  be wired in the same call. Give a list yourself only to choose other ports or
  another order. Section 8 and the `files-and-cosimulation` skill have the details.
- Shrinking a count removes the wires on the ports that disappear.
- About a hundred further blocks also change their ports with their parameters (a
  Modelica block with its code, bus blocks with their names, a state chart with its
  `inputs` and `outputs`, a Nyquist plot with its `source`). For those the tools know
  only the default port count: a wire beyond it is accepted with a warning that it
  *may still be right*. `get_block`'s `portGuide` says what the ports will be.

## 4. What a run keeps of each sink

Only what is wired to a sink survives a run.

| Result | Block types | In the run's answer | Read with |
|---|---|---|---|
| a signal over time | `scope`, `to_csv`, `to_mat`, `to_mdf`, `to_parquet` | `signals` | the signal tools (`signal_statistics`, `analyze_step_response`, `get_signal_samples`, …) |
| a final value | `display`, `gauge`, `lamp` | `displays` | the answer itself |
| one signal against another | `xy_graph` | `xyPlots` | `get_xy_plot` |
| an analysis plot | `bode_plot`, `nyquist_plot`, `nichols_plot`, `pole_zero_map`, `histogram`, `spectrogram`, `constellation`, `eye_diagram` | `analysisPlots` | `get_analysis_plot` |
| a 3D scene, an MCAP recording, a finite-element field | `openusd`, `ros2_mcap_writer`, the `fem_` blocks | `otherOutputs` | a recording's `fileRef` with `inspect_mcap`; the others only in the web application |

- **The label of the recording block is the signal's name** in every analysis tool.
  A file sink names it with its own parameter instead, when that is set: `column`
  (`to_csv`, `to_parquet`), `variable` (`to_mat`), `channel` (`to_mdf`).
- One Scope per signal. A Scope records about 4000 points per run however small the
  step; short peaks between them are kept.
- An `outport` of a diagram that is run on its own also records, like a Scope.
- `globe_orbit_viewer` and `heatmap_surface_sink` draw in the web application; their
  plots are not among those `get_analysis_plot` reads.
- Checks that act during the run: Stop simulation (type `stop`) ends it when its
  input becomes non-zero; Assertion and the bounds checks fail the run, or warn, when
  their condition is broken (`action`: `error` or `warn`).
- Design exploration studies take their objectives from recorded signals, whichever
  block recorded them.

## 5. The library by category

| Category | Blocks | What it holds |
|---|---|---|
| Sources | 30 | constants, steps, waves, noise, counters, and sources that play data files |
| Math | 33 | gain, sum, product, functions, expressions, matrix and complex operations, saturation, unit conversion |
| Logic | 18 | comparisons, logic gates, bit operations, flip-flops, PLC timers and counters |
| Routing | 19 | switches, mux and demux, buses, Goto and From, data stores, sample and hold |
| Nonlinear | 14 | dead zone, relay, backlash, friction, rate limiter, quantizer, PWM, fault injection, sensor model |
| Lookup | 8 | tables in 1, 2 and 3 dimensions, prelookup, dynamic tables |
| Dynamics | 13 | integrators, transfer function, zero-pole, state-space, the PID controller, delays |
| Discrete | 15 | holds, delays, discrete integrator, transfer function, filter, state-space, discrete PID, rate transition |
| Subsystems | 10 | subsystem with its ports, enabled and triggered execution, if and switch-case, iterators |
| Attributes | 4 | data type conversion, initial condition, width, probe |
| State Machines | 4 | state chart, state transition table, truth table, test sequence |
| DSP | 22 | FIR, IIR and adaptive filters, filter design, FFT, rate conversion, statistics, wavelets |
| Control | 33 | 2-DOF PID, lead-lag, notch, observers and Kalman filters, LQR, MPC, robust and adaptive controllers, autotuner, response analysers |
| Comms | 32 | modulators and demodulators, channels, coding, synchronisation, sockets |
| Electrical | 41 | batteries and storage, converters, machines and solar, circuit elements, power systems |
| Robotics | 36 | mobile robots, manipulators and their control, planning and localization, 3-D transforms |
| Motorsport | 40 | tyres, race car dynamics, suspension, aerodynamics, track, rigs, strategy |
| Vehicle | 24 | driveline, chassis and body, driver and drive cycles, active safety |
| Aerospace | 63 | equations of motion, aerodynamics, environment, frames, propulsion, sensors and guidance, spacecraft |
| Embedded | 36 | MCU peripherals and PWM, automotive and industrial buses, data conversion, motor-control transforms |
| Finite Element | 28 | structural, thermal, electromagnetic, acoustic and fluid field solvers as blocks |
| Physical | 29 | translational and rotational mechanics, thermal, fluid, process plants |
| Actuators | 20 | hydraulic, pneumatic and electromechanical actuators, mechanical joints |
| Sinks | 24 | scope, displays, file sinks, checks, analysis plots, 3-D viewers |
| FMU, Scripting, Modelica, JSBSim, PX4, ROS2 | 13 | co-simulation and custom code: the `files-and-cosimulation` skill |

Two placements that surprise: the PID controller (`pid`) is in Dynamics, not Control,
and `saturation` is in Math, not Nonlinear. `search_blocks` with `category` takes the
names above, or a subgroup's name such as `Circuit Elements`.

Every block type, by category and subgroup. A type's meaning is usually plain from
its name; `get_block` says the rest. The library grows: `search_blocks` knows the
blocks added since this list was written.

- **Sources**: constant step sine ramp pulse clock digital_clock chirp repeating_sequence repeating_stair signal_generator counter_free counter_limited white_noise uniform_random random_number prbs gauss_markov_noise ground from_csv csv_file mat_file mdf_file ld_file aim_file cosworth_file vbox_file telemetry_file parquet_file protobuf_file
- **Math**: gain slider_gain sum bias unary_minus abs product divide function trig_function math2 dot_product cross_product matrix_multiply matrix_transpose vector_norm find_nonzero complex_math complex_polar polar_complex minmax minmax_running sign rounding polynomial expression weighted_ts algebraic_constraint saturation matrix_product matrix_inverse linear_solve unit_conversion
- **Logic**: relational compare_const compare_zero logical bitwise shift_arithmetic bit_extract interval_test detect_change comb_logic sr_flipflop d_flipflop jk_flipflop d_latch plc_ton plc_tof plc_tp plc_ctu
- **Routing**: switch manual_switch multiport_switch mux demux vector_concat vector_assignment bus_creator bus_selector bus_assignment bus_to_vector selector merge goto from data_store_memory data_store_read data_store_write sample_hold
- **Nonlinear**: saturation_dynamic dead_zone dead_zone_dynamic quantizer friction relay backlash rate_limiter rate_limiter_dynamic wrap_to_zero pwm_generator hit_crossing fault_injector sensor_model
- **Lookup**: lookup_1d lookup_2d lookup_nd prelookup interp_prelookup direct_lookup trig_lookup dynamic_lookup
- **Dynamics**: integrator integrator_limited integrator_reset integrator_2nd derivative transfer_fn zero_pole state_space descriptor_ss pid transport_delay variable_delay variable_transport_delay
- **Discrete**: zero_order_hold first_order_hold unit_delay integer_delay memory tapped_delay discrete_integrator discrete_derivative difference discrete_transfer_fn discrete_filter discrete_zero_pole discrete_state_space discrete_pid rate_transition
- **Subsystems**: inport outport subsystem enabled_subsystem triggered_subsystem if_block switch_case for_iterator while_iterator terminator
- **Attributes**: data_type_conv initial_condition width probe_signal
- **State Machines**: state_chart state_transition_table truth_table test_sequence
- **DSP**: fir_filter biquad_filter lms_filter rls_filter cic_filter fir_rate_conv moving_stats correlator zero_crossing_counter fft_spectrum delay_line nco downsample analog_filter_design iir_filter_design wavelet_transform stft_istft hilbert_transform savgol_median_filter fractional_allpass_comb polyphase_interpolator peak_mfcc_extractor
- **Control**: pid_2dof lead_lag notch_filter lti_system gain_scheduled_pid kalman_filter ekf_block lqr_controller mpc_controller pid_autotuner frequency_response step_info ukf_block particle_filter luenberger_observer rls_sysid state_feedback smith_predictor disturbance_observer sliding_mode_ctrl adrc pr_controller input_shaper control_allocation performance_index fuzzy_controller onnx_inference lqi_lqg_ctrl hinf_loop_shaping nmpc_mhe mrac_controller feedback_lin_backstep bumpless_transfer
- **Comms**: qam_mod qam_demod psk_mod psk_demod fsk_mod fsk_demod ofdm_mod ofdm_demod am_fm_mod am_fm_demod raised_cosine_filter timing_recovery carrier_recovery agc awgn_channel fading_channel network_channel crc_gen conv_encoder viterbi_decoder rs_encoder rs_decoder ber_counter udp_socket tcp_socket ldpc_polar_turbo_codec interleaver_scrambler mimo_beamformer adaptive_equalizer spread_spectrum_lora rf_frontend_impairments rf_mixer
- **Electrical / Batteries & Storage**: battery_pack soc_estimator supercapacitor fuel_cell bms_cell_balancer
- **Electrical / Power Converters**: dcdc_converter inverter_avg pll power_semiconductor npc_inverter_3level afe_rectifier mmc_converter
- **Electrical / Machines & Solar**: induction_motor pv_array mppt_controller synchronous_generator bldc_motor wind_turbine srm_motor synrm_motor linear_motor
- **Electrical / Circuit Elements**: elec_capacitor elec_inductor elec_resistor elec_voltage_source elec_current_source elec_diode elec_switch elec_transformer elec_rectifier elec_opamp
- **Electrical / Power Systems**: three_phase_source three_phase_load transmission_line power_meter thd_meter three_phase_transformer circuit_breaker grid_fault grid_forming_inverter statcom_filter
- **Robotics / Mobile Robots**: diff_drive mecanum_drive legged_locomotion
- **Robotics / Manipulators & Control**: kinematics_2dof kinematics_3dof_dh manipulator_jacobian arm_dynamics_2dof computed_torque_ctrl joint_trajectory inverse_kinematics rigid_body_tree impedance_ctrl admittance_ctrl operational_space_ctrl hybrid_force_pos_ctrl trajectory_optimizer
- **Robotics / Path Planning & Localization**: potential_field lidar_2d imu_sensor wheel_odometry landmark_trilateration occupancy_grid astar_planner rrt_planner ekf_slam amcl_localizer graph_slam behavior_tree force_torque_6axis rgbd_camera rtk_gps optical_flow tactile_array
- **Robotics / 3-D Geometry & Transforms**: quaternion_math se3_transform quat_slerp
- **Motorsport / Tires**: mf62_tire transient_tire ring_tire evolving_tire thermo_ring thermal_brush flexible_ring tire_fit race_tire_set tire_identification racing_thermal
- **Motorsport / Race Engineering**: race_strategy race_fuel race_telemetry race_lap_plan
- **Motorsport / Aerodynamics**: race_field race_aero_pack race_aero aero_wake
- **Motorsport / Vehicle Dynamics**: race_multibody race_brakes race_car_14dof race_car_26dof race_driver race_powertrain car_contact nearest_rivals
- **Motorsport / Suspension**: race_spring race_upright race_modes race_suspension
- **Motorsport / Track**: race_surface_grid
- **Motorsport / Virtual Test Rigs**: kc_rig seven_post eight_post
- **Motorsport / Track Environment**: race_track track_surface opencrg_track race_weather
- **Motorsport / Lap Time & Setup Optimization**: race_stint
- **Vehicle / Powertrain & Driveline**: gearbox clutch differential brake mapped_engine torque_converter automatic_transmission
- **Vehicle / Chassis & Body**: vehicle_longitudinal quarter_car vehicle_dual_track half_car full_car ackermann_bicycle pacejka_tire swerve_drive
- **Vehicle / Driver & Cycles**: driver_model drive_cycle pure_pursuit stanley_controller
- **Vehicle / Active Safety & ADAS**: abs_controller esc_controller acc_controller aeb_controller radar_sensor
- **Aerospace / Equations of Motion**: six_dof six_dof_quat six_dof_var_mass three_dof_body six_dof_ecef multirotor fixed_wing_uav evtol_tiltrotor helicopter_rotor
- **Aerospace / Aerodynamics & Air-Data**: incidence_airspeed dyn_pressure_mach aero_forces_moments body_wind_transform airspeed_converter
- **Aerospace / Environment**: isa_atmosphere wgs84_gravity dryden_turbulence wind_gust_shear geomagnetic_field orbital_j2 von_karman_turbulence sgp4_propagator sun_eclipse sun_moon_ephemeris third_body_gravity
- **Aerospace / Coordinate Frames**: lla_ecef ecef_ned eci_ecef dcm_transform kepler_cartesian
- **Aerospace / Propulsion, Sensors & GNC**: actuator_2nd_order rocket_nozzle rotor_propeller nav_sensors ahrs_filter pn_guidance turbofan_engine landing_gear l1_guidance tecs rocket_engine electric_thruster ramjet_scramjet avionics_nav_aid pitot_static_fault arinc429_bus mil1553_bus
- **Aerospace / Spacecraft**: reaction_wheel spacecraft_disturbance quat_attitude_ctrl magnetorquer star_tracker sun_sensor thruster_rcs lambert_solver cw_relative_motion ground_station control_moment_gyro bdot_controller rendezvous_docking atmospheric_reentry parachute_deployment terrain_optical_nav
- **Embedded / MCU Peripherals & PWM**: gpio_input gpio_output debouncer quad_encoder input_capture watchdog_timer hw_timer complementary_pwm svpwm inverter_driver
- **Embedded / Automotive & Industrial Buses**: can_pack can_unpack can_fd uavcan can_arbitrator can_e2e uart_framer lin_bus sent_protocol spi_i2c_framer byte_pack flexray_frame someip_frame modbus_frame j1939_pack j1939_unpack canopen
- **Embedded / Data Conversion & Fixed-Point**: adc_quantizer dac_reconstruct fixed_point
- **Embedded / Motor Control & FOC**: clarke_transform inv_clarke_transform park_transform inv_park_transform hall_decoder foc_observer
- **Finite Element / 1-D Structural & Thermal FEM**: fem_rod_1d fem_beam_euler fem_heat_1d
- **Finite Element / 2-D Continuum & Structural FEA**: fem_truss_2d fem_plane_stress_2d fem_modal_analysis
- **Finite Element / 3-D Structural & Nonlinear FEA**: fem_solid_3d fem_plate_shell fem_frame_2d fem_buckling fem_harmonic fem_nonlinear_structural fem_fatigue_fracture
- **Finite Element / Multi-Physics FEA (Thermal & EM)**: fem_heat_2d fem_electrostatic_2d fem_thermo_mechanical fem_piezoelectric fem_aeroelastic_fsi fem_magnetostatic_2d fem_joule_heating_2d fem_em_wave_2d
- **Finite Element / Acoustics, Fluids & Thermal FEA**: fem_acoustic_2d fem_navier_stokes_2d fem_darcy_flow_2d fem_thermal_3d_nl
- **Finite Element / Closed-Loop & Design Optimization FEA**: fem_field_probe fem_rom_craig_bampton fem_topology_opt
- **Physical / Translational & Rotational Mechanics**: mech_mass mech_spring mech_damper mech_inertia mech_gear mech_hard_stop mech_lugre_friction mech_planetary_gear mech_belt_pulley mech_rack_pinion mech_flexible_shaft mech_ground_contact
- **Physical / Thermal**: therm_mass therm_conduction therm_convection therm_radiation therm_heat_exchanger
- **Physical / Fluid**: fluid_tank fluid_pipe fluid_orifice fluid_pump fluid_relief_valve fluid_check_valve fluid_directional_valve fluid_control_valve fluid_compressor
- **Physical / Process & Benchmark Plants**: cstr inverted_pendulum ball_beam
- **Actuators / Hydraulic & Liquid Actuators**: hyd_double_acting_cyl hyd_single_acting_cyl hyd_servo_valve hyd_motor hyd_pump_accum
- **Actuators / Pneumatic & Gas Actuators**: pneu_double_acting_cyl pneu_prop_valve pneu_soft_muscle pneu_rotary_vane pneu_pressure_reg
- **Actuators / Electrical & Electromechanical Actuators**: elec_dc_motor elec_pmsm_motor elec_stepper_motor elec_solenoid_vca elec_ema_ballscrew
- **Actuators / Mechanical Joints**: mech_revolute_joint mech_prismatic_joint mech_cylindrical_joint mech_universal_joint mech_spherical_joint
- **Sinks**: scope display gauge lamp xy_graph openusd stop assertion check_bounds check_dynamic_bounds to_csv to_mat to_mdf to_parquet bode_plot histogram constellation eye_diagram nyquist_plot nichols_plot pole_zero_map spectrogram globe_orbit_viewer heatmap_surface_sink
- **FMU**: fmi2 fmi3
- **Scripting**: python rust_block
- **Modelica**: modelica
- **JSBSim**: jsbsim
- **PX4**: px4_sitl
- **ROS2**: ros2_node ros2_container ros2_dds_pub ros2_dds_sub ros2_mcap_reader ros2_mcap_writer

## 6. The everyday blocks

Parameter keys with their defaults. Ports are in → out; the number is the port.

**Sources** (no inputs, one output)

| Type | Parameters |
|---|---|
| `constant` | `value` 1 |
| `step` | `time` 1, `initial` 0, `final` 1 |
| `sine` | `amplitude` 1, `frequency` 1 (Hz), `phase` 0 (rad), `bias` 0 |
| `ramp` | `slope` 1, `start` 0 |
| `pulse` | `amplitude` 1, `period` 2, `duty` 50 (%), `delay` 0 |
| `chirp` | `amplitude` 1, `f0` 0.1, `f1` 2 (Hz), `t1` 10, `phase` 0 |
| Signal generator | `waveform` (`sine`, `square`, `triangle`, `sawtooth`), `amplitude`, `frequency`, `offset` |
| `white_noise` | `power` 0.1, `ts` 0.1, `seed` 1 |
| `uniform_random`, `random_number` | `min`, `max` or `mean`, `variance`; `ts`, `seed` |
| `repeating_sequence` | `times` `"0 0.5 1"`, `values` `"0 1 0"` |
| `from_csv` | `times`, `values` (lists), `interp` (`linear`, `flat`, `cubic`), `extrap` (`clip`, `linear`) |
| `clock` | none: outputs the time |

**Math and logic**

| Type | Ports | Parameters |
|---|---|---|
| `gain` | 1 → 1 | `k` 1 |
| `sum` | per sign → 1 | `signs` `"+-"` |
| `product` | 2 → 1 | none |
| `divide` | per operator → 1 | `ops` `"*/"`, `div_zero` (`error`, `clamp`) |
| `bias`, `abs` | 1 → 1 | `bias` 1; none |
| `function` | 1 → 1 | `fn`: `sin`, `cos`, `tan`, `exp`, `ln`, `sqrt`, `abs`, `square` |
| `trig_function` | 1 → 1 | `op`: `sin` … `atanh` |
| `math2` | 2 → 1 | `op`: `pow`, `atan2`, `hypot`, `mod`, `rem` |
| `expression` | `inputs` → 1 | `inputs` 1, `expr` `"sin(u1)"`: a formula in `u1`…, `t`, `pi`, with `+ - * / ^` and `?:` |
| `polynomial` | 1 → 1 | `coeffs` `"1 0 0"` |
| `minmax` | `inputs` → 1 | `op` (`min`, `max`), `inputs` 2 |
| `saturation` | 1 → 1 | `min` −1, `max` 1 |
| `relational` | 2 → 1 | `op`: `>=`, `>`, `<=`, `<`, `==`, `!=` |
| Compare to constant | 1 → 1 | `op` as above, `c` 0 |
| `logical` | `inputs` → 1 | `op`: `AND`, `OR`, `NAND`, `NOR`, `XOR`, `NXOR`, `NOT`; `inputs` 2 |

**Dynamics**

| Type | Ports | Parameters |
|---|---|---|
| `integrator` | 1 → 1 | `initial` 0 |
| `integrator_limited` | 1 → 1 | `initial`, `lower` −1, `upper` 1 |
| `integrator_reset` | u, reset, x0 → y, saturated | `reset` (`rising`, `falling`, `either`, `level`), `initial`, `limits` |
| `integrator_2nd` | acceleration → position, velocity | `x0`, `v0` |
| `derivative` | 1 → 1 | none; amplifies noise: prefer a filtered form |
| `transfer_fn` | 1 → 1 | `num` `"1"`, `den` `"1 1"` |
| `zero_pole` | 1 → 1 | `zeros` `""`, `poles` `"-1"`, `gain` 1 |
| `state_space` | columns of `b` → rows of `c` | `a`, `b`, `c`, `d`, `x0` |
| `pid` | error → command | `kp` 1, `ki` 0, `kd` 0, `n` 100 (derivative filter), `limits` `""` |
| `transport_delay` | 1 → 1 | `delay` 1, `initial` 0 |
| `variable_delay` | u, delay → y | `max_delay` 10, `initial` 0 |

**Discrete** (all with `ts`, 0.1 by default)

| Type | Parameters |
|---|---|
| `unit_delay` | `initial` 0 |
| `zero_order_hold`, `first_order_hold` | `ts` only |
| `memory` | `initial` 0: the value one solver step earlier, no `ts` |
| `discrete_integrator` | `method` (`forward_euler`, `backward_euler`, `trapezoidal`), `initial`, `limits` |
| `discrete_transfer_fn` | `num` `"1"`, `den` `"1 -0.5"`: powers of z, highest first |
| `discrete_pid` | as `pid`, with `ts` |
| `rate_transition` | `mode` (`zoh`, `unit_delay`), `initial` |

**Nonlinear, routing and lookup**

| Type | Ports | Parameters |
|---|---|---|
| `rate_limiter` | 1 → 1 | `rising` 1, `falling` −1, `initial` 0 |
| `dead_zone` | 1 → 1 | `start` −0.5, `end` 0.5 |
| `relay` | 1 → 1 | `on_point` 0.5, `off_point` −0.5, `on_val` 1, `off_val` 0, `initial` (`off`, `on`) |
| `quantizer`, `backlash` | 1 → 1 | `interval` 0.5; `width` 1, `initial` 0 |
| `switch` | 0 passed when true, 1 control, 2 passed when false → 1 | `criteria` (`"u2 >= threshold"`, `"u2 > threshold"`, `"u2 != 0"`), `threshold` 0 |
| `multiport_switch` | 0 selector (counts from 1), then the data inputs → 1 | `inputs` 3, `out_of_range` (`error`, `clamp`) |
| `mux` / `demux` | `inputs` → vector / vector → `outputs` | `inputs` 2 / `outputs` 2 |
| `selector` | vector → 1 | `index` 1 (counts from 1) |
| `goto` / `from` | 1 → none / none → 1 | `tag` `"A"`: a wire without a line, matched by tag |
| `sample_hold` | u, trigger → 1 | `mode` (`rising`, `falling`, `either`, `level`), `initial` |
| `lookup_1d` | 1 → 1 | `breakpoints` `"-1 0 1"`, `table` `"-1 0 1"`, `interp` (`linear`, `flat`, `cubic`), `extrap` (`clip`, `linear`) |
| `lookup_2d` | row, column → 1 | `rows`, `cols`, `table` `"0 1; 2 3"`, `interp` (`bilinear`, `flat`), `extrap` |

**Control** (beyond `pid`)

| Type | Ports | Parameters |
|---|---|---|
| `pid_2dof` | 0 reference, 1 measurement → command | `kp`, `ki`, `kd`, `n`, `b` (set-point weight), `c`, `kb` |
| `lead_lag` | 1 → 1 | `gain` 1, `tau_z` 0.5, `tau_p` 0.1 |
| `notch_filter` | 1 → 1 | `wn` 10 (rad/s), `zeta_z` 0.05, `zeta_p` 0.5 |
| `lti_system` | 1 → 1 | `domain` (`continuous`, `discrete`), `form` (`tf`, `zpk`), `num`, `den`, `gain`, `ts` |
| `step_info` | y → rise time, overshoot %, settling time | `y_init` 0, `y_final` 1, `tol_pct` 2 |
| `performance_index` | error, reset → IAE, ISE, ITAE, ITSE | `t_start` 0 |

For a block beyond these (an observer, an MPC, a motor, a tyre), read its entry with
`detail: "full"` and open the built-in example of its category (section 10).

## 7. Physical-domain blocks are signal-flow blocks

No category has physical connectors that carry effort and flow together. Every port
is an input or an output with one number, and **a physical connection is two wires,
one in each direction**. (Acausal modelling exists inside a Modelica block: the
`files-and-cosimulation` skill.)

**Physical** (mechanics, thermal, fluid)

- *Storage* blocks (mass, inertia, thermal mass, tank) add up what flows into them
  and output their state. A `mech_mass` takes forces `F1`, `F2` and outputs position,
  velocity and acceleration; a `therm_mass` takes heat flows and outputs temperature;
  a `fluid_tank` takes volume flows and outputs level and pressure.
- *Connecting* blocks (spring, damper, friction, gear, conduction, convection, pipe,
  orifice, pump, valve) read the states of the two things they join and output what
  passes between them. A `mech_spring` takes positions `x1`, `x2`; a `mech_damper`
  takes velocities `v1`, `v2`; both output a force.
- **The sign rule**: a connecting block outputs the force, heat flow or volume flow
  on its side 2. Add it to the storage block on side 2 and subtract it from the one on
  side 1 (through a `sum`, or a `gain` of −1).
- An unwired side reads 0: a fixed wall, a body at rest, a reference temperature.
- A mass on a spring and a damper to a wall: the mass's position (output 0) to the
  spring's `x2` (input 1), its velocity (output 1) to the damper's `v2` (input 1); the
  two forces, added by a `sum` with signs `"++"`, to one force input of the mass, and
  the applied force to the other. The built-in example *Mass-Spring-Damper Step
  Response …* is exactly this.
- Loops through storage blocks are not algebraic loops. Contact, LuGre friction and
  relief valves are stiff: use a small step or an implicit solver (`list_solvers`).

**Electrical**

- Power moves as a voltage one way and a current the other. A Capacitor
  (`elec_capacitor`) is a *node*: it adds the currents on its signed ports and outputs
  the node voltage. Every other circuit element is a *branch*: it reads the voltages
  on its two sides and outputs the current from side 1 to side 2. That current goes to
  a minus port of the capacitor on side 1 and a plus port of the one on side 2.
- Every node needs a capacitor, an ideal source or ground. A node where only resistors,
  diodes or switches meet gets a small capacitor (about 1 nF) and a stiff solver, or
  the elements in series are merged into one block.
- Battery current is positive on discharge. Converter models are averaged (no
  switching ripple) and run with steps far longer than a switching period.

**Vehicle, actuators, aerospace**

- Vehicle: torque flows down the driveline and speed flows back up. A `gearbox` takes
  input torque and output speed, and returns output torque and input speed.
- Hydraulics and pneumatics: valve flows go to the cylinder, cylinder pressures come
  back to the valve.
- Aerospace: the equations-of-motion blocks take forces and moments and output the
  state; frames and units are per block (body axes, NED, degrees or radians): read
  each port's description.

**Finite Element**

- Each block solves one field problem (a beam, a plate, heat conduction, a magnetic
  circuit) on a built-in parametric geometry, chosen and sized by its parameters;
  seven of them can take a mesh file instead (the `files-and-cosimulation` skill).
- The inputs add to the loads or sources set in the parameters; the outputs are
  scalars (peak stress, tip deflection, peak temperature, safety factor) and wire to a
  Scope or a controller like any signal. The field itself is shown in the web
  application only.
- An analysis mode parameter chooses static (re-solved each step), dynamic (inertia
  integrated implicitly), or, on some blocks, continuous states for the solver.
- Keep the mesh-density parameters modest: the cost grows quickly with them.

## 8. Subsystems, conditions and state machines

- **`subsystem`** embeds another diagram. The child's `inport` blocks are its inputs
  and its `outport` blocks its outputs, ordered by their `port` parameter (which
  counts from 1: `port` 1 is the subsystem's port 0).
  - The child is either a saved simulation (`diagram`: its id) or an inline diagram in
    `graph`: `{ "nodes": [{ "id", "type", "label", "params", "position": { "x", "y" } }],
    "edges": [{ "id", "source", "sourcePort", "target", "targetPort" }] }`.
  - `input_names` and `output_names` (one name per line) are the block's ports. The
    tools fill them from the child when the block is added or its child is set: the
    labels of the child's inports and outports in `port` order, `In 2` or `Out 1` for
    one without a label. They are not refreshed when the child changes later: set
    `diagram` (or `graph`) again, or the lists themselves.
  - A `diagram` id the account does not have is refused when the block is added.
  - A Scope inside the child keeps recording, named *subsystem label / scope label*.
  - There is no tool for grouping existing blocks into a subsystem: build the child
    as its own simulation and reference it, or keep the diagram flat and use
    `clone_simulation_blocks` for repeated parts.
- `enabled_subsystem` and `triggered_subsystem` are not containers. Each evaluates an
  expression (`expr`, in `u` and `t`) while its second input is above 0, or on an edge
  of it, and holds its output otherwise.
- `if_block` and `switch_case` output enable flags (1 or 0) for their branches; use
  them as the enable of enabled subsystems or as the control of a `switch`.
- `state_chart` takes its machine as text in `chart` (states with entry, during and
  exit actions, guarded transitions, `after(…)` timers), with `inputs` and `outputs`
  counts; its last output is the number of the active state.
  `state_transition_table`, `truth_table` and `test_sequence` are tabular forms. Read
  the full entry and the State Machines examples before writing one.

## 9. Custom computation

- **`expression`**: one formula, no state. The first choice for arithmetic that would
  take several math blocks.
- **`python`**: a sandboxed function with any number of inputs and outputs, and
  optional state. `inputs`, `outputs` (0 to 16), `code`, and:
  - `def output(t, u, state)` returns the output: a number for one output, a list for
    several. `u` is the list of inputs.
  - `ts` above 0 with `def update(t, dt, u, state)`, which returns the new state,
    gives a sampled block; `initial_state` (a Python expression) or `def init()`
    gives the first state.
  - `x0` (the initial values) with `def derivative(t, u, x)` gives continuous states
    integrated by the solver; `output` then receives `x` as its third argument.
  - The code imports what it uses (`import math`).
  - `feedthrough`: `"none"` when the output does not use `u` directly, which lets the
    block break an algebraic loop.
  - It is slower than native blocks: use it for what blocks cannot express.
- Modelica models, FMUs and compiled Rust blocks: the `files-and-cosimulation` skill.

## 10. The built-in examples are the pattern library

About 190 examples, at least one per category, show the blocks wired and working.

- `list_simulations` with `scope: "examples"` lists them; add `query` with a block
  type, a block's label or a topic to narrow it. They sit in folders named
  *Examples / category*.
- `get_simulation` shows an example's blocks, parameters and wires: the quickest way
  to learn how an unfamiliar block is fed and what follows it.
- `run_simulation` runs one as it is, or with `parameters` and `settings` changed for
  that run. An example cannot be edited: `duplicate_simulation` makes a copy that can.
- Four examples need a file that the account must supply (data files, an FMU, PX4,
  ROS 2) and do not run as they come.

## 11. Names that are guessed wrong

| Not a type | The type |
|---|---|
| `zoh` | `zero_order_hold` |
| `tf`, `transfer_function` | `transfer_fn` |
| `first_order`, `lowpass` | `transfer_fn` with `den` `"T 1"`; or a filter from DSP |
| `math_function`, `trig` | `function`, `trig_function` |
| `python_script` | `python` |
| `csv_sink`, `from_file` | `to_csv`, `csv_file` |
| `limiter`, `clamp` | `saturation` |
| `delay` | `transport_delay` (continuous), `unit_delay` or `integer_delay` (sampled) |
| `comparator` | `relational`, or Compare to constant |
| `noise` | `white_noise`, `random_number`, `uniform_random` |

An unknown type is refused with suggestions (*Did you mean …*). Take the suggestion
only after `get_block` confirms that it is the block meant.
