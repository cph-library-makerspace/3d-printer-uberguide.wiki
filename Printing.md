## Sonic Pad Documentation
For official documentation on using Creality printers with the Creality Sonic Pad, the user manual, software and firmware can be found [on the Creality website](https://cdn.creality.com/ow/official/7bef1772-e35e-4653-9b5d-e93505b50193.pdf).

In-depth documentation of Creality Sonic Pad setup and tuning can be found in Ricky Impey's [beginner](https://www.youtube.com/playlist?list=PLC4bOo0vesmLWWEeBWwv6oR4QzhP-0ctf) and [intermediate](https://www.youtube.com/playlist?list=PLC4bOo0vesmLKXC2iWGTRBbbjXiHDj3Xz) YouTube playlists.

## Model slicing
Download the file you wish to print and open it in Creality Slicer. Select the printer profile matching the printer you will be using. Generally, the Ender 3 S1 Pro produces higher quality prints and should be favored over the Plus if the model fits on it and it is available for use. Especially if you are printing multiple models at the same time, the right-click `arrange` function is incredibly useful in most efficiently arranging the models. Ensure that the bottom of the model(s) is flat against the surface and that the print is best oriented for printability and strength. Generally, a model is stronger in the direction perpendicular to the layers. Ensure that in the chosen orientation, there are as few overhangs as possible. While most of the settings can be left as-is, for your chosen print quality profile:
### Slicer settings (advanced settings)
**Temperature:** `200-210C` nozzle and `50C` bed for PLA, `235C` nozzle and `70C` bed for PETG. For better layer adhesion, consider using a `5C` higher initial temperature

**Infill:** `5-10%` for decorative prints, `20%` for durable prints, `30-50%` for mechanically important prints, and `100%` for extremely stress-intensive prints.

**Supports:** Normal (touching build plate) supports is fine for most simple overhangs over the print surface, Normal (everywhere) is fine for simple overhangs over other part features where stability is valued over ease of support removal, and tree supports are preferred for more complex overhangs in general where it appears that stability will not be too much of an issue.

**Brim vs. skirt:** use a brim if the model requires a larger base for more stability, otherwise a skirt is fine. A raft helps if the bottom requires lots of stabilization.

## Print setup
### Filament change
Before starting a print, if the filament for the requested print is different than the one currently in place, heat the print head to the melting point of the current filament listed on the roll, typically `200-220C` for PLA and `235C` for PETG. There are presets available in the Sonic Pad's Preheating menu for both PLA and PETG that can be customized.
```
Preheating >> Preheating
```
Hold the filament gear release switch on top of the print head, remove the previous filament roll and adjust the temperature to the melting point of the new filament roll if it is higher than the previous filament. 
However, if the melting point of the new filament is lower (ie. going from PETG to PLA), leave the temperature at the melting point of the previous filament.
Hold the gear release switch, insert the filament and while still holding the gear release switch, push the filament in until filament starts coming out the nozzle. Then do the following:
```
Home >> Control >> Extrusion >> Select travel distance (mm): 25 >> Extrusion speed setting: Normal >> Extrude
```
Repeat until the only filament/color coming out of the nozzle is the new one. Adjust the temperature to that of the current filament if you are immediately starting the print, or set it to zero if you are not immediately starting it.

Be sure to put away the unused filament roll in the corresponding labeled vacuum-seal bag before placing it in the corresponding plastic bin in the filament cabinet. There are instructions in the vacuum sealing system box (green box) on using the vacuum pump to empty the air from the filament bags before storage.

### Leveling and Z-offset
It is generally a good practice to level the printer and set the z-offset (distance between nozzle and print bed) before every print. It is best to configure these settings with the nozzle and bed temperatures of the filament you intend to print with.
While you may find a different workflow that works for you to reliably level the printers, The Sonic Pad recommends running probe calibration, followed by bed screw adjustment, and lastly bed mesh calibration.

#### Probe Calibration
```
Home >> Configure >> Leveling >> Probe calibration
```
Press the Z up and down arrows to adjust the z-offset up or down as needed such that the distance between the nozzle and the print bed creates a very small but noticable amount of friction on a piece of paper. It helps to start with larger increments and advance to smaller and smaller increments as the nozzle gets closer to the bed.

#### Manual leveling
```
Home >> Configure >> Manual level
```
Select each corner sector, adjusting the bed leveling knobs as needed to achieve the same friction on the paper as in the Probe Calibration step. 

#### Auto leveling
```
Home >> Configure >> Auto level >> Start calibration
```
### Starting the print
Make sure the USB stick is inserted to the Sonic Pad. Apply a thin layer of glue stick to the area of the bed that the print will be printed on. 
If there is a large buildup of glue on the bed you may want to rinse and dry it before applying fresh glue. To start the print:
```
Home >> Print >> USB Stick >> [print file name] >> [printer symbol]
```
Once the bed and nozzle area heated, stand ready to pull away any stray plastic that has oozed from the nozzle to prevent it getting in the way of printing. Keep an eye on the print for the first few minutes to watch for failures or issues.

## Print processing
To remove a finished print from the print bed, remove the magnetic surface from the bed and gently bend it to release the print from the surface (be very gently, some prints may be fragile). 
If this does not release the print, carefully slice the paint scraper tool under the edge of the print, taking care not to damage it.
Side cutters and pliers can be used to remove the larger pieces of stringing and supports, while the rat tail files and sandpaper can be used to clean up the model further and add a smooth finish. 
If a piece breaks off during this process, consider trying to use the 3D pen with the same filament to weld the broken piece back on (unless the part must be a very specific tolerance or dimension or must withstand mechanical stress). 
If this does not work and neither does superglue or epoxy, the print may have to be re-done (unless the requester is fine with the damage).
When the model is sufficiently cleaned up, if the cleaning was done by a student assistant rather than the requester, place the finished print along with a note with the person's name on it in the bin behind the library front desk and then email them using the email in the spreadsheet entry letting them know that their print is complete (using the makerspace email alias). It is encouraged for the requestor to come to the makerspace and process their finished print themselves, if possible.
The email should look something like this:
```
Subject line: Your 3D print is complete
Hello,
The model that you requested to be printed in the Library Makerspace has been completed! You can pick it up in the Makerspace on the 2nd floor of the library.
Happy making, 
The Makerspace Team
```