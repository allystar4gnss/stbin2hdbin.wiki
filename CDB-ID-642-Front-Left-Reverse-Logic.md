I would suggest to use CDB642 (front left reverse) since we setCDB634 (front left odo).

Reverse bit can be in 0x20 message but we need to know in which byte and which bit exactly to be able to configure other CDBs correctly.

For the moment, there's no other mandatory CDB to set in order to let DR work. Other settings will be needed later for tuning but for the moment you can check if sensors messages are displayed and if DR calibration process can start.