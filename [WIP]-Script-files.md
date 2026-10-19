Messages can only be 512 bytes long (after being parsed). the game considers lines to be 52 char long (although it is important that the script does make the line breaks in time to ensure proper line spacing).

How it parses each message?

Cases per each char:

- "/r":
  1. Pad output with empty spaces until the the current length of the output message is 52 (line-wrap to 52 characters)
- "-": 
  1. copy "-" and the next char to the output
  2. paste "/s" to the output
- "+":
  1. copy "+" and the next char to the output
  2. paste "/s" to the output
  3. paste "/s" to the output
- "*":
  1. copy "*" to the output
  2. paste "*" to the output
  3. paste "/s" to the output
- Any other char:
  1. check if the current char is the antepenultimate one (the second to last) of the current line, then also check if the next char (skipping 2 bytes because the game is in shift-jis) is one of the following punctuation markers: `。`,` 、`, `？`, `！`, `！`, `）`, `」`, `』`.
  2. copy the current char to the output
  3. If step 1 is true, copy the punctuation marker to the output