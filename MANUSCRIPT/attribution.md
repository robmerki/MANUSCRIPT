# Attribution

- Each intention ends with a tag identifying who decided it. (RM)
  - Unchanged intentions keep their original tags. (G63)
- Each reason ends with a tag identifying who supplied it. (RM)
- An agent's choice goes under the intention that made it necessary. (RM)
- Approving a plan does not transfer the agent's choices to the user. (RM)
- Confirming a specific choice transfers that choice to the user. (RM)
- For existing behavior, the agent looks for the original intention in the project history. (RM)
  - Writing the code alone does not establish who decided. (G63)
- If the evidence does not identify who decided, the tag is `(UNKNOWN)`. (RM)
- When a tag is missing or invalid, the agent fixes it itself. (RM)
  - It never blocks a commit or any other work of the user over a tag. (RM)
    - why: A blocked commit is work for the user and assumes git. (F52)
