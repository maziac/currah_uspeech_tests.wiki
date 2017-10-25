# ROM toggling with 0038h:
Apart from the opcode fetch, the following assembler code is all valid to toggle the ROM:

    ld bc,0038h

    ; in-operation
    in a,(c) ; out-operation. contents of a does not matter.
    out (c),a

    ; another in (or out) operation
    xor a
    in a,(38h)

    ; memory read
    ld a,(0038h)

    ; memory write. contents of a does not matter.
    ld (0038h),a
I.e. every operation on 0038h, let it be an IO or memory operation, an opcode fetch, a read or write, will enable/diable the ROM.

In the test pressing one of the keys 0-3 will all toggle the ROM. This can be seen in the upper left corner. Red means that the uSpeech ROM is present (red arrow). The number below indicates the memory area. Multiply the number with 0800h to get the start address. I.e. each block represents 0800h = 2k bytes.



In this video I press the keys repeatedly which results in enabling/disabling the ROM:

 

 




# 1000h toggling:
Here we see that address 1000h can be used to output speech only if it is enabled by accessing address 0038h before. It is enabled together with the uSpeech ROM which can be seen by the red rectangle in the upper part.

 

 
Please note: the decreasing volume is due to the recording, in reality the volume is constant.



1000h mirroring: All addresses 1XXXh are valid for reading the status bits or writing the allophones. In binary 0001XXXX XXXXXXXX.
I tested the following addresses:
1000h, 1001h, 1002h, 1004h, 1008h, 1010h, 1020h, 1040h, 1080h, 1100h, 1200h,1400h, 1800h.
30001h/3001h mirroring: Very similar behaviour here. All addresses are mirrored. It is only important if the address is even or odd.
Mirrors for 3000h: In binary 0011XXXX XXXXXXX0.
Mirrors for 3001h: In binary 0011XXXX XXXXXXX1.
I tested for 3000h:
3002h, 3004h, 3008h, 3010h, 3020h, 3040h, 3080h, 3100h, 3200h, 3400h, 3800h.
And for 3001h:
3003h, 3007h, 300Fh, 301Fh, 303Fh, 307Fh, 30FFh, 31FFh, 33FFh, 37FFh, 3FFFh.



# Intonation/Bit 6:
In my tests setting the bit 6 didn't have any effect on intonation when writing to address 1000h. The bit is only important if the machine code API from the manual is used. In this case setting bit 6 will lead to writing to memory location 3001h before the allophone is written. This leads to the different intonation. The uSpeech ROM code responsible for this is:

    ; a contains the allophone and bit 6 for intonation
    ld de,3000h
    bit 6,a
    jr z,l1
    ; use 3001h if bit 6 is set
l1:
    ld (de),a
    ld (1000h),a
According my measurements writing to 3000h or 3001h just changes the frequency. The volume does not change.
The frequency for 3001h is about 7% (x1.07) higher than that of 3000h.
The frequency does not instantly change but it takes about 0.05 - 0.5 secs until the new frequency is settled.
It is not necessary to write to 3001h/3001h before a write to 1000h is done. Simply the last set frequency will stay.

Here is the audio:

[[link to github]]



# Allophone loop:
One effect that I wasn't aware off I found by accident (Although it was already partly documented in http://problemkaputt.de/zxdocs.htm). Whenever an allophone is written and no new allophone is written afterwards the last allophone is repeated endlessly.
The video shows this for 2 allophones, /AA/ and /SH/.
The horizontal line at the bottom shows the value of the busy bit. I.e. it goes up after writing the allophone and goes done to 0 when finished. But we can also see that it regularly is set to 1 although nothing is written to 1000h anymore.
The vertical bar shows the content of the 1000h address when read. It is a compressed view and only displayed whenever it changes.



 

 
