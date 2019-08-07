Some SD cards might not be able to record steadily at 500kHz bandwidth. See [[SD cards]].

Captured I/Q data is stored as pairs of 16-bit signed values in a .C16 file (**C**omplex **16** bit). Endianness ?

Metadata (center frequency and bandwidth) is stored in a .TXT file with the same name.

In GRC, the "file source" and "ishort to complex" blocks can be used to process the data.