# References
* https://www.chiefdelphi.com/t/pneumatic-control-hub-compressor-issues/404038/11
* https://docs.revrobotics.com/rev-11-1852/pneumatic-hub-troubleshooting
* https://docs.revrobotics.com/rev-11-1852/status-led-patterns


# Troubleshooting Compressor Exceed Current
There is note in troubleshooting: _Please note that the PH will draw more current at lower battery voltages._ So to reduce the possibility of brown outs and test the PH, follow these steps: 
1. Use Known Good Compressor: Connect the compressor to the proto board to test if its good
1. Have Enough Current:
  1. Make sure the battery is fully charged (use battery beak), 
  1. power the PH from High current PDP port with 20A fuse
1. Remove Pressure Switch as cause: use 18 or smaller gauge jumper wire between black and white digits pressure sensor (pressure switches are normally closed)
1. Disconnect all solenoids to further reduce current

