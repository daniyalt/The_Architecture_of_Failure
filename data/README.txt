Architecture of Failure | Chapter 3 pilot
J11: S has one exterior face and one glazed door to its adjoining space. Reference south, 50% protection.
Rain load = 2*(1-p). A load of 1.5 closes the path. Solar proxy during heat = (1+direction score)*(1-p).
Host gets one extra light unit. The S edge costs no internal hop. Air exchange is possible when open.
cooking_reach.csv tests hot-outage cooking by S direction and door limit at 50% protection.
semi_outdoor.csv covers 864 layouts x four S orientations x three protections x eight episodes.
revision_controls.csv separates J10, windows only, S only and J11. Compare within the same scenario and layout.
replay.json holds unique states for the HTML tool. Index by layout then face+percent (S50) then episode order.
Indices 8,9,10 add hot outage at 0,1,3 internal doors. Each payload contains states, paths, six rows and S details.
Root depths cover all 12 possible origins. Closure counts recomputed from closure cases.
Read with AOF_Experiment_J11.ipynb. All data synthetic. No likelihood or climate estimates.
Layout fields separated by hyphens: entry, three bedroom doors, kitchen, drawing, S. X = C and L.
B bedrooms, T bathrooms, C circulation, L living, D drawing, K kitchen, S semi-outdoor.
EDA tables are in eda/. Six Seaborn PNGs are in figures/. Delta = after minus before.
Use layout + scenario + activity for the reference residual table. Blank = inapplicable.
Sleep vectors: moves, one-way extra hops, crowding, route conflicts, compromised sleepers, private ventilation flags.
Joint vectors: relocations, extra hops, compromised locations, other bedroom entered. Joint assignment = study, host.
Water loads use one interval per person. Crossings = extra one-way transitions.
Windows are ordered B1 B2 B3 L D K. Bathroom openings additional. Sleep is people, cook and study are session indicators.
Door effects = both arms enabled minus both disabled. Harm/help refer to cooking. Closure counts are cases.
Reference panel is fully labelled. Secondary sweeps must be interpreted within their own case sets.
Do not sum burdens across episodes. No probabilities, measured household outcomes or physical heat simulation.
