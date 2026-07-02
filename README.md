<img width="1607" height="464" alt="all" src="https://github.com/user-attachments/assets/45646c59-ed3b-4cc0-80f8-7696d6bcaf7c" />
. The EMS continuously 
reads the voltage sensors of the Solar PV and Grid, and outputs binary signals (1 or 0) to the 
ideal switches based on a strict priority hierarchy: 
• Priority 1 (Renewable): If Solar is sufficient (𝑉𝑠𝑜𝑙𝑎𝑟 is high), the EMS routes solar 
power to the WPT bus and simultaneously opens the battery switch to allow the 
battery to charge. The grid is disconnected. 
• Priority 2 (Grid Fallback): If Solar drops (e.g., nighttime) but the Grid is healthy, the 
EMS isolates the solar array and connects the Grid to the WPT bus. 
• Priority 3 (Blackout Survival): If both Solar and Grid fail, the EMS triggers an 
emergency state, isolating the dead sources and discharging the backup Battery to 
sustain the WPT load. 
