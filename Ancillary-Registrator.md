# Ancillary Registrator
## "This block allows managers to register employees and products"

-> _Comment within code_

The Ancillary Registrator was the first functionality added to Orion, and it is recommended you use the registrator before attempting to use the other facets of the program, as it saves the information needed for most other functions

It should be noted that this won't save info about currently available stock, just the available products and their associated numerical codes

### How to use:

Simply type the number "1", and press enter. This will initialise the registrator. You will then be presented with a choice between registering staff and stock. Simply enter the number relating to your choice (1 for staff, 2 for stock), and press enter

You will then be walked through the rest of the process by Orion

### Detailed breakdown of process:

- User is asked for input to decide between registering staff or stock
- If the user registers staff:
  - Orion asks how many people are being registered
    - This provides "ecount" for this loop: `for(lcontrol = 0; lcontrol < ecount; lcontrol++)`
     - The loop keeps running, saving information to an array as the user inputs
- If the user registers goods:
  - Orion asks how many goods are being registered
    - This provides "pcount" for this loop: `for(lcontrol = 0; lcontrol < pcount; lcontrol++)`
     - The loop keeps running, saving information to an array as the user inputs
- Once the user is done, the information is saved to Orion's local directory


