One of SeeCodeRun's features that began development in the 2017 was a graphical analysis module.  This module would enable developers To view code and output relationships by using hovers.  The module utilizes the event aggregator to publish several events and each of those events was responded to in a different manner.  

## Files Used
* `graphical-analyzer.js`: The main parent of all graphical analysis work.  Subscribes to all events that are based on user interaction with either the text editor or the output panel.  Contains all the logic and events that are performed as part of user interaction
* visual-analyzer.js: