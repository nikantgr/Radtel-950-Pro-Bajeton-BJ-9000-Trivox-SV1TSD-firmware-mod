# Apps manual for SV1TSD firmware v007 for the Radtel RT-950 Pro/ Bajeton BJ9000 / Radioddity Trivox


## Open an app

1. From the normal radio screen, press **MENU**.
2. Open **Setting**, highlight **12 Apps**, and press **MENU**.
3. Highlight the app you want and press **MENU**.

Tap the keys unless the instructions say otherwise. **UP**, **DOWN**, **LEFT** and **RIGHT** are the arrow keys. Where the guide says **top knob**, you can use it in place of UP and DOWN.

- **Active slot** means the selected A, B or C line on the radio screen.
- **VFO** means you tune by frequency. **Memory** means you choose a saved channel.
- **RX** means receive. **TX** means transmit. **Squelch** keeps the speaker quiet until a signal is strong enough. **Monitor** opens the speaker so you can also hear weak signals and background noise.

**EXIT** usually takes you back to the Apps menu. Transmit buttons in CW beacon and Morse use your active channel. Check the frequency before sending, and transmit only where you are authorized. In Frequency List and AIS, press it once to return from a subpage and again to leave the app.

## 1. Palantir

Use Palantir to look for activity across a wide range of frequencies. Each bar remembers the strongest signal the radio has heard at that part of the graph.

1. Open **Palantir**. It starts on the **18–999 MHz** overview.
2. Press a number to choose a range. For CB, press **1** to use the dedicated low-band path.
3. Let the graph sweep. Move the triangle under a peak with **Left/Right**, or press **\*** to jump to the tallest held bar.
4. Read the marked frequency. Press **MENU** to tune to it and return to the normal radio screen. If the screen says **Outside stock VFO limits**, the radio cannot tune to that frequency from the normal screen. Choose another peak or press **EXIT**.

| Key | Range in MHz |
| --- | --- |
| **0** | 18–999 overview |
| **1** | 18–64 |
| **2** | 64–108 |
| **3** | 108–137 |
| **4** | 137–174 |
| **5** | 174–225 |
| **6** | 225–400 |
| **7** | 400–470 |
| **8** | 470–580 |
| **9** | 760–999 |

| Key | Action |
| --- | --- |
| **Left / Right** | Move the triangle one column. Hold a key to move faster. |
| **\*** | Jump to the tallest held bar. |
| **#** | Clear the held peaks and sweep the current range again. |
| **MENU** | Put the marked frequency on the active slot and return to the normal display. This changes the slot from Memory to VFO if needed and follows stock band limits. |
| **EXIT** | Return to Apps. |

In the full **0 overview**, tall bars stand out more clearly from the noise at nearby frequencies. The number in **dBm** estimates the signal strength at the triangle. For example, −70 dBm is stronger than −100 dBm. The overview skips **76 to just below 108 MHz** and **580 to just below 760 MHz**. Press **2** to include the 76–108 MHz broadcast band in a dedicated sweep.

## 2. Waterfall

Use Waterfall to see how nearby signals change over time. Frequency runs left to right. New readings appear at the top and move down. Bright vertical streaks show activity that keeps returning on the same frequency. Dark areas are quieter.

1. At the normal radio screen, select the VFO or Memory channel near the signal you want to examine.
2. Open **Waterfall**. It centers the sweep on the active receive frequency when there is room on both sides. The starting step is **12.50 kHz**.
3. To enter a different center frequency, press **1**, then enter three MHz digits followed by up to five decimal digits. The radio inserts the dot. For **27.185 MHz**, enter **027185** and press **MENU**. Press **\*** to delete the last digit or **EXIT** to cancel.
4. Use **Left / Right** to move the triangle. The thin red line follows it through the plot, so you can line the marker up with a signal. Read the marked frequency at the top.
5. Press **0** to stop the sweep and listen at the marker. Press **\*** while listening to switch between AM and narrow FM.
6. Press **0** again to resume. Press **MENU** to tune the normal VFO to the marker or **EXIT** to return to Apps.

| Key | While sweeping | While monitoring |
| --- | --- | --- |
| **1** | Edit the center frequency. | Edit the center frequency. Confirming resumes the sweep at the new center. |
| **LEFT** / **RIGHT** | Move the sweep lower or higher and start a fresh graph. | No action. |
| **Left / Right** or **4 / 6** | Move the marker left or right by one bin. Hold an arrow to move faster. | Move the marker and listen at the new frequency. |
| **UP** / **DOWN** or top knob | Move the entire sweep higher or lower and start a fresh graph. | No action. |
| **\*** | Select a smaller frequency step. | Switch between AM and narrow FM. |
| **#** | Select a larger frequency step. | No action. |
| **0** | Pause and listen at the marker. | Stop listening and resume the sweep. |
| **MENU** | Return to the normal display tuned to the marker if stock limits allow it. | Same. |
| **EXIT** | Return to Apps. | Stop listening and return to Apps. |

The available steps are **2.50, 5.00, 6.25, 8.33, 10.00, 12.50, 25.00 and 50.00 kHz**. A smaller step covers a narrower slice. Monitor starts in AM below **30 MHz** and from **108 MHz to just below 137 MHz**. Broadcast wide FM and HF USB/LSB use their dedicated stock radio modes.

## 3. CW beacon

CW beacon sends your typed Morse message over the radio, either once or at a set interval. It uses the active slot's transmit frequency and saved power setting, including from Memory.

### Send once

1. Select the intended VFO or Memory channel on the normal radio screen.
2. Open **CW beacon** and check its displayed **TX** frequency.
3. Press **MENU**, type a message with the keypad, then press **MENU** again to finish. The **Text editor for CW beacon and Morse** section explains how to type with the number keys.
4. Press **1** to send. **ON AIR** shows while sending. Use **EXIT** to stop and leave the app, or press another app key to cancel the current send and stay in the app.

### Send on a timer

1. Enter and confirm a message.
2. Press **3**. Use **UP/DOWN** or the top knob to set the interval from **1 to 30 minutes**. Press **MENU** or **3** to finish.
3. Press **2** to start the countdown. The first send happens when the interval expires. Press **2** again while waiting to turn repeat off. Editing the message or cancelling a send also turns repeat off.

| Key | Main screen action |
| --- | --- |
| **MENU** | Open the text editor and turn repeat off. |
| **1** | Send the message once. |
| **2** | Turn timed repeat on or off. |
| **3** | Open the interval editor. In that editor, press **3** or **MENU** to finish. |
| **UP** / **DOWN** or top knob | Change speed from **5 to 30 WPM**. In the interval editor, change the minutes. |
| **EXIT** | Stop sending or waiting and return to Apps. |

The app starts at **15 words per minute (WPM)** with a **10-minute** repeat interval. Repeat starts off. If you see **RX** or **No TX frequency**, choose a channel with a transmit frequency. If you see **Select FM for TX**, set the channel to FM before reopening the app. Use **1** to send from the app.

## 4. Morse

Morse can play your text on the speaker, give you a random practice group, decode received Morse, or send text over the radio.

### Practice or listen

1. Open **Morse**. For speaker practice, press **MENU**, type a message, then press **MENU** to finish.
2. Press **2** to hear your text locally, or **3** to hear a random five-character group. The answer appears when the group finishes.
3. For decoding, first tune the radio to the signal before opening Morse. Read the **HEARD** line. Press **\*** to switch between **HEARD CARRIER** and **HEARD AUDIO**. Carrier mode looks for the signal turning on and off. Audio mode looks for tones in the received signal.
4. If audio tones are missed, try **4** to lower the threshold. If noise produces false letters, try **6** to raise it.

For an over-the-air send, enter and confirm your message, check the displayed TX frequency, then press **1**. Morse uses the same slot and TX rules as CW beacon.

| Key | Main screen action |
| --- | --- |
| **MENU** | Open the text editor. |
| **1** | Transmit the typed message once. |
| **2** | Play the typed message through the speaker. |
| **3** | Play a random five-character group, then show the answer. |
| **0** | Clear the received text in **HEARD**. |
| **\*** | Switch the decoder between carrier and received audio. |
| **4** / **6** | Lower or raise the audio detection threshold. |
| **UP** / **DOWN** or top knob | Change speed from **5 to 40 WPM**. The app starts at **15 WPM**. |
| **EXIT** | Stop any activity and return to Apps. |

While a message or practice group is playing or sending, a recognized app key cancels it. **EXIT** cancels and leaves the app.

### Text editor for CW beacon and Morse

Press **MENU** to enter or finish editing. A message can hold **20 characters**.

| Key | Letters mode action |
| --- | --- |
| **0** | Enter a space. |
| **1** | Cycle through **1 /**. |
| **2** | Cycle through **A B C 2**. |
| **3** | Cycle through **D E F 3**. |
| **4** | Cycle through **G H I 4**. |
| **5** | Cycle through **J K L 5**. |
| **6** | Cycle through **M N O 6**. |
| **7** | Cycle through **P Q R S 7**. |
| **8** | Cycle through **T U V 8**. |
| **9** | Cycle through **W X Y Z 9**. |
| **\*** | Delete the last character. |
| **#** | Switch between letters and numbers. In numbers mode, each digit enters itself. |
| **UP** / **DOWN** or top knob | Change the last character by stepping through the available characters. |
| **MENU** | Finish and return to the app's main screen. |
| **EXIT** | Leave the app. |

Tap the same number repeatedly within about **three quarters of a second** to cycle through its letters. To use the same key for the next character, wait about a second. For example, press **2** three times quickly for **C**, wait, then press **2** once for **A**.

## 5. Satellites

Use **Satellites** to listen as a satellite crosses your sky. The radio adjusts its receive frequency as the satellite moves. This adjustment is called **Doppler correction**. The app is receive-only.

Pick one of these two ways to use it.

| What you want to do | What you need | Where to start |
| --- | --- | --- |
| Listen to the ISS with a sky plot | A Windows PC, the **RT950 ISS Uploader**, and your listening location | Upload the passes, then press **5** in Satellites |
| Listen to a satellite using a pass time from another tracker | The local rise time and maximum elevation for your location | Use the main Satellites screen |

**Rise time**, sometimes called **AOS**, is when the satellite first comes above your horizon. **Maximum elevation** is how high it gets during the pass. **0°** is on the horizon, **45°** is halfway up, and **90°** is straight overhead. An orbital pass tells you when the satellite is reachable. The radio may stay quiet if its transmitter is off or nobody is using it.

### Upload ISS passes from a Windows PC

1. Open **RT950 ISS Uploader** on the PC. Enter the **latitude** and **longitude** of the place where you will listen, in decimal degrees. North and east are positive. South and west are negative. You can also click **Use my location**, allow location access in Windows if prompted, and check that the coordinates match where you will listen.
2. Keep **Local TLE (optional)** empty to download fresh ISS orbit data over the internet. A **TLE** is two lines of orbital data that the uploader uses to predict when the ISS will pass over you. If the PC is offline, use **Browse** to choose a current ISS TLE file.
3. On the radio, open **Setting → 12 Apps → 5 Satellites**. Press **8** for the USB programming cable or **9** for Bluetooth. Wait for **Waiting for utility**.
4. On the PC, choose **Cable** and select the cable's COM port. For wireless, choose **Bluetooth**, click **Enable PC Bluetooth** if needed, click **Find devices**, and select the radio.
5. For a first connection, click **Test link**. At **MENU confirms save** on the radio, press **MENU**. **Link test passed** means the PC and radio can talk. Press **5** and reopen the same import screen with **8** or **9** before the real upload.
6. Click **Send ISS passes**. The radio shows how many passes arrived and the first rise time. Press **MENU** to save. Wait for **Catalog saved**, then press **5** to return to the main Satellites screen.
7. Press **5** again to open the ISS plot. The radio can store up to **10 ISS passes**. Upload a fresh catalog if the times have passed, you move to another listening location, or you update the firmware.

The app uses the location entered on the PC. You can use the ISS plot with the radio's GPS off. Closing Bluetooth import restores the radio's previous Bluetooth setting.

### Example. Waiting for the ISS

Suppose your plot shows a rise time of **17:40 UTC**. The example uses an invented pass time. Use the date and time shown on your own radio.

1. Convert **17:40 UTC** to your local 24-hour time. If your local clock is **UTC+2** that day, be ready at **19:40 local time**. Use the offset in effect on the day of the pass.
2. Go somewhere with a clear view of the sky a few minutes early. In Satellites, press **5**. Use **UP/DOWN** or the top knob to choose the pass you want.
3. For voice through the ISS repeater, use **0** to select **FM repeater**. Press **6** if you want to see the direction and elevation instead of the frequency. On the sky plot, the outer ring is the horizon, the center is directly overhead, and the yellow dotted path is the predicted track.
4. Wait with the plot open. At **19:40 local time** in this example, press **MENU**. Your button press starts the pass timer and opens receive audio. If the target shows **270°** at **20° elevation**, point west and slightly above the horizon. Follow the moving dot as the pass continues.
5. Press **MENU** to stop early, **5** to return to the Satellites main screen, or **EXIT** to return to Apps. If you have the right pass and hear only hiss, check that the selected ISS service is scheduled to be active.

| Key | ISS plot action |
| --- | --- |
| **UP/DOWN** or top knob | Choose a saved pass while tracking is stopped. |
| **MENU** | Start at rise time or stop tracking. |
| **0** | Cycle through ISS downlinks. |
| **6** | Switch between the tuned frequency and the target direction and elevation. The direction is relative to true north. |
| **5** | Stop and return to the Satellites main screen. |
| **EXIT** | Stop and return to Apps. |

| ISS plot downlink | Nominal frequency | What to expect |
| --- | --- | --- |
| FM repeater | 437.800 MHz | Voice when the repeater is active and in use |
| VHF packet | 145.825 MHz | APRS or packet bursts |
| Crew voice | 145.800 MHz | Occasional scheduled voice or other announced events |
| SSTV | 437.550 MHz | Picture tones during a scheduled SSTV event |
| UHF packet | 437.825 MHz | Packet bursts when active |

The plot's **SSTV** downlink lets you listen to the picture tones with Doppler correction. To draw a Robot 36 picture on the radio, use the separate **SSTV** app.

### Follow a pass without a PC upload

1. In a satellite tracker, set your listening location. Write down the **rise time** and **maximum elevation** for the satellite you want.
2. In the Satellites main screen, use **UP/DOWN** or the top knob to pick the satellite. Set the nearest maximum elevation with **\*** and **#**. For a pass that peaks at **32°**, use **30°**.
3. Wait until the published rise time and press **MENU**. The app will tune as the pass progresses. For example, if the tracker gives **21:05 local time** for SO-50, choose **SO-50**, set its maximum elevation, and wait until **21:05** to start.
4. If you pressed Start late, press **1** once for each five seconds you want to advance. If you pressed Start early, press **3** to move the tracker back five seconds. Press **MENU** to stop early.

| Main-screen preset | Nominal FM downlink |
| --- | --- |
| ISS FM | 437.800 MHz |
| ISS APRS | 145.825 MHz |
| SO-50 | 436.795 MHz |
| AO-123 | 435.400 MHz |
| PO-101 | 145.900 MHz |

| Key | Satellites main-screen action |
| --- | --- |
| **UP/DOWN** or top knob | Select a preset before starting. |
| **\*** / **#** | Lower or raise maximum elevation by 5°, from 5° to 90°. |
| **MENU** | Start at rise time or stop tracking. |
| **0** | Toggle FM Monitor on the selected preset's fixed downlink. |
| **1** / **3** | Advance or delay tracking by five seconds. |
| **5** | Open the ISS plot. |
| **8** / **9** | Open cable or Bluetooth import. On the import screen, **MENU** confirms, **5** returns to Satellites, and **EXIT** returns to Apps. |
| **EXIT** | Stop receiving and return to Apps. |

If you see **No ISS pass data loaded**, upload a catalog or use the manual method. If the uploader cannot connect, check that the radio is on the matching **8 Cable** or **9 BT** screen and that the PC has selected the right COM port or Bluetooth device. If a link test works and the next send fails, leave Import with **5** and reopen it before sending again.

## 6. Last heard

Use **Last heard** when you heard a call and want to see which channel it came from. It shows the last seven receptions across **A, B and C**, newest first. Each row shows where the radio heard the signal, how long ago it happened, and how long it lasted. The list is temporary.

1. Open **Last heard**. The radio checks all three slots in turn while the app is open. An entry is made when the receiver's squelch opens.
2. Highlight a row with **UP/DOWN** or the top knob.
3. Press **MENU** to tune your active VFO to the logged frequency if the stock band permits it. The letter in the log tells you where the signal was heard.

| Key | Action |
| --- | --- |
| **UP** / **DOWN** or top knob | Move through the log. |
| **MENU** | Tune to the selected reception and return to the normal display when stock limits allow it. |
| **0** | Clear the log. New receptions can appear immediately afterward. |
| **EXIT** | Stop the temporary three-slot watch and return to Apps. |

If you see **No receptions yet**, wait for a signal strong enough to open squelch. Background hiss from Monitor does not count as a reception.

## 7. Frequency list

Frequency list opens on the **category list**. Each category, such as **PMR446**, opens its own **channel list**.

1. Highlight a category with **UP/DOWN** or the top knob. Press **MENU** to open it.
2. Highlight a channel. Keep that list on screen and use the number shortcuts.
3. For example, in **PMR446**, highlight **PMR 1** and press **1** to hear it with squelch held open. Press **2** instead to wait quietly on that channel. Press **3** to scan the entire PMR list.
4. Look for **SCAN** and the current frequency at the bottom. **SCAN RX** means the radio has stopped to play a signal. The highlighted channel stays in place for **1** and **2**. Scanning resumes about **0.6 seconds** after the signal drops. The border shows which mode is active. Press **1**, **2**, or **3** to switch modes. Press **EXIT** to stop reception and return to the frequency categories. Press **EXIT** there to return to Apps.

| Key | Category list | Channel list |
| --- | --- | --- |
| **UP** / **DOWN** or top knob | Move through categories. | Move through channels. This stops single-channel listening. During a scan, the arrows leave the scan running. |
| **MENU** | Open the highlighted category. | No action. Use **1**, **2** or **3** directly. |
| **1** | No action. | **Monitor** the highlighted frequency immediately through the speaker. |
| **2** | No action. | **SQL** waits silently on the highlighted frequency until squelch opens. |
| **3** | No action. | **Scan** the list from the highlighted frequency and wrap around after the last channel. |
| **0** | No action. | Stop reception or scanning and go back to categories. |
| **EXIT** | Return to Apps. | Stop reception or scanning and return to the frequency categories. |

For CB, simply select the appropriate preset and start listening or scanning. The app handles the band change.

**Scan** skips the 6 m calling frequency, **52.525 MHz** in **Canada Calling** and **US Calling**. The entry remains available with **1 Monitor** and **2 SQL**.

## 8. Ham reference

Use **Ham reference** for quick lookups while operating the radio. Press a number to choose a page and use the arrows to see more entries.

| Key | Action |
| --- | --- |
| **1** | Phonetic alphabet, such as **A Alfa** and **B Bravo**. |
| **2** | Q codes, such as **QRM** for interference and **QTH** for location. |
| **3** | RST signal reports for readability, strength, and tone. |
| **4** | Morse for letters, digits and common signs. |
| **\*** / **#** | Go to the previous or next page and start at its top. |
| **UP** / **DOWN** or top knob | Scroll one line at a time. |
| **EXIT** | Return to Apps. |

## 9. SSTV

Use **SSTV** to receive pictures over the radio. The RT-950 draws **Robot 36** pictures in color as they arrive. One picture takes about **37 seconds**, including the opening tones.

1. Select the receive frequency on the normal radio screen and set **RX Modulation** to **FM**.
2. Open **Setting → 12 Apps → SSTV**. Check the frequency at the top. The app listens continuously in **Robot 36**.
3. To try it with a second radio, send a complete image in **Robot 36** on the same frequency. On Android, **SSTV Encoder** can generate the tones for the transmitting radio. Press **0** on the RT-950 if you want to hear what is being received.
4. If you open the app after the picture begins, it uses the repeating line tones to start drawing the remaining picture. It keeps listening for the next picture.

| Key | Action |
| --- | --- |
| **0** | Toggle the speaker. The decoder receives audio in either setting. |
| **1** | Cycle through **437.550 MHz**, **145.800 MHz**, and the active channel. |
| **#** | Clear the picture and restart Robot 36 reception on the current frequency. |
| **EXIT** | Stop reception and return to Apps. |

### Receive SSTV from the ISS

1. Check the event announcement for the **frequency** and **picture format**. The format must be **Robot 36** for the radio to draw a picture.
2. Open **SSTV** and press **1 ISS** once for **437.550 MHz FM**. Press **1** again for **145.800 MHz FM**, or a third time to return to the active radio channel. Check the frequency at the top after each press.
3. Open the app before the announced pass and leave it listening. **0 Audio** lets you hear the tones. The decoder also runs with the speaker off.
4. If the event uses **PD120**, use an external decoder such as the Robot36 Android app. If Doppler shift puts the signal too far from the preset, leave SSTV, tune to a slightly corrected frequency in FM, and reopen SSTV on the active channel.

The presets temporarily retune the receiver. **EXIT** returns to Apps and restores the previous receive settings. Changing presets clears the picture so the app can start decoding on the new frequency.

### If the picture stays blank

| Screen reading | What it tells you |
| --- | --- |
| **Stock RX unavailable** | Return to the normal screen, select the desired FM channel, verify that it receives there, and reopen SSTV. |
| **ISS RX unavailable** | Check that the normal radio is idle and reopen SSTV. |
| **ADC** | The approximate capture rate in samples per second. It should be near **48,000** while the app waits. |
| **PP** | Peak-to-peak audio level. Noise can also make this number change. |
| **R** | Raw signal strength. It can rise on a carrier even when the decoder receives no usable SSTV audio. |
| **T** | The most recent tone estimate in Hz. A clean Robot 36 header starts with a **1900 Hz** tone. |
| **OV** | Audio overruns since opening or resetting the app. It should stay at **0**. A rising count means samples are being lost. |

If you hear clear SSTV tones but the picture stays blank, check that the sender is using **Robot 36**, then press **#** and try a fresh picture.

## 10. Grid Square

1. Open **10 Grid Square** from the **Apps** menu.
2. The app powers on the radio's GPS if needed and shows **Waiting for GPS fix**. For the first fix, give the radio a clear view of the sky.
3. When a fresh fix arrives, the app calculates and displays a six-character Maidenhead locator. GPS returns to its previous state. If GPS was already on, it stays on.

| Key | Action |
| --- | --- |
| **UP / DOWN** | Increase or decrease the locator length by one pair, from 2 to 12 characters. |
| **MENU** | Switch between the GPS coordinates and the grid cell bounds and centre. |
| **#** | Request a fresh GPS fix. |
| **EXIT** | Return to Apps. If GPS is still acquiring, restore its previous state. |

A grid square is an area on the map. A locator such as **KM19re** is its short code. Six characters are enough for most radio contacts. More characters identify a smaller area. On the bounds screen, **Cell centre** is the middle of that area.

## 11. AIS

Use **AIS** to receive position and identification reports sent by vessels.

### Choose a channel and listen

1. Open **Setting → 12 Apps → 11 AIS**. The radio starts listening on **AIS 1 (161.975 MHz)**.
2. Watch the vessel list. If it stays empty, press **2** to listen on **AIS 2 (162.025 MHz)**. Check the channel and frequency at the top of the screen.
3. Press **1** any time you want to go back to AIS 1. The radio stays on the channel you select. Switching channels keeps the vessels you already found in the same list.
4. From the vessel list, press **EXIT** to leave AIS. The radio restores the receive settings you were using before you opened the app.

### Find a vessel

1. Wait for a numbered entry. The app keeps the **20 most recently heard vessels** while it is open. The newest report moves that vessel to the top.
2. Use **UP/DOWN** to highlight an entry. Each entry shows its nine-digit **MMSI**, speed in **knots**, and seconds since its latest report. You may see only the MMSI at first. The name appears when the radio receives the vessel's separate identification report.
3. Press **MENU** to open its details. You can see coordinates, speed, course, heading, and other information the vessel has sent, such as call sign, dimensions, or destination. Press **EXIT** to return to the list.

### Find how far away it is

Press **3 GPS** and give the radio a clear view of the sky. **Waiting for GPS fix** stays on screen until the radio gets a fix. Open a vessel's details to see its approximate distance in **nautical miles (NM)** and bearing in **degrees from north**. For example, **270 degrees** is west. The vessel must also have sent its position.

AIS leaves GPS as it finds it when you open the app. After getting a fix, cancelling, or leaving AIS, the app restores the previous GPS state. It uses that one fix for distance and bearing. Press **3** again if you have moved and want a fresh fix. Vessel speed comes from the AIS report and is available with GPS off.

| Key | Action |
| --- | --- |
| **1** | Listen on AIS 1 at **161.975 MHz**. |
| **2** | Listen on AIS 2 at **162.025 MHz**. |
| **3** | Request a GPS fix or cancel a fix already in progress. |
| **UP / DOWN** | Move through the vessel list. |
| **MENU** | Open the highlighted vessel's details. |
| **\*** | Open diagnostics or return from diagnostics to the list. |
| **EXIT** | From details or diagnostics, return to the list. From the list, leave AIS and return to Apps. |

### If the list stays empty

Press **\*** and look at **Frames OK**. This counts packets that passed their checksum. **Sync** counts possible packet starts. **Bad FCS** counts candidates that failed validation. **ADC Hz** should be near **38,400** and **Overruns** should stay at zero. Check the selected channel at the top. Allow time for vessels to report before trying the other channel. The list is temporary and starts empty each time you open AIS.
