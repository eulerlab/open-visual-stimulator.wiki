These instructions are for the use of an independent power supply with external LEDs:
---

### LCr preparation:

1 - Place two jumpers on the LCr, one in position J30, and one in position J28 (parallel to J30, in the furthest position from it - see image 1 for reference).   

2 - Place the made cable on port J29 (see image 1 for reference).  

Image 1:
 ![Image 1](https://github.com/eulerlab/open-visual-stimulator/blob/master/pics/LCr_jumpers.jpg)

---

### LCr add on preparation:

3 - Place a jumper on the LCr add-on board (blank_jumper)(image 2)  
3.1 - If the jumper is placed close to the BNC connectors, a "blanking signal" needs to provided via the respective port  
3.2 - If the jumper is away from the BNC connectors, no blanking signal is necessary, and the only signals driving the LEDs will come from the LCr.  

4 - connect the other side of the cable to the "Lcr_connector" (image 2)  


Image 2:
 ![Image 2](https://github.com/eulerlab/open-visual-stimulator/blob/master/pics/LCr_add_on.jpg)

---

### Mosfet & voltage regulator board preparation:

5 - Before connecting the LED to this board, we need to set it up so that it supplies the proper voltage, without burning it.
5.1 - Turn the potentiometer connected to RV2 clockwise (if both cables are soldered in the same positon as in image 4)
5,2 - Connect a 12V power supply to Vin (J1)  
5.2 - Connect a 5V constant signal to the BNC connector.  
5.3 - With **NO leds** connected to Vout (J2), connect a voltmeter to this terminal (J2) and set the output voltage by adjusting RV1, so that it is set to the LEDs nominal forward voltage.  
5.4 - Turn off all voltages, connect the LED to J2, Connect a BNC cable to the appropriate colour channel on the LCR_add_on board, and the other end of the cable to the BNC connector on the Mosfet voltage regulator board. 
  
Image 3:
![Image 3](https://github.com/eulerlab/open-visual-stimulator/blob/master/pics/mosfet_plus_voltage_supply.jpg)
  

Image 4:
![Image 4](https://github.com/eulerlab/open-visual-stimulator/blob/master/pics/potentiometer.jpg)