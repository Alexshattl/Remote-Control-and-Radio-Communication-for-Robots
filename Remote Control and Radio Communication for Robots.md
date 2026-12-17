Remote Control and Radio Communication for Robots 

# Remote Control and Radio Communication for Robots 

Control schemes, communication architecture, radio principles, circuits and applications December 2026 

## **1. Introduction** 

A **remote control system** lets a human operator command a robot that is not physically next to them. The operator sends commands through a communication link, and the robot executes them using its own actuators and low-level controllers. In most useful systems information also flows back (video, sensor readings, robot state and sometimes forces) so the operator can understand what is happening and correct the robot's behaviour. 

Remote control is used wherever a person should not, cannot or does not want to be physically present: bomb disposal and firefighting, nuclear decommissioning, subsea and pipeline inspection, planetary exploration, remote surgery, agricultural and warehouse vehicles, and drones. The term **teleoperation** is normally used for the more demanding case in which the operator controls the robot's motion continuously and in real time. 

This document presents the main building blocks, the four typical control schemes (with block diagrams), the communication architecture and the key design challenges. It then looks at the radio technology that carries these links: the principles of radio communication, ten widely used radio circuits with worked calculations, and the radio applications found on modern robots. 

## **2. Main building blocks** 

- **Operator interface:** joystick, gamepad, keyboard, touch screen, 3D mouse, haptic master arm, exoskeleton, or a VR headset with hand tracking. 

- **Communication link:** radio (2.4 GHz, 868/915 MHz), Wi-Fi, 4G/5G cellular, satellite, or a physical tether (copper or optical fibre, common in underwater robots). 

- **Robot-side controller:** an onboard computer plus real-time controllers that turn commands into motor currents and guarantee fast, stable motion. 

- **Sensors and feedback:** cameras, microphones, lidar, force/torque sensors, encoders, IMU, GPS, battery and status telemetry. 

- **Safety layer:** emergency stop, heartbeat and watchdog timer, speed and workspace limits, and a defined behaviour when the link is lost. 

Page 1 

Remote Control and Radio Communication for Robots 

## **3. Typical control schemes** 

The schemes below differ in how much autonomy the robot has and in which signals travel over the link. They form a continuum, from “the operator does everything” to “the robot does everything and the operator supervises”. 

#### **3.1 Direct (open-loop) remote control** 



<!-- Start of picture text -->
Commands (one way only)<br>Operator RC transmitterJoystick / Radio link2.4 GHz ESC / driversReceiver + (actuators)Robot<br>Visual feedback: the operator watches the robot (line of sight)<br><!-- End of picture text -->

_Figure 1. Direct remote control: the operator closes the loop by watching the robot._ 

This is the simplest scheme. Stick positions are encoded, sent by radio, decoded by the receiver and converted into motor or servo commands. There is no electronic feedback to the operator: the loop is closed by the person's own eyes (line of sight). The mapping is usually **rate control** : stick deflection sets speed, not position. 

- **Advantages:** cheap, very low latency, robust and simple to certify. 

- **Limits:** needs line of sight, no autonomy, performance depends on operator skill, and range is limited by the radio. 

- **Examples:** RC cars, hobby drones and model aircraft, simple tracked crawlers. 

#### **3.2 Teleoperation with sensor feedback** 



<!-- Start of picture text -->
Commands →<br>Control Comm, link Robot<br>interface (latency) controller<br>Human Robot<br>operator<br>Display / Comm. link Sensors /<br>HMI (latency) cameras<br> Feedback: video, telemetry<br><!-- End of picture text -->

_Figure 2. Teleoperation with sensor feedback: commands go out, video and telemetry come back._ 

Cameras and sensors on the robot send video and telemetry back to a display, so the operator can work beyond line of sight. The human remains the controller in the loop: sees, decides and corrects. The robot's local controller still handles low-level motion (speed loops, stabilisation), so the link only needs to carry higher-level commands such as target velocity or position. The main enemy is **latency** : the sum of command delay, video encoding and decoding, and network transit. As a rule of thumb, below about 100–150 ms the operation feels natural, while above roughly 300 ms operators tend to slow down and work in a “move and wait” style. Typical mitigations are predictive displays, speed limiting and assisted driving (obstacle avoidance). 

- **Examples:** inspection crawlers, bomb-disposal (EOD) robots, underwater ROVs, FPV drones. 

Page 2 

Remote Control and Radio Communication for Robots 

#### **3.3 Bilateral (haptic) teleoperation** 



<!-- Start of picture text -->
Bilateral controller (delay affects stability)<br><!-- End of picture text -->



<!-- Start of picture text -->
x, v x, v x, v x, ν<br>Master Comm.<br>Slave Environment<br>Operator device)(haptic channel(delay) robot / object<br>F F F<br>x, v : position / velocity command (forward)<br>F : force feedback (backward)<br><!-- End of picture text -->

_Figure 3. Bilateral teleoperation: position/velocity forward, force feedback backward._ 

A master device and a slave robot exchange position and velocity (x, v) in the forward direction and force (F) in the backward direction, so the operator literally feels what the robot touches. This improves dexterity in contact tasks such as insertion or palpation. Common architectures are position–position, position–force and the four-channel scheme (Lawrence). 

Because the force loop is closed through the communication channel, delay can make the system unstable. Passivity-based control and **wave variables** restore stability at the cost of some transparency. Haptic loops typically run at around 1 kHz and need low, steady latency. Motion scaling (for example 5:1) allows micro-manipulation. 

- **Examples:** robotic surgery, micro-assembly, nuclear glove-box manipulation, space robot arms with force reflection. 

#### **3.4 Supervisory control (shared autonomy)** 



<!-- Start of picture text -->
Link<br>Supervisory Onboard<br>Operator interface (low bandwidth, planner<br>intermittent)<br>Fast local control loop (ms) setpoints<br>Goals, waypoints, tasks commands<br>Robot + Local<br>Status, telemetry, images sensors controller<br>sensors<br>Between operator updates,<br>the robot acts autonomously.<br><!-- End of picture text -->

_Figure 4. Supervisory control: the operator sets goals, the robot closes the fast loops itself._ 

Instead of continuous motion, the operator specifies **goals** (“go to this waypoint”, “grasp that object”, “inspect this area”). An onboard planner and a fast local control loop do the work and report back their status. The link needs little bandwidth and tolerates long delays and interruptions. 

Page 3 

Remote Control and Radio Communication for Robots 

This is how planetary rovers work: the one-way light time between Earth and Mars ranges from roughly 3 to 22 minutes. 

The operator becomes a supervisor who plans, monitors, intervenes and takes over when needed. Two common variants are **shared control** (the robot blends the operator's input with autonomous assistance such as collision avoidance) and **traded control** (switching between manual and autonomous modes). Both depend on reliable onboard perception and good diagnostics. 

- **Examples:** Mars rovers, UAV waypoint missions, AGV/AMR fleets, inspection robots with autonomous routes. 

#### **3.5 Comparison of the schemes** 

|**Scheme**|**Autonomy**|**Bandwidth**|**Delay**<br>**tolerance**|**Typical uses**|
|---|---|---|---|---|
|Direct remote<br>control|Very low|Very low (kbit/s)|Low|Hobby drones and RC vehicles,<br>small robots in sight|
|Teleoperation<br>with feedback|Low|Medium to high<br>(video)|Low to<br>medium|Inspection robots, EOD,<br>underwater ROVs|
|Bilateral / haptic|Low|High, ~1 kHz force<br>loop|Very low<br>(unless special<br>control is<br>used)|Surgery, micro-manipulation,<br>nuclear handling|
|Supervisory|High|Low, intermittent|High|Planetary rovers, UAV missions,<br>AGV fleets, long-delay links|



_Table 1. Comparison of the four typical schemes._ 

#### **3.6 Common techniques** 

- **Rate vs. position mapping:** rate control suits large workspaces; position control suits precise, small-range work. 

- **Clutching (indexing):** disengage the master, reposition it and re-engage, to reach beyond the master's workspace. 

- **Motion and force scaling:** amplify or reduce the operator's movements and forces to match the task. 

- **Virtual fixtures:** software guides that constrain or assist motion (for example along a line or around a forbidden zone). 

- **Predictive displays:** a model of the robot (such as a Smith predictor) shows the expected result of a command before the delayed feedback arrives. 

- **Assisted driving:** automatic obstacle avoidance, speed limits and stabilisation blended with the operator's input. 

Page 4 

Remote Control and Radio Communication for Robots 

## **4. Communication architecture** 



<!-- Start of picture text -->
Operator station Network / link Robot (on board)<br>Wi-Fi· 4G/5G· radio· satellite<br>Joystick / gamepad / Control channel Onboard computer<br>master device low latency (planning, ROS)<br>Video stream<br>Video display high bandwidth Cameras / sensors<br>Telemetry Real-time controller<br>Status panel (HMI) status, battery + motor drives<br>Ssal   -d . a o . a    a oss<br><!-- End of picture text -->

_Figure 5. Typical communication architecture of a remotely controlled robot._ 

A typical system separates three logical channels with very different requirements, plus an independent safety layer: 

- **Control channel:** small packets (tens of bytes) sent 20–1000 times per second. It needs low latency and low jitter. UDP or dedicated radio protocols are common, and a late packet is usually better dropped than delivered. 

- **Video channel:** the largest bandwidth consumer (often 1–20 Mbit/s), encoded with H.264/H.265 and sent with WebRTC or RTSP, ideally with adaptive bitrate. Aim for a glassto-glass latency below about 150 ms. 

- **Telemetry channel:** robot state, battery, diagnostics and logs at a low rate, using for example MQTT, MAVLink or ROS 2 topics (DDS). 

- **Safety layer:** a heartbeat from the operator station, a watchdog on the robot and an emergency stop that works independently of the main software. 

Typical link options and their rough characteristics: 

- **Dedicated RC radio** (2.4 GHz, 868/915 MHz; for example ExpressLRS or Crossfire): long range and very low latency, limited data. 

- **Wi-Fi:** high bandwidth over tens to a few hundred metres; sensitive to interference and roaming. 

- **4G/5G cellular:** wide coverage, but latency and jitter vary; private 5G networks can offer around 10–20 ms in factories and ports. 

- **Satellite:** geostationary links add roughly 500–600 ms round trip; low-Earth-orbit constellations typically add a few tens of milliseconds. 

- **Tether (copper or fibre):** reliable and high bandwidth, standard for underwater and nuclear applications. 

Page 5 

Remote Control and Radio Communication for Robots 

## **5. Key challenges** 

- **Latency and jitter:** variable delay is often worse than constant delay because the operator cannot adapt to it. Measure end-to-end latency, including video encoding. 

- **Limited bandwidth:** adapt video quality, use compression and prioritise the control channel with QoS. 

- **Stability under delay:** closed force loops need passivity or wave-variable techniques; visual loops need speed limits or autonomy. 

- **Situational awareness:** a narrow camera view with no depth or touch makes operators miss obstacles. Use several cameras, 3D or map views and clear status indicators. 

- **Safety:** if no valid command arrives within a short window (for example 200–500 ms), the robot should stop or enter a fail-safe state. Keep a hardware emergency stop independent of software (see ISO 13850). 

- **Cybersecurity:** authenticate operators, encrypt the link (TLS/DTLS or a VPN), log commands and keep software updated. Remote control of physical machines is a highimpact target. 

## **6. Design checklist** 

1. Define the task and the maximum acceptable delay. 

2. Choose the autonomy level (direct, teleoperation, haptic or supervisory). 

3. Select the link with margin, and plan a fallback link. 

4. Separate control, video and telemetry channels and prioritise control. 

5. Keep fast control loops on the robot, not across the network. 

6. Define a safe state for link loss and test it. 

7. Test with emulated latency, jitter and packet loss before field trials. 

8. Train operators and provide clear indicators of link quality. 

Page 6 

Remote Control and Radio Communication for Robots 

## **7. Principles of radio communication** 

Chapters 7 to 11 cover the radio layer in depth. Every link described in chapters 2 to 6, from a hobby 2.4 GHz receiver to a satellite or cellular connection, rests on the principles, circuits and calculations that follow. 

Radio communication moves information by turning it into an electromagnetic wave that travels through space without wires. The wave is made by an alternating current in an antenna, and any other antenna the wave reaches has a tiny matching current induced in it. 

Speech and music are far too low in frequency to radiate efficiently. The audio is therefore placed on a high-frequency carrier wave. The receiver picks that carrier out of the air and removes the audio from it again. 

The frequency f and wavelength λ of a radio wave are linked by the speed of light c ≈ 299 792 458 m/s: λ = c / f. The wavelength decides how long antennas must be and how the wave travels. The table lists common bands. 

|**Service**|**Frequency**|**Wavelength**|
|---|---|---|
|AM medium wave broadcasting (Europe)|531 – 1602 kHz|564 – 187 m|
|Amateur 40 m band|7.0 – 7.2 MHz|42.8 – 41.6 m|
|FM broadcasting|87.5 – 108 MHz|3.43 – 2.78 m|
|Aircraft voice band|118 – 137 MHz|2.54 – 2.19 m|
|Wi-Fi (2.4 GHz band)|2.4 – 2.48 GHz|about 12.5 cm|



#### **7.1 The radio link** 

A transmitter chain generates the carrier, modulates it with the audio, amplifies it and feeds it to an antenna. A receiver chain reverses the process: the antenna catches a tiny part of the wave, a tuner selects one station, and a detector recovers the audio for the speaker. 



<!-- Start of picture text -->
Transmitter<br>Microphone Modulator RF amplifier Antenna<br>audio signal carrier + audio boosts power radiates wave<br>radio wave<br>Receiver<br>Speaker Detector Tuner Antenna<br>sno punos recovers audio selects station catches wave<br><!-- End of picture text -->

_Figure 6. Block diagram of a complete radio link: transmitter (top) and receiver (bottom)._ 

Page 7 

Remote Control and Radio Communication for Robots 

#### **7.2 Modulation** 

Modulation attaches the audio to the carrier. In amplitude modulation (AM) the audio changes the height of the carrier. In frequency modulation (FM) the audio changes the frequency, so the wave bunches up and stretches out while its height stays constant. 



<!-- Start of picture text -->
Audio signal<br>Carrier<br>envelope = audio<br>AM: amplitude varies<br>FM: frequency varies<br><!-- End of picture text -->

_Figure 7. Audio signal, carrier, AM wave with its envelope, and FM wave._ 

Worked calculations for the basic quantities: 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Wavelength at 1 MHz (AM band)|λ = c / f|**300 m**|
|Wavelength at 7.1 MHz (40 m<br>band)|λ = c / f|**42.2 m**|
|Wavelength at 100 MHz (FM band)|λ = c / f|**3 m**|
|Carrier amplitude (Vmax = 14 V,<br>Vmin = 6 V)|Vc = (Vmax + Vmin) / 2|**10 V**|
|Audio amplitude|Vm = (Vmax − Vmin) / 2|**4 V**|
|AM modulation depth|m = Vm / Vc|**0.4  (40 %)**|
|Total AM power, carrier Pc = 1000<br>W|Pt = Pc (1 + m²/2)|**1080 W**|
|Power in both sidebands|Pt − Pc|**80 W  (7.4 % of**<br>**total)**|
|AM bandwidth for 5 kHz audio|B = 2 · fm|**10 kHz**|
|Free-space path loss, 10 km at 100<br>MHz|FSPL = 32.44 + 20·log10(d_km) + 20·log10(f_MHz)|**92.4 dB**|



Only the sidebands carry information, so at 40 % modulation just 7.4 % of the transmitted power is useful audio. This is why broadcasters try to modulate as deeply as possible without exceeding 100 %, and why FM and single-sideband methods were developed. 

Page 8 

Remote Control and Radio Communication for Robots 

#### **7.3 The simplest receiver: the crystal radio** 

The crystal radio needs no battery because the antenna supplies all the power. It has three stages: 

- An LC tuned circuit. The coil L and the variable capacitor C1 resonate at one frequency, which selects the station. 

- A diode detector. It passes only half of each carrier cycle, so the audio envelope can be recovered. 

- A filter capacitor C2 and an earphone. C2 shorts the leftover carrier to ground, and the earphone turns the audio current into sound. 

|Antenna|
|---|
|Diode|
|_Figure 8. Crystal radio receiver: tuned circuit, diode detector, filter and earph_<br>ith L = 250 µH and C1 variable between 40 and 400 pF, the receiver covers th<br>and:<br>W<br>C1<br>Earphone|
|**Quantity**<br>**Formula**<br>**Result**|
|Lowest frequency (C1 = 400 pF)<br>f = 1 / (2π√(LC))<br>**503 kHz**|
|Highest frequency (C1 = 40 pF)<br>f = 1 / (2π√(LC))<br>**1.59 MHz**|
|C1 needed to receive 1 MHz<br>C = 1 / ((2πf)² · L)<br>**101 pF**|



_Figure 8. Crystal radio receiver: tuned circuit, diode detector, filter and earphone._ 

With L = 250 µH and C1 variable between 40 and 400 pF, the receiver covers the AM broadcast band: 

Page 9 

Remote Control and Radio Communication for Robots 

## **8. Ten common radio circuits with calculations** 

Each circuit below has a short description, a schematic, the given values and a step-by-step calculation. All numbers come from the formulas shown and are ideal textbook values. Real components have tolerances, losses and stray capacitance, so a built circuit normally needs trimming. 

#### **8.1 LC tuned circuit (resonant selector)** 

Every receiver and transmitter starts with a resonant circuit. A coil and a capacitor exchange energy at one natural frequency, so the circuit responds strongly there and weakly everywhere else. It is the station selector in a radio and the frequency-setting element in an oscillator. 



<!-- Start of picture text -->
o Vout<br>Vs c<br>r (coil loss)<br>—W<br><!-- End of picture text -->

_Figure 9. Parallel LC tuned circuit with coil loss resistance r._ 

**Given:** L = 250 µH; target f0 = 1 MHz; coil series resistance r = 10 Ω. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Capacitance for resonance|C = 1 / ((2πf0)² · L)|**101 pF**|
|Coil reactance at f0|XL = 2π · f0· L|**1.57 kΩ**|
|Quality factor|Q = XL/ r|**157**|
|−3 dB bandwidth|B = f0/ Q|**6.37 kHz**|
|Dynamic (parallel) resistance|Rp = Q · XL|**247 kΩ**|



**Note:** A 6.4 kHz bandwidth fits inside the 9 kHz channel spacing used for AM broadcasting in Europe, so adjacent stations are rejected. A higher Q gives better selectivity but would also cut the higher audio frequencies. 

Page 10 

Remote Control and Radio Communication for Robots 

#### **8.2 Colpitts oscillator (LC carrier generator)** 

A transistor amplifier plus a tuned circuit whose capacitor is split into C1 and C2. The tap between them feeds a fraction of the signal back to the transistor, which sustains oscillation at the tank frequency. It is the classic variable-frequency oscillator in receivers and transmitters. 



<!-- Start of picture text -->
+Vcc<br>Q1<br>C1<br>C2= Re<br><!-- End of picture text -->

_Figure 10. Colpitts oscillator (common-collector form, bias network omitted)._ 

**Given:** L = 10 µH; C1 = C2 = 100 pF. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Series combination of C1 and C2|Ceq = C1·C2 / (C1 + C2)|**50 pF**|
|Oscillation frequency|f0 = 1 / (2π√(L · Ceq))|**7.12 MHz**|
|Feedback fraction|C1 / (C1 + C2)|**0.5**|
|Minimum loop gain to start|Av ≥ C2 / C1|**1  (use 3 to 5 in practice)**|



**Note:** Bias resistors are omitted from the drawing for clarity. Choosing a smaller C2 than C1 raises the voltage fed back; the ratio sets how easily the circuit starts and how clean the waveform is. 

Page 11 

Remote Control and Radio Communication for Robots 

#### **8.3 Pierce crystal oscillator (stable reference)** 

A quartz crystal replaces the coil. Its mechanical resonance is extremely sharp and stable, so the frequency drifts only a few parts per million. The inverter provides gain, the crystal sets the frequency, and C1 and C2 form the load capacitance the crystal was cut for. 



<!-- Start of picture text -->
Y1 10 MHz<br>HOH<br>o clock out<br>W<br>Rf 1 MΩ<br>C1 30 pF C2 30 pF<br><!-- End of picture text -->

_Figure 11. Pierce crystal oscillator._ 

**Given:** crystal fs = 10 MHz, specified load CL = 18 pF; motional Cm = 15 fF, shunt C0 = 4 pF, Rm = 25 Ω; stray capacitance Cstray = 3 pF. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Load capacitors C1 = C2|C1 = C2 = 2 · (CL − Cstray)|**30 pF**|
|Frequency pulled above fs|Δf = fs · Cm / (2 (C0 + CL))|**3.41 kHz**|
|Operating frequency|fL = fs + Δf|**10.003409 MHz**|
|Motional inductance|Lm = 1 / ((2πfs)² · Cm)|**16.9 mH**|
|Crystal quality factor|Q = 1 / (2π · fs · Cm · Rm)|**42,441**|
|Stability of ±20 ppm|Δf = 10 MHz × 20·10⁻⁶|**± 200 Hz**|



**Note:** Compare the crystal Q of about 42 000 with the Q of about 150 for an LC coil. That difference is why every digital radio and synthesizer uses a crystal as its reference. 

Page 12 

Remote Control and Radio Communication for Robots 

#### **8.4 Class C RF power amplifier** 

The transistor conducts for less than half of each RF cycle and delivers short current pulses into a tuned tank, which turns them back into a clean sine wave. Because the transistor is off most of the time, efficiency is far higher than in a linear amplifier. It is used in FM and CW transmitters where the signal amplitude does not need to be preserved. 



<!-- Start of picture text -->
+24 V<br>RFC<br>Cout<br>C tank 3L tank<br>RL (antenna)<br>8= Q1<br>RF in RFC<br><!-- End of picture text -->

_Figure 12. Class C RF power amplifier with tuned collector tank and output coupling._ 

**Given:** Vcc = 24 V, saturation drop Vsat = 2 V; output power 10 W at 7.1 MHz; conduction halfangle θ = 60° (120° total); loaded tank Q = 10. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Peak collector swing|Vpk = Vcc − Vsat|**22 V**|
|Load resistance seen by collector|Rp = Vpk² / (2 · Pout)|**24.2 Ω**|
|Ideal efficiency at θ = 60°|η = (θ − sinθ·cosθ) / (2(sinθ − θ·cosθ))|**89.7 %**|
|Efficiency with Vsat loss|η × Vpk / Vcc|**82.2 %**|
|DC input power|Pdc = Pout / η|**12.2 W**|
|Heat dissipated in the transistor|Pd = Pdc − Pout|**2.16 W**|
|Average supply current|Idc = Pdc / Vcc|**507 mA**|
|Tank inductor|L = (Rp / QL) / (2πf)|**54.2 nH**|
|Tank capacitor|C = 1 / (2πf · Rp / QL)|**9.26 nF**|



**Note:** A class B stage (θ = 90°) would give only 78.5 % ideal efficiency. The price of class C is that it works as an on/off switch, so it cannot amplify AM or SSB without distortion. 

Page 13 

Remote Control and Radio Communication for Robots 

#### **8.5 Diode envelope detector (AM demodulator)** 

The diode passes only the positive half of the AM wave and the RC network charges to the peaks, following the envelope, which is the audio. The time constant RC must be long enough to smooth out the carrier but short enough to follow the fastest audio changes. 

||D1|o audio out|
|---|---|---|
|_F_<br>**iven:**carrier (IF) fc = 455 kHz;<br>10 kΩ, C = 2.2 nF.<br>AM in<br>455 kHz|_igure 13. Diode envelope detector_<br>highest audio frequency fm =<br>C 2.2 nF|_for AM._<br>5 kHz; modulation depth m =<br>R 10 kΩ|
|**Quantity**|**Formula**|**Result**|
|Carrier period|T = 1 / fc|**2.2 µs**|
|Chosen time constant|RC = R · C|**22 µs**|
|Condition 1 (smooth the carrier)|RC ≥ 10 / fc|**10.0 × T  → satisfied**|
|Condition 2 (no diagonal clipping)|RC ≤ √(1−m²) / (m · 2π·fm)|**≤ 23.9 µs  → satisfied**|
|Carrier ripple at the output|≈ T / RC|**10 % of peak**|



**Given:** carrier (IF) fc = 455 kHz; highest audio frequency fm = 5 kHz; modulation depth m = 0.8; R = 10 kΩ, C = 2.2 nF. 

**Note:** If RC exceeds the upper limit, the capacitor cannot discharge fast enough on falling parts of the envelope and the audio is clipped. The leftover carrier ripple is removed by a later audio lowpass stage. 

Page 14 

Remote Control and Radio Communication for Robots 

#### **8.6 Superheterodyne receiver (mixer and IF)** 

Rather than amplifying and filtering at every possible station frequency, the receiver mixes the incoming signal with a local oscillator (LO) so that every station is moved to one fixed intermediate frequency (IF). Sharp, fixed IF filters then provide the selectivity. This is the architecture of nearly every broadcast radio. 



<!-- Start of picture text -->
RF section (changes with station) Fixed-frequency section<br>Antenna RF stage Mixer IF amp Detector Audio amp<br>preselector fLO - fRF 455 kHz AM + speaker<br>tuning knob ties<br>RF stage and<br>oscillator together<br>Local osc.<br>fRF + 455 kHz<br><!-- End of picture text -->

_Figure 14. Block diagram of a superheterodyne receiver._ 

**Given:** AM station at fRF = 1000 kHz; IF = 455 kHz, high-side LO; RF preselector Q = 50; FM example: 98.0 MHz, IF = 10.7 MHz. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Local oscillator frequency|fLO = fRF + fIF|**1455 kHz**|
|Mixer difference product|fLO − fRF|**455 kHz  (the IF)**|
|Mixer sum product (filtered out)|fLO + fRF|**2455 kHz**|
|Image frequency|fimg = fRF + 2 · fIF|**1910 kHz**|
|Image factor|ρ = fimg/fRF − fRF/fimg|**1.386**|
|Image rejection of preselector|IR = √(1 + Q² · ρ²)|**69.3  =  36.8 dB**|
|FM case: LO and image|fLO = fRF + 10.7 MHz;  fimg = fRF + 21.4 MHz|**108.7 MHz and 119.4 MHz**|



**Note:** A station at 1910 kHz would also land on 455 kHz after mixing. The only defence is to filter it out before the mixer, which is why the preselector Q and the choice of IF matter. 

Page 15 

Remote Control and Radio Communication for Robots 

#### **8.7 L-network impedance matching** 

To move power from a transmitter to an antenna with the least reflection, the two impedances must look equal. Two reactive parts, a series inductor and a shunt capacitor, transform one resistance into another without losing power (apart from component loss). The series part goes on the lowresistance side. 



<!-- Start of picture text -->
L 1.94 μH<br>Tx<br>50Ω C 194 pF RL 200 Ω<br><!-- End of picture text -->

_Figure 15. L-network matching a 50 Ω source to a 200 Ω load._ 

**Given:** source resistance Rs = 50 Ω; load resistance RL = 200 Ω; frequency f = 7.1 MHz. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Network Q|Q = √(RL / Rs − 1)|**1.732**|
|Series reactance|Xs = Q · Rs|**86.6 Ω**|
|Shunt reactance|Xp = RL / Q|**115 Ω**|
|Series inductor|L = Xs / (2πf)|**1.94 µH**|
|Shunt capacitor|C = 1 / (2πf · Xp)|**194 pF**|
|Check: input impedance|Zin = jXs + (RL  −jXp)<br>∥|**50.00 − j0.00 Ω**|



**Note:** The check confirms the transmitter sees a pure 50 Ω. The same network doubles as a lowpass filter, so it also attenuates harmonics. Swapping L and C gives a high-pass version. 

Page 16 

Remote Control and Radio Communication for Robots 

#### **8.8 Low-pass harmonic filter (5th-order Butterworth)** 

Every amplifier creates harmonics at 2f, 3f and so on. A low-pass filter between the amplifier and the antenna lets the wanted frequency through and suppresses the harmonics so they do not interfere with other services. This one is a pi network: shunt C, series L, shunt C, series L, shunt C. 



<!-- Start of picture text -->
L2 1.51 μH L4 1.51 μH<br>50Ω C1 C3 C5 50Ω<br>source 231 pF 749 pF 231 pF load<br><!-- End of picture text -->

_Figure 16. 5th-order Butterworth low-pass pi filter, 50 Ω._ 

**Given:** system impedance 50 Ω; cut-off fc = 8.5 MHz (for the 7.1 MHz band); 5th order, g = 0.618, 1.618, 2.000, 1.618, 0.618. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|C1 and C5|C = g1 / (2π · fc · R)|**231 pF**|
|L2 and L4|L = g2 · R / (2π · fc)|**1.51 µH**|
|C3|C = g3 / (2π · fc · R)|**749 pF**|
|Loss at the wanted 7.1 MHz|A = 10·log10(1 + (f/fc)^(2n))|**0.66 dB**|
|Attenuation at 2nd harmonic, 14.2 MHz|same formula|**22.3 dB**|
|Attenuation at 3rd harmonic, 21.3 MHz|same formula|**39.9 dB**|



**Note:** Real transmitters usually need 40 to 60 dB of harmonic suppression, so designers use a higher order or a Chebyshev or elliptic response, and often cascade two such filters. 

Page 17 

Remote Control and Radio Communication for Robots 

#### **8.9 Half-wave dipole antenna with balun** 

The simplest efficient antenna is a wire cut to half a wavelength, fed in the middle. The current peaks at the centre and the voltage at the ends. A 1:1 current balun joins the balanced antenna to the unbalanced coax cable and keeps the feed line from radiating. 



<!-- Start of picture text -->
10.03 m 10.03 m<br>K →<br>current<br>balun 1:1<br>coax to transmitter, 50 Ω<br><!-- End of picture text -->

_Figure 17. Half-wave dipole with a 1:1 balun and coax feed._ 

**Given:** frequency f = 7.1 MHz; end-effect shortening factor 0.95; free-space feed impedance about 73 Ω; coax impedance 50 Ω. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Wavelength|λ = c / f|**42.2 m**|
|Total length of wire|L = 0.95 · λ / 2|**20.06 m**|
|Length of each leg|L / 2|**10.03 m**|
|Reflection coefficient on 50 Ω|Γ = (Zant − Z0) / (Zant + Z0)|**0.187**|
|Standing wave ratio|SWR = (1 + Γ) / (1 − Γ)|**1.46**|
|Return loss|RL = −20·log10 Γ|**14.6 dB**|
|Mismatch loss|ML = −10·log10(1 − Γ²)|**0.15 dB**|
|SWR if 75 Ω coax is used instead|same formulas|**1.03**|



**Note:** An SWR of 1.46 wastes only 3.5 % of the power, so a dipole fed directly with 50 Ω cable works well. Height above ground, nearby objects and wire thickness shift the real impedance and resonant length, so the wire is normally trimmed while measuring SWR. 

Page 18 

Remote Control and Radio Communication for Robots 

#### **8.10 Varactor FM modulator** 

A varactor is a diode whose capacitance changes with the reverse voltage across it. Connected into an oscillator tank and driven by the audio, it makes the carrier frequency follow the audio waveform, which is frequency modulation. The coupling capacitor keeps the DC bias away from the tank and the series resistor keeps the oscillator from loading the audio source. 

### to oscillator o 



<!-- Start of picture text -->
Cb 100 pF<br>Cfix<br>L2μH<br>W audio + bias<br>R 100 kΩ<br>varactor<br><!-- End of picture text -->

_Figure 18. Varactor FM modulator connected to an oscillator tank._ 

**Given:** tank L = 2 µH, carrier f0 = 10 MHz; peak deviation Δf = ±75 kHz (broadcast FM); highest audio frequency fm = 15 kHz; ×10 frequency multiplier to reach 100 MHz. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Total tank capacitance|C = 1 / ((2πf0)² · L)|**127 pF**|
|Required fractional change|ΔC / C = 2 · Δf / f0|**0.0150  (1.5 %)**|
|Peak capacitance swing|ΔC = (ΔC / C) · C|**1.9 pF**|
|Modulation index|β = Δf / fm|**5**|
|Bandwidth (Carson's rule)|B = 2 (Δf + fm)|**180 kHz**|
|With ×10 multiplier: oscillator deviation|Δf_osc = 75 kHz / 10|**7.5 kHz**|
|With ×10 multiplier: capacitance swing|ΔC = 2 · Δf_osc · C / f0|**190 fF**|



**Note:** Multiplying the frequency also multiplies the deviation, so the oscillator can work with a very small, very linear capacitance swing and the final carrier still reaches 100 MHz with ±75 kHz deviation. 

Page 19 

Remote Control and Radio Communication for Robots 

## **9. Applications of radio in robotics** 

A modern robot is a collection of radios as well as motors. Radio carries the operator's commands, returns telemetry, tells the robot where it is, detects obstacles, identifies objects and even supplies power. Every one of these uses the circuits from section 8: tuned circuits, oscillators, mixers, matching networks, filters and antennas. 

The figure shows a typical mobile robot. The links to the operator are shown with dashed lines, and the radios used for sensing and positioning hang off the controller. The sections that follow work through the key numbers for each one. 



<!-- Start of picture text -->
2.4 GHz control<br>Operator Robot controller Motors<br>handset or base station microcontroller + software drive and arms<br>868 MHz telemetry<br>GNSS Radar UWB RFID Charger<br>1575 MHz 77 GHz ~6.5 GHz 13.56 MHz 100 kHz<br>position outdoors obstacles, speed position indoors docks and tags wireless power<br><!-- End of picture text -->

Sensing, positioning and charging radios 

_Figure 19. Radio systems in a typical mobile robot._ 

Page 20 

Remote Control and Radio Communication for Robots 

#### **9.1 Remote control link at 2.4 GHz** 

Hobby and competition robots are usually driven over a 2.4 GHz radio link. A frequency-hopping transmitter in the handset sends the stick positions to a small receiver on the robot, which passes them to the motor controller. The question that decides everything is the link budget: how much path loss the link can survive. 



<!-- Start of picture text -->
antenna<br>2.4 GHz receiver Microcontroller Motor driver<br>PWM outputs Arduino or ESP32 PWM + DIR inputs<br>throttle PWM L<br>SIG1 D2 D5 PWM A A+<br>M Motor L<br>steer DIR L<br>SIG2 D3 D4 DIR A A-<br>5V PWM R<br>5V 5V D6 PWM B B+<br>M Motor R<br>GND DIR R<br>GND GND D7 DIR B B-<br>GND<br>GND GND<br>VIN GND VM GND<br>OT+ OUT-<br>5 V regulator<br>Battery buck converter<br>11.1 V (3S LiPo)<br>IN+ IN-<br>+11.1 V rail<br>GND<br>All GND pins must be joined (common ground). The receiver is powered from the microcontroller 5 V pin.<br><!-- End of picture text -->

_Figure 20. Wiring of a 2.4 GHz receiver, microcontroller and motor driver, with battery and 5 V regulator._ 

**Given:** transmit power 20 dBm (100 mW); antenna gain 2 dBi at each end; receiver sensitivity −95 dBm; fade margin 20 dB, f = 2440 MHz. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Maximum allowed path loss|Lmax = Pt + Gt + Gr − Sens|**119 dB**|
|Free-space range (no margin)|d = 10^((Lmax − 32.44 − 20·log10 f) / 20)|**8.7 km**|
|Range with a 20 dB fade margin|same, with Lmax − 20 dB|**0.87 km**|
|Wavelength|λ = c / f|**12.3 cm**|



**Note:** The margin covers the ground, walls, the robot's own body and other 2.4 GHz traffic. Indoors or close to the ground the real range is much shorter than the free-space figure. 

Page 21 

Remote Control and Radio Communication for Robots 

#### **9.2 Long-range telemetry (LoRa, 868 MHz)** 

Field and agricultural robots, drones and rovers report position, battery state and sensor data over kilometres with very little power. LoRa uses chirp spread spectrum, which lets the receiver decode signals far below the noise floor. The price is a very low data rate. 



<!-- Start of picture text -->
868 MHz antenna (8.6 cm wire)<br>ESP32 LoRa module<br>3.3 V logic SX1276, 868 MHz<br>3.3 V<br>3V3 3.3V<br>GND<br>GND GND<br>SCK<br>GPIO18 SCK<br>MISO<br>GPIO19 MISO<br>MOSI<br>GPIO23 MOSI<br>NSS (chip select)<br>GPIO5 NSS<br>RST<br>GPIO14 RST<br>DIOO (interrupt)<br>GPIO26 DIOO<br><!-- End of picture text -->

Power the module from 3.3 V only. Connect the antenna before transmitting. 

_Figure 21. Connections between an ESP32 and a LoRa module (SPI bus)._ 

**Given:** transmit power 14 dBm; antenna gain 2 dBi at each end; sensitivity −137 dBm (spreading factor 12, 125 kHz); fade margin 30 dB, f = 868 MHz. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Maximum allowed path loss|Lmax = Pt + Gt + Gr − Sens|**155 dB**|
|Free-space range (no margin)|d = 10^((Lmax − 32.44 − 20·log10 f) /<br>20)|**1,547 km**|
|Range with a 30 dB margin|same, with Lmax − 30 dB|**49 km**|
|Wavelength|λ = c / f|**34.5 cm**|



**Note:** These are theoretical line-of-sight figures. In real use, terrain, vegetation and the horizon limit a ground robot to a few kilometres. The sensitivity needs the slowest data rate, so the same link carries only about a few hundred bits per second. 

Page 22 

Remote Control and Radio Communication for Robots 

#### **9.3 RFID and NFC tag reader (13.56 MHz)** 

Warehouse and service robots identify shelves, tools and charging docks with RFID tags. The reader coil and a capacitor form a resonant circuit that creates a magnetic field. A passive tag harvests power from that field and answers by changing the load it presents to the coil. The reader circuit is the LC tuned circuit of section 8.1 at a fixed frequency. 



<!-- Start of picture text -->
PCB coil 13.56 MHz and tag<br>tag<br>ESP32 RFID reader<br>3.3 V logic MFRC522, 13.56 MHz<br>3.3 V<br>3V3 3.3V<br>GND<br>GND GND<br>SCK<br>GPIO18 SCK<br>MISO<br>GPIO19 MISO<br>MOSI<br>GPIO23 MOSI<br>SS (chip select)<br>GPIO21 SDA (SS)<br>RST<br>GPIO22 RST<br><!-- End of picture text -->

The IRQ pin is not used. The module is 3.3 V only. 

_Figure 22. Connections between an ESP32 and an RFID reader (SPI bus)._ 

**Given:** carrier 13.56 MHz; reader coil L = 2 µH; loaded Q = 30. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Tuning capacitor|C = 1 / ((2πf)² · L)|**68.9 pF**|
|Coil reactance|XL = 2π · f · L|**170 Ω**|
|Bandwidth|B = f / Q|**452 kHz**|
|Wavelength (for reference)|λ = c / f|**22.1 m**|



**Note:** The wavelength is 22 m, far larger than any robot, so the reader works by magnetic coupling in the near field rather than by radiating. Read range is only a few centimetres, which is what makes it good for precise docking and identification. 

Page 23 

Remote Control and Radio Communication for Robots 

#### **9.4 Satellite positioning (GNSS) for outdoor robots** 

Lawn mowers, delivery robots and survey rovers locate themselves with GPS and other satellite systems. Each satellite broadcasts its position and the exact time. The receiver measures the signal travel time, which is the distance divided by the speed of light, from four or more satellites. The antenna is a small ceramic patch resonant at 1575.42 MHz. 



<!-- Start of picture text -->
active antenna, 1575.42 MHz<br>ESP32 GNSS receiver<br>UART2, 9600 baud u-blox NEO-M8N type<br>3.3 V<br>3V3 VCC<br>GND<br>GND GND<br>module TX to ESP32 RX<br>GPIO16 (RX2) TX<br>ESP32 TX to module RX<br>GPIO17 (TX2) RX<br>time pulse, 1 per second<br>GPIO4 PPS<br><!-- End of picture text -->

TX goes to RX and RX goes to TX. Mount the antenna with a clear view of the sky. 

_Figure 23. Connections between an ESP32 and a GNSS receiver (UART)._ 

**Given:** GPS L1 frequency 1575.42 MHz; ceramic patch with εr = 20; satellite altitude about 20 200 km. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Wavelength|λ = c / f|**19.0 cm**|
|Approximate patch side|a ≈ λ / (2√εr)|**21.3 mm**|
|Travel time from directly overhead|t = d / c|**67.4 ms**|
|Position error per 1 ns clock error|Δd = c · Δt|**0.30 m**|
|Position error per 1 µs clock error|Δd = c · Δt|**300 m**|



**Note:** A timing error of one microsecond means 300 m of position error, which is why satellites carry atomic clocks and why the receiver solves for its own clock error as a fourth unknown. Centimetre accuracy needs RTK corrections sent to the robot over a separate radio link. 

Page 24 

Remote Control and Radio Communication for Robots 

#### **9.5 Millimetre-wave FMCW radar for obstacle detection** 

Autonomous vehicles and mobile robots use 77 GHz radar that works in dust, rain and darkness. The transmitter sweeps its frequency in a ramp (a chirp). The echo returns delayed, so mixing it with the outgoing signal gives a beat frequency that is directly proportional to the distance of the target. The mixer is the same circuit as in the superheterodyne receiver. 



<!-- Start of picture text -->
TX / RX patch array<br>ESP32 mmWave radar<br>UART2, 115200 baud 77 GHz FMCW module<br>5 V<br>VIN (5 V) 5V<br>GND<br>GND GND<br>module TX to ESP32 RX<br>GPIO16 (RX2) TX<br>ESP32 TX to module RX<br>GPIO17 (TX2) RX<br>reset<br>GPIO27 RST<br><!-- End of picture text -->

Generic module: check its datasheet for supply voltage and UART levels. Keep the front clear of metal. 

_Figure 24. Connections between an ESP32 and a 77 GHz radar module (UART)._ 

**Given:** carrier 77 GHz; sweep bandwidth B = 4 GHz; chirp time T = 40 µs; target at R = 10 m moving at 5 m/s. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Chirp slope|S = B / T|**100 MHz/µs**|
|Range resolution|ΔR = c / (2B)|**3.75 cm**|
|Beat frequency for R = 10 m|fb = 2 · R · S / c|**6.67 MHz**|
|Wavelength|λ = c / fc|**3.89 mm**|
|Doppler shift at 5 m/s|fd = 2 · v / λ|**2.57 kHz**|



**Note:** A wider sweep gives finer range resolution, and the beat frequency of a nearby target lands in the megahertz range, which a low-cost converter can sample. Doppler shifts are in the kilohertz range, so speed is measured over several chirps. 

Page 25 

Remote Control and Radio Communication for Robots 

#### **9.6 Ultra-wideband ranging for indoor positioning** 

Where there is no satellite signal, such as in warehouses and factories, robots find their position by timing very short radio pulses to fixed anchors. Because the pulses are nanoseconds long, the arrival time can be measured with centimetre-level precision. The distance follows directly from the time of flight. 



<!-- Start of picture text -->
UWB antenna<br>ESP32 UWB module<br>3.3 V logic DW3000 type<br>3.3 V<br>3V3 3.3V<br>GND<br>GND GND<br>SCK<br>GPIO18 SCK<br>MISO<br>GPIO19 MISO<br>MOSI<br>GPIO23 MOSI<br>CS (chip select)<br>GPIO4 CS<br>RST<br>GPIO27 RST<br>GPIO34 IRQ (interrupt) IRQ<br>Position from three fixed anchors (trilateration)<br>Anchor 1 lp d2 Anchor 2<br>d3robot tag<br>Anchor 3<br>The tag measures d1, d2, d3 by two-way ranging; the controller solves for position.<br><!-- End of picture text -->

_Figure 25. Connections between an ESP32 and a UWB module (SPI bus), and ranging to three fixed anchors._ 

**Given:** pulse bandwidth about 500 MHz; timing resolution 0.1 ns; two-way ranging with 100 µs reply delay. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Distance per 1 ns of flight time|d = c · t|**30.0 cm**|
|Distance resolution at 0.1 ns|Δd = c · Δt|**3.0 cm**|
|Pulse length for 500 MHz bandwidth|τ ≈ 1 / B|**2 ns**|
|Round-trip time for a 15 m anchor (excluding reply delay)|t = 2 · d / c|**100 ns**|
|Clock accuracy needed for 10 cm error with a 100 µs reply|ε = Δd / (c · treply)|**3.3 ppm**|



**Note:** Even a 100 µs reply delay turns small clock errors into centimetres of error. That is why practical systems correct for crystal drift, which brings back the oscillator stability discussed in section 8.3. 

Page 26 

Remote Control and Radio Communication for Robots 

#### **9.7 Resonant wireless charging for a docking station** 

A robot that parks over a transmit coil can recharge without connectors. The two coils behave like a loosely coupled transformer, and a capacitor in each makes both sides resonate at the same frequency so that power transfers efficiently across a gap of a few centimetres. It avoids worn contacts and lets the robot charge in a sealed enclosure. 



<!-- Start of picture text -->
Docking station<br>Mains AC/DC supply Coil driver TX resonant tank<br>230 V AC 12 V DC full bridge, 100 kHz M=<br>L 24 μH, C 106 nF<br>magnetic field<br>air gap 1 to 3 cm<br>Robot<br>Battery Charger / BMS Rectifier RX resonant tank<br>12 V limits current diodes + filter<br>4 4<br>=Ull<br>L 24 μH, C 106 nF<br><!-- End of picture text -->

_Figure 26. Power path of a resonant wireless charging dock: station (top) and robot (bottom)._ 

**Given:** operating frequency 100 kHz; coil inductance L = 24 µH; battery 12 V at 50 W. 

|**Quantity**|**Formula**|**Result**|
|---|---|---|
|Resonant capacitor (each side)|C = 1 / ((2πf)² · L)|**106 nF**|
|Coil reactance|XL = 2π · f · L|**15.1 Ω**|
|Wavelength (for reference)|λ = c / f|**3 km**|
|Charging current|I = P / V|**4.17 A**|



**Note:** The coils must be aligned well within their diameter, so docking robots combine this with the RFID or UWB positioning described above. The 3 km wavelength confirms that power moves by magnetic coupling, not radiation. 

Page 27 

Remote Control and Radio Communication for Robots 

## **10. Summary** 

##### **Circuits (section 8):** 

|**Circuit**|**Role**|**Key formula**|
|---|---|---|
|LC tuned circuit|Selects one frequency|f0 = 1 / (2π√(LC))|
|Colpitts oscillator|Generates a tunable carrier|f0 = 1 / (2π√(L·C1C2/(C1+C2)))|
|Pierce crystal oscillator|Stable reference frequency|C1 = C2 = 2(CL − Cstray)|
|Class C amplifier|Efficient RF power|Rp = Vpk² / (2·Pout)|
|Envelope detector|Recovers AM audio|10/fc ≤ RC ≤ √(1−m²)/(m·ωm)|
|Superheterodyne mixer|Moves every station to the IF|fLO = fRF + fIF;  fimg = fRF + 2fIF|
|L-network|Impedance matching|Q = √(RL/Rs − 1)|
|Low-pass filter|Suppresses harmonics|A = 10·log10(1 + (f/fc)^2n)|
|Half-wave dipole|Radiates and receives|L ≈ 0.95·λ/2;  SWR = (1+Γ)/(1−Γ)|
|Varactor FM modulator|Frequency modulation|ΔC/C = 2Δf/f0;  B = 2(Δf + fm)|



##### **Robotics applications (section 9):** 

|**Application**|**Frequency**|**Key result**|
|---|---|---|
|Remote control|2.44 GHz|0.87 km with 20 dB fade margin|
|LoRa telemetry|868 MHz|49 km with 30 dB margin (line of sight)|
|RFID and NFC|13.56 MHz|C = 68.9 pF for a 2 µH coil|
|GNSS|1575.42 MHz|300 m position error per 1 µs clock error|
|FMCW radar|77 GHz|3.75 cm range resolution with 4 GHz sweep|
|UWB ranging|about 6.5 GHz|3 cm resolution at 0.1 ns timing|
|Wireless charging|100 kHz|C = 106 nF for a 24 µH coil|



## **11. Practical notes** 

- Receiving is unrestricted, but transmitting on most frequencies needs a licence or an approved low-power device. In most countries amateur radio requires an exam and a call sign. 

- The calculations are first-order design values. Coil Q, stray capacitance, component tolerance and the transistor or diode model all shift the real result, so a built circuit is tuned with a signal generator, an RF meter or a SWR meter. 

- Keep power low and use dummy loads when testing transmitters, and never connect an antenna to a transmitter circuit that has not been checked for harmonics. 

Page 28 

Remote Control and Radio Communication for Robots 

## **12. Conclusion** 

Choosing a remote control scheme is mainly a trade-off between operator workload, link quality and robot autonomy. When the link is fast and reliable, direct teleoperation or haptic control gives the operator maximum authority. As delay and bandwidth limits grow, control must shift towards supervisory, goal-based autonomy. In every case, a well-designed safety layer is what makes the system acceptable to use in the real world. 

The radio link underneath all of this is just as important. Frequency, antenna, transmit power and fade margin decide the range, latency and reliability the control scheme can count on, so the link budget and the safe state on link loss should be designed together with the control scheme. 

Page 29 

