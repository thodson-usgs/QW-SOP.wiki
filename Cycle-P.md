# Cycle P Maintenance

## Cleaning

### What you will need:
*	~10% bleach solution
*	Water (Tap or DI)
*	Tubing/Syringe
*	Cycle replacement parts kit
*	Computer/Cycle RS-232 cable
*	Cycle Host Software

### Steps:
1.	Remove the blue plastic protective cover. Disconnect the tubing that goes to the S-inlet from the filters. Using a separate piece of tubing; attach it to syringe and pull bleach solution through the tube. Next attach opposite end to S-inlet on sensor. Disconnect syringe and put that end of the tubing into the bleach solution. NOTE: Some air is ok, but try to minimize the air in the line. Basically you want to create a line full of bleach going into the S-inlet.
2.	Attach your computer to the sensor using the Cycle RS-232 cable. You may have to power the sensor with a battery from the hookups on the RS-232 cable if you are not attached to the SDI-12 cable (i.e. sensor in the office for maintenance).
3.	In Cycle Host click the “Get Settings” button. If you are connected the Host and Cycle Time/Date should be displayed. NOTE: You may get a message saying “Cycle differs from host by XXX seconds. Do you want to sync to host?” If your computer is in CST (not CDT) say yes.
4.	Go to the “Settings” tab located underneath the offload directory location. In the bottom left corner of is a box that says “Pump Controls”. For cleaning you will be using the S-Pump ONLY so make sure that box is checked. No other pumps should be checked. Put in ~1500 pumps into the “Num Pumps” box and hit “Run Pumps”. Under the Host/Cycle times is a “Flush Timer” which will let you know how long that will take to run. IMPORTANT! Watch the exhaust line for a drop of water synchronized with a clicking sound from the pump (about one per click). Some air is normal and usually works itself out after a few pumps. If you do not have drops of water or the water stops, the sensor may have too much air in the sensor for the pump to work. In this case attach the 1/16” pipe adapter from the Cycle replacement parts kit to the syringe. Next attach the exhaust line tubing to the adapter and pull about 10-15CC worth of pressure on the syringe. Water should start coming out along with the air. Once little to no air is coming out disconnect the syringe. The pump should now work correctly with about one water drop per click.
5.	For best results let the pumps finish and allow the sensor to sit. This allows the bleach time to remove the reaction chamber staining. If you are concerned the chamber is extremely stained run another 1500 S-pumps of bleach after a couple of hours of letting it sit. You can disconnect power to save your battery. IMPORTANT! The length of time the sensor should sit with bleach in it is related to how fresh your bleach solution is. If your bleach solution was mixed with water over a week ago then the solution will be weak and you may have to let it sit overnight to get good results.
6.	After letting the sensor sit disconnect the tubing from the bleach solution and S-inlet. Rinse the tubing and syringe with tap or DI water to get residual bleach off. Reconnect the tubing using the same technique as in Steps 1 - 4 trying to minimize air bubbles, but with DI water this time. Run the S-pump for about another 1000-1500 pumps. This is a final rinse before the sensor is clean and ready for deployment. Lastly, push some water into the tubing still connected to the filters you disconnected at the start of the cleaning and reconnect it as fast as possible to the S-inlet. Again this is to try and minimize air bubbles in the sample line. Once all tubes are full of water and reconnected put the blue plastic cover back on.
7.	OPTIONAL FOR BETTER PERFORMANCE: It has been found that putting it in something that holds water about halfway up the sensor (5-gallon bucket) and running a priming sequence in the 5 gallon bucket works best for removing air bubbles. This does not replace the priming sequence when you deploy the sensor on site.

## Downloading Data

BACKGROUND: Downloading the data files from a Cycle is the only way to determine how well the sensor worked over its last deployment. The data is used in conjunction with the Cycle Host software to look at the individual reaction curves during a deployment. If you have been trained on what to look for in a reaction curve this is the most effective way to diagnose problems and Cycle performance. Each deployment will store every reaction curve (every sample) as a single text file along with one summary file per deployment. Due to the fact that every reaction creates its own text file (at 2hr interval over a month’s span that’s 360 text files), and the processing power of the Cycle is so low, downloading the data can take hours! As of 8/1/16 Wetlabs has no plans to address this fact and flat out said it isn’t high up on the priority list. Therefore, the most time efficient way to download the data files is while the sensor is sitting with the bleach solution inside it. Start the offload before you leave the office for the day or in the background while working on something else.

1.	Go to the “Files” tab and click the button that says “Refresh Root Directory Listing”. A number of folders will appear with numerous text files inside.
2.	Make sure you are offloading the files to your desired computer location. To the right of the “Host Computer Offload Dir” will be three dots. Click them to browse to your location. Usually having a folder per site is ideal.
3.	Click the folder you want to offload and then the “Offload Selected File(s)/Dir” button. Are you sure? Yes. Green bar will start moving in the bottom telling you what file it is on.
4.	ADVICE: Don’t let your computer turn off while offloading. Nothing is worse than expecting it to be done and nothing has happened yet. If you have to stop it for some reason hit the “Cancel offload/refresh” button. To resume you will need to select the files you still want instead of the entire folder. If you select the folder it will start over.

## Changing Filters and Cartridges

Changing the filters and cartridges doesn’t technically need any extra preparation, but it is highly recommended you follow these steps. Changing cartridges/filters introduces extra air bubbles into the sensor. Provided there are not a lot of bubbles they will work themselves out of the sensor after a couple of runs if you cannot do these steps. You’ll just lose your first couple of sample runs.

1.	Make sure you are connected to the sensor (see cleaning step 3), and go to the settings tab.
2.	In the bottom left where you previously selected the “S” pump now select “Cal, R1, R2” all 3 at the same time. If your sensor is submerged or you have water connected to the “S” inlet you can have the “S” selected also, but it isn’t necessary.
3.	Run pumps “Cal, R1, R2” for 150 pumps. (NOTE: Be careful with the exhaust line in this instance. It will be nearly pure acid.)
4.	For the new filters, make sure you push some extra water through them. Also make sure you do the final 1500 “S” pumps with the filters attached. This will help pull out the air.

## Deployment

1.	First thing you’ll want to do is create a new directory under the “Files” tab. Click the “Create new on board dir” button. The folder name should have something to do with the site name and a number that goes up sequentially. You are only allowed 8 characters. I find it most useful to include site identifier and date. Example: LK170310 (Lick Creek 2017 Mar. 10th)
2.	Go to Tools > Deployment Wizard. Select the Synchronous Slave Mode. Click next.
3.	A number of options appear. You’ll want to select yes to the first three options “Synchronize cycle clock, reset sample counter, reset power consumption”. NOTE: Make sure your computer is in CST if you are going to synchronize the clock.
4.	Select the new directory you just made.
5.	Instrument units should always be mgP/L.
6.	Reset the reagent cartridges only when you change them.
7.	If “Selected data directory already exists” appears just say yes. If “reset sample counter appears” also say yes.
8.	Select your start prime time whenever the sensor will be back in the water on site.
9.	Cal frequency is always 6.
10.	Do not skip prime.
11.	May say “non-recommended settings” just say continue.
12.	You do not need any results reports.
