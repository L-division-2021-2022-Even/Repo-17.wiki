## Motor Sizing
|item|specification|weight|
|----|-------------|------|
|Mild steel|22 * 14 * 0.1*(7.8)*(9.8)|2354 g|
|Acrylic sheet|12 * 1 * 0.3*(1.18)*(4)*(9.8)|166.5 g|
|4*DC motor|4 * 100|400 g|
|Stepper Motor| - |150 g|
|2*Servo motor| - |18 g|
|Electromagnet| - |26 g|

Total Weight = 3114.5 g = 3.11 kg

torque = f * r = 3.1*3.5 = 10.8 kg-cm

torque with safety factor = 10.8*1.5 = 16.2 kg-cm

torque for each motor = 16.2/4 = 4 kg-cm

which needs 30rpm motor

# servo motor 1
|item|specification|weight|
|----|-------------|------|

|Acrylic sheet|12 * 1 * 0.3*(1.18)*(4)*(9.8)|166.5 g|
|Servo motor| - |9 g|
|Electromagnet| - |26 g|

Total Weight = 201.5 = 0.201 kg

torque with safety factor = 0.201*1.5 = 0.3015 kg-cm

which needs tower pro SG-90 motor

# servo motor 2
|item|specification|weight|
|----|-------------|------|

|Acrylic sheet|12 * 1 * 0.3*(1.18)*(2)*(9.8)|83.25 g|
|Electromagnet| - |26 g|

Total Weight = 109.25 = 0.109 kg

torque with safety factor = 0.109*1.5 = 0.1635 kg-cm

which needs tower pro SG-90 motor

#stepper motor
|item|specification|weight|
|----|-------------|------|

|Acrylic sheet|12 * 1 * 0.3*(1.18)*(4)*(9.8)|166.5 g|
|Servo motor| - |18 g|
|Electromagnet| - |26 g|

Total Weight = 210.5 = 0.210 kg

torque = f * r = 0.210 * 3 = 0.63 kg-cm 
torque with safety factor = 0.63 0* 1.5 = 0.945 kg-cm

which needs stepper motor 2.5 kg-cm 

## Adapter sizing
|sl no|Components|operating voltage|Maximum current|
|-----|----------|-----------------|---------------|
|1|4 Dc motor|12v|1300mA|
|2|Arduino  Mega 2560|12v|100mA|
|3|Sepper motor|12v|960mA|
|4|2 servo motor|5v|400mA|
|5|Electro magnet|12v|100mA|

factor of safety=1.5

After multiplying FOS

12V-1.95A

12v-0.15A

12v-1.4A

5V-0.6A

12v-0.15A

we require it for 5 hours

therefore we require capacities of

12V-7.8Ah

12V-0.75Ah

12V-7.5Ah

5V-3Ah

12V-0.7Ah

