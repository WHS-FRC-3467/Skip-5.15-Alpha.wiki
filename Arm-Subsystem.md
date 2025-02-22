Placeholder for Arm subsystem

## **To zero the CANcoder for the arm**
1. Hold the arm box tube rails to be directly parallel with the ground
2. In Phoenix Tuner, go to the arm encoder (CAN ID: 18) and press the zero button (incl pic here)
3. Go to the config tab, hit refresh and copy the mag offset (pic)
4. Multiply by -1 and paste this number into the `kSubSysConstants.kEncoderConfig.MagnetSensor.MagnetOffset = X.XXXXX;`
5. Verify the Arm is at 0 rot when horizontal, and .25 rot when vertical via the position readout on Phoenix Tuner or AScope

## **To tune Arm MotionMagicTorqueCurrentFOC gains**
1. Set all gains to 0
2. Hold the arm completely horizontally, using a torque current request slowly increase current until the Arm can maintain its position at horizontal without any support. 
3. XXX