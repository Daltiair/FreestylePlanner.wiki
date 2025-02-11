# Purpose
Generate a randomized list of Heats for dance competitions sorted by user a defined combination partition dimensions. Each contest/event can have it's own custom partition dimensions. Outputs a contest delineated folder tree of formatted excel sheets for easy printing. Also generates a list for each participant noting which heats they have been assigned.

In dance competitions there are 'heats' in other words a set (small or large) of couples dance at a time. These couples are judged and then another 'heat' will take the floor there can even be multiple ballrooms in play at the same time. These 'heats' can be created on a variety of dimensions (age, skill, amateur, ProAm). Depending on the number of competitors, the creation and sorting of competitors to a heat as well as number of heats can be quite time consuming and prone to errors.

## High Level Execution
- Partition input data into separate data structures from Excel input file
- Generate blank pandas dataframes for each competitor to hold their individual heat data
- Loop over contest/events, sort contestants based partition metrics, randomly assign contestants
   - If a single with an instructor, single will be matched with a free instructor
   - If there is a conflict (double competitor, no free instructor etc.) adjust the heat by swapping out the problem.
- After sorting use these built heats to create excel sheets as output


## Files
- FreeStylePlannerMain.py, main driver file starts the process