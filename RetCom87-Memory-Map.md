# Sega Game Controllers
 
DF00-DF03: Controller 1 through 4 inputs (aliased to DF04-DF07)
 
When Controller Select Pin output (P51, pin 4, J4-P5x connector) is 1:
[C B C B Right Left Down Up]
 
When Controller Select Pin output (P51, pin 4, J4-P5x connector) is 0:
[Start A Start A 0 0 Down Up]
 
Note the player can't press left and right at the same time, so if you the Select Pin to 0 and read zeros on bits 2 and 3 (right to left, starting with bit 0), that tells you the player is using a full Genesis controller and not an older, simpler Master System controller.

Aaron used a 74HC573 for tri-state buffering the controller inputs (one for each controller) and a 74HC138 3-to-8 demultiplexer for address decoding.
 
# Sound
 
DF10: Data Send for YM2149 soundchip #1  
DF11: Register Select for YM2149 soundchip #1   
DF12: Data Send for YM2149 soundchip  #2  
DF13: Register Select for YM2149 soundchip #2  
 
# Video
 
DFC0: TMS9118 VRAM Access (aliased to DFC2, DFC4, DFC6) (not $C000 like in datasheet)  
DFC1: TMS9118 Register Access (aliased to DFC3, DFC5, DFC7) (not $C002 like in datasheet)
 
Can send vertical blank interrupt on P41/IRQB (pin 4, J3-P4x connector), but this is an advanced feature so don't worry about this yet
 
And then whatever registers are internal to the W65C265...

