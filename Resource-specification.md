# 7.2 Power calculation

|5V|Quantity|Current|Total Current|
|--|--------|-------|-------------|
|Arduino nano|1|400mA|400mA X FOS=400mA X 1.5=0.6A|
|Touch sensor|1|20mA|20mA X FOS=20mA X 1.5=0.03A|


Total current=0.6+0.03=0.63A
       
  Power=VI
          
    =5 X 0.63

    =3.15W

### Power calculation of stepper motor 
    Power calculation of stepper motor = 2*3.14*N/60
                                   = 10.466 Watt

### Hence, we have decided to use 5V 1A Adapter for Arduino Nano and Touch sensor