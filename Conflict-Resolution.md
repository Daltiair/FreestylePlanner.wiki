# Overview
After a certain number of failed random selections, the Conflict Resolver for that type of heat (single, couple, all) will run. The resolver is a pseudo-recursive process, meaning it will only run a user defined n order times. There are various counters that stop infinite selection and conflict resolution.

## Process
- Loop over the 1st order conflict log and try to resolve them, start with the easily solved type of conflict first
### Single
  - If the conflict is the instructor see if they can be swapped out.
  - If the conflict is the contestant see if they can be swapped out from the unsorted singles.
  - If that contestant cannot be swapped in from an unsorted contestant, try to swap in a previously assigned contestant from a different heat.
  
### Couples
  - Check if the couple can be swapped out from the unsorted couples.
  - If that couple cannot be swapped in from an unsorted contestant, try to swap in a previously assigned couple from a different heat.

### Nth Order Solving
- If no first order swap/fix can be found then the resolver will seek to resolve the conflicts caused by a proposed swap.
- The Resolver will attempt to solve the nth order with the same logic as above.
- If there is no nth order solution, it will attempt to solve the n+1 solution up to the `maxorder` limit.
- If the nth order conflict is resolved it will return to solving the n-1 conflict.
- If there is no solution for the n-1 order it will attempt to solve nth order again a limited number of times.

### Solved
- Once the 1st order conflict has been resolved selection process resumes.