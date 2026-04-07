# J1 - XBus265 Connector
 
P70/CS0B: Game controllers, soundchip  
P71/CS1B: Video chip

# J3 - P4x Connector
 
Pin 3, P40/NMIB: Soundchip interrupt (active low, level sensitive)  
Pin 3, P40/NMIB: Keyboard clock in Rohan's FORTH.  
Pin 4, IRQB: Videochip interrupt (active low, level sensitive).  
Pin 5, P42: Keyboard data in Rohan's FORTH.  
Pin 6, P43/FA15: SXB ROM select  
Pin 7, P44/FAMS: SXB ROM select

# J4 - P5x Connector
 
Pin 3, P50/DTRB0: Mouse, assert host-to-device communications by host pulling low  
Pin 4, P51/DSRB0: Sega Game Controller Select Pin (output from host to controller).  
Pin 5: P52/DTRB1: Serial Port 1  
Pin 6: P53/DSRB1: Serial Port 1  
Pin 7: P54/DTRB2: Keyboard, assert host-to-device communications by host pulling low  
Pins 8 and 9: Serial Port 3 (monitor terminal communications over USB)
 
# J5 - P6x Connector
 
Pin 3, P60/RDX0: Mouse clock (positive edge triggered interrupt, so needs an inverter on PCB)  
Pin 4, P61/TXD0: Mouse data  
Pin 5, P62/RXD1:  
Pin 6, P63/TXD1:  
Pin 7, P64/RXD2: Originally planned keyboard clock (negativeedge triggered interrupt)  
Pin 8, P65/TXD2: Originally planned keyboard data  
Pins 8 and 9: Serial Port 3 (monitor terminal communications over USB)