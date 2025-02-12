# Purpose
Generate a randomized list of Heats for dance competitions sorted by user a defined combination partition dimensions. Each contest/event can have it's own custom partition dimensions. Outputs a contest delineated folder tree of formatted excel sheets for easy printing. Also generates a list for each participant noting which heats they have been assigned.

In dance competitions there are 'heats' in other words a set (small or large) of couples dance at a time. These couples are judged and then another 'heat' will take the floor there can even be multiple ballrooms in play at the same time. These 'heats' can be created on a variety of dimensions (age, skill, amateur, ProAm). Depending on the number of competitors, the creation and sorting of competitors to a heat as well as number of heats can be quite time consuming and prone to errors.

# High Level Execution
- Partition input data into separate data structures from Excel input file
- Generate blank pandas dataframes for each competitor to hold their individual heat data
- Loop over contest/events, sort contestants based partition metrics, randomly assign contestants
   - If a single with an instructor, single will be matched with a free instructor
   - If there is a conflict (double competitor, no free instructor etc.) adjust the heat by swapping out the problem.
- After a category is sorted determine if any backfilling or poaching is needed
   - Poach will grab from another previous heat to even out the spread while avoiding conflicts
   - Backfill will empty an incomplete heat to even out the numbers if possible
- After sorting use these built heats to create excel sheets as output

# Files
## Config Files
- init.py, contains global variables, configuration, and settings

## Process Files
- FreeStylePlannerMain.py, main driver file starts the process.
- methods.py, input data partitioning and other helper methods.
- FreetyleEventPlannerInput.xlsm, input file.

### Selection
- selection.py, base selection algorithm.
- selection_single.py, selection for a heat with only single + instructor
- selection_couple.py, selection for a heat with only couples
- selection_alltype.py, selection for a heat with both single + instructor and couples
- Poach.py, Takes an incomplete heat and creates an acceptable heat roster by poaching from previous heats

### Conflict Resolver
- conflict.py, used by all conflict files sets up solved logic to handle nth order solved logic.
- conflictCouples.py, Resolves conflict related to couples
- conflictSingles.py, Resolves conflict related to singles
- conflictsAll.py, Resolves conflict related to a heat with both couples and singles
- ConflictsAll_CC.py, Resolves couple conflict in an hybrid heat.
- ConflictsAll_SS.py, Resolves singles conflict in an hybrid heat.
- nConflictCouples.py, Resolves n order conflicts runs recursively if necessary
- nConflictSingles.py, Resolves n order conflicts runs recursively if necessary

### Output
- output.py, takes competed sorted heats and generates a file delineated excel sheets
- output_methods.py, helper methods for generating output files

## Object/Class Files
- Heat.py, defines heat and heatlist objects
- Structures.py, defines conflict instances these are used to log a conflict to solve later if needed.
- Conflitlog.py, defines the conflict log this holds conflict data to be solved later if there is no answer with the current heat list.