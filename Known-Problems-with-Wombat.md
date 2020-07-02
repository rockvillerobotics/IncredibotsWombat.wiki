Problems:
- Python2 is deprecated yet used by default on Wombat.
  - Compiler and runner use Python2.
- Integrated Wombat Sensors have 1 Hz polling rate, which is too slow to use in any practical application.
  - Most notably the Gyro sensor
- KIPR library has no dedicated Python library
  - Must use ctools which is workable but not preferred
- KIPR.seconds() does not work, so the Wombat is not currently backwards compatible with the Wallaby
  - Must import time to access functionality