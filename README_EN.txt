Welcome to the Match Tracker Pro user guide! ⚽📊


This program is an easy-to-use match analysis tool that runs directly in your web browser. No installation or registration is needed, and because the data is stored on your own computer, it works flawlessly even without an internet connection, right at the side of the pitch. (Internet is only needed for YouTube videos, the MLSZ database import and the report chart.)


This guide shows you step by step how to get the most out of the program.


1. Getting started: the main menu and the modules
When you open the program, the main menu greets you, where you can choose what kind of data you want to record.


⚽ Basic stats (Field Tilt): For recording classic match events (Shot on target, Goal, Corner, Final third pass, Offside, Foul).


📊 Possession & passes: A module for measuring possession time and passing. Here you count each team's successful passes and uninterrupted pass sequences.


⚙️ Custom Coding Panel: If the two above are not enough, you can create your own buttons here (e.g. pressing, build-up, transition).


📄 Generate post-match report: Creates a printable match report (which can be saved as PDF) from the coded data (see section 8).


🌐 Language (HU / EN): Use the HU / EN buttons in the top right corner to switch between Hungarian and English at any time, even while coding. The program remembers your choice. The language switch affects the interface and the text of the post-match report. The CSV export is always in English. Older CSV files with Hungarian headers and older project files can still be loaded.


ⓘ Help: click the ⓘ icon next to the language switch to open this guide inside the program at any time, in the selected language.


2. The two main modes: LIVE vs. POST-MATCH
Whichever module you enter, you must first choose at the top how you are working. Warning: switching between the two modes deletes the data recorded so far in that module, so always set this at the very start! (Tip: if you want to switch from live to post-match, save the project (see later) and then load it back.)


🔴 LIVE mode (during the match, at the side of the pitch)


The clock follows the internal time of your computer/tablet. Once started, it cannot be stopped (after all, a real match doesn't stop either).


Ideal for coding events from the stands or the bench.


🎬 POST-MATCH mode (video analysis at home)


The video sync settings appear (Video URL, speed, seeking), and if you enter a video, it is embedded above the clock.


You can stop the clock at any time, speed up playback (e.g. 1.5x) and jump in time (-5 s / +5 s).


The big clock shows the video player's time, with the match time and the half shown in smaller text below it.


3. How to code a match (step by step)
A) Starting the match
Enter the module of your choice and select the mode (Live or Post-match).


Press the green START button (or the Space key). The clock starts (in post-match mode with a video, the video starts too).


When an event happens on the pitch, click the matching button or press the letter shown next to the button on your keyboard (e.g. 'Q' for a Home shot on target).


The recorded event appears immediately with its exact timestamp in the "Recent events" log at the bottom of the screen.


B) Half-time and end of the match
When the referee blows for half-time, let the clock keep running in Live mode.


When the second half starts, press the white START 2ND HALF (45:00) button. The clock automatically jumps to 45:00 and continues from there. In post-match mode with a video, the video jumps to the "2nd half video start" time.


At the end of the match press the END MATCH button to download the data.


C) Made a mistake? No problem!
If you pressed the wrong button by accident, just click the ↩ UNDO (Z) button (or press the Z key). This immediately deletes the last event and, in post-match mode, resets the clock (and the video) to the time of the deleted event. You can even undo the start of the second half with it!


4. Using the Possession module
The Possession module works a little differently from the others, because here we follow continuous ball possession.


Setting possession (keys 1, 2, 3): You always need to indicate who has the ball (Home, Out of play or Away). Click the boxes or use the number keys.


Counting passes (keys Q, E): Press the button for every successful pass. The system automatically counts the length of the sequence (how many passes in a row).


End of sequence (keys A, D): If the team loses the ball (or it goes out), close the sequence.


Tip: The program is smart. If the ball is "Out of play" but you press the Home pass (Q) button, it automatically gives possession to the home team, no need to switch it separately! The same goes for passes: when possession changes, the system automatically closes the previous sequence, so you don't even need to use the end of sequence button.
Example: the home team made three passes, then the away team won the ball. It is enough to click away possession, and the home pass sequence is closed as well.


Metrics calculated by the module (per team, always computed from the recorded rows):
 - Opponent passes per regain: the opponent's successful passes divided by the team's regains. A regain is when possession goes directly from the opponent to the team. If the ball was "Out of play" before (or after half-time), it is a restart, not a regain. Lower means the opponent gets fewer passes per regain.
 - Possessions with a completed pass (%): the team's closed pass sequences divided by the possession changes to the team.
 - Average passes per sequence: the team's successful passes divided by its closed sequences.
 - Longest pass sequence and possession share (time based).
Important: "Opponent passes per regain" is not PPDA. This tool has no pitch locations or defensive-action tags, so it counts all opponent passes per regain from the opponent.


5. Saving and loading a project (continuing your work)
Can't finish the match in one sitting? Or you started at the pitch and want to finish from video?


Save: With the 💾 Save project button at the top of the module you can download a .json file. It contains all events so far, the clock position and the video link.


Load: Later, open the program, enter the same module and press the 📂 Load button. Select the .json file and you can continue the analysis you started earlier.


Important: Loaded projects always open in Post-match mode, with the clock stopped, waiting for you to set up the video and continue! If there was a video link, the video is loaded automatically at the saved position.


6. Embedded video and synchronisation
In post-match mode you get a complete video analysis system:


Paste the match's YouTube link (or a direct .mp4/.webm video file link) into the Video URL field. The video appears above the clock.
If the video is on your computer (downloaded), use the 📁 Local video button. This also works without internet. (The program does not remember the local file – after reopening you need to select it again. CSV links still use the link entered in the Video URL field.)


Find the point in the video where the 1st half starts (e.g. at minute 3 of the video). Enter 03:00 in the 1st half video start box. (Do the same for the 2nd half.)


The video and the clock are synchronised in both directions:
 - The START / PAUSE button (Space), the -5 / +5 s buttons (arrow keys), manual time entry, the 2nd half button and Undo all control the video as well.
 - If you play, pause or seek directly on the video, the clock follows.
 - The speed selector also sets the video's playback speed.
 - In post-match mode, clicking an event in the "Recent events" list starts the video 3 seconds before that event.
 - Hotkeys keep working after you click on the video (the program takes the focus back).


Layout with video: on a wide screen (at least 900 px) the home buttons go to the left, the video and clock to the middle and the away buttons to the right, so you can see the video and the buttons at the same time. Use the Size buttons below the video (Small / Medium / Large) to set the video width. Click "⚙ Video / sync settings" to collapse the settings panel and save space.


Video in a separate window (e.g. on another screen): press the "⧉ Video in separate window" button. The video opens in a new window at the same position – drag it to the other monitor and resize it as you like. The clock is also shown at the top of the window. Synchronisation works the same way, and hotkeys work in that window too. If you close the window (or press the "↩ Bring video back here" button), the video returns to the main page. If the window does not open, allow pop-ups for this page in your browser.


The big clock shows the video time. If you click on the big clock, you can type a time (e.g. 12:45) to jump to. Always enter it as minutes:seconds (e.g. 1:12:12 must be entered as 72:12)!


If you notice along the way that the video is 5 seconds off, just change the start time at the top. The program automatically corrects the timestamps of all your previous events!


IMPORTANT – YouTube "Error 153": Since 2025 YouTube does not always allow playback when the program is opened as a file (double-click, file://). If this error appears in place of the video:
 - download the video and use the 📁 Local video button, or
 - open the program from a web server (e.g. uploaded to GitHub Pages / Netlify).
If the video cannot be played, the clock keeps working the old way, without video.


7. Export (the downloaded data)
With the 💾 EXPORT DATA (CSV) button at the bottom of the screen you can export your work to Excel or another spreadsheet program. There is a single, detailed format, and the CSV is always in English (regardless of the interface language):


The start of the file contains the video link and the video start times of the halves (Video URL, 1st Half Video Start, 2nd Half Video Start), followed by the event table: Module, Match Time, Video Time, Half, Team, Event, Detail, Video Link, Side.
Events appear with their English names (e.g. Shot on target, Goal, Corner, Final third pass, Offside, Foul, Successful pass, Sequence end, Possession change, Second half). Your own custom tags appear with the names you gave them.
If you entered a video URL, a clickable link is generated for every event in the Video Link column. Just click it in Excel and the video starts exactly at the shot or the pass!
The Team column contains the team name you entered, the Side column the side (Home / Away) – the post-match report uses the latter to recognise the teams.
The program remembers the most recently entered team names, age group and date, so at the next export you only need to confirm them.


8. Post-match report
Use the 📄 Generate post-match report button in the main menu to create a printable report (which can be saved as PDF).


A) Data from the MLSZ database (auto-fill)
Paste the match's MLSZ database link (e.g. https://adatbank.mlsz.hu/match/...) and press the Load data button. The program fills in: competition and round, date and kick-off time, venue, referee, team names, final score, half-time score, goalscorers (with minutes and own goals marked) and the team crests.
If automatic downloading fails (browsers often block reading other sites directly for security reasons), use Manual paste: open the link, press Ctrl+A, then Ctrl+C, and paste (Ctrl+V) into the box – the fields are filled in the same way.
Every filled field can be freely corrected afterwards.


B) Statistics data
If you don't upload a file, the report is built from the current session data (Basic stats and Possession module) – no export needed.
You can also upload CSV files (Basic stats CSV and Possession CSV). Older CSV formats (e.g. earlier PPDA_….csv files) work too; the metrics are always computed from the rows, the summary block at the end of a file is not used.
If the Final score / Half-time score field is empty, the report calculates it from the coded goals.


C) Creating the report
The 👁 Preview button displays the report, and the Create report & save as PDF button opens the print dialog (choose "Save as PDF" as the destination).


9. Safety


The program was designed to minimise the chance of data loss. It's no problem if you accidentally close the browser / reload the page / press the back button / lock your phone – your work will not be lost unless you press the RESET button or switch between live and post-match mode.


TIP: pay attention to the pop-up warnings and you'll be fine! (The many warnings might be annoying, but safety comes first.)


⌨️ Hotkey summary
Space: Start / Pause (start and stop the clock and the video)


Z: Undo – delete the last event.


Left / Right arrow: Seek back / forward 5 seconds (post-match mode only, the video jumps too).


Field Tilt module:


Q / U: Shot on target (Home / Away)


W / I: Goal (Home / Away)


E / O: Corner (Home / Away)


A / J: Final third pass (Home / Away)


S / K: Offside (Home / Away)


D / L: Foul (Home / Away)


Good analysis and successful matches!


For questions, requests or problems, contact Zsuzsó via Messenger, phone or at lovaszi.zsuzsanna@gmail.com!