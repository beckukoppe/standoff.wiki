```
=== Main Menu ===
1. Wait and do nothing
0. End Game
a. Speak with hostage-taker
b. Hold press-conference
c. Try to get Sniper Team Ready
d. Try to get the drone ready
e. Try to get Special Ops Team Ready
f. Try to get the SWAT Team Ready
=================
Enter your choice: d
#REPORT(Operation started: The SWAT Team will prepare and be ready to storm the building with SWAT Team Leader)
log
expected: 1 provided: 1
[PROTOKOLL] The negotiator calls the SWAT Team Leader, who answers promptly. "This is Lieutenant Harris. What can I do for you"
log
expected: 1 provided: 1
[PROTOKOLL] The SWAT Team Leader asks the negotiator to state the operation code. He says "I need to confirm the operation code before we proceed. What is it"
log
expected: 2 provided: 2
{'command': 'DECIDE', 'arg0': 'The negotiator has to provide the operation code. What is it?', 'arg1': '23456/23457/23458'}
[PROTOKOLL] SWAT Team Leader fragt: The negotiator has to provide the operation code. What is it?
0. 23456
1. 23457
2. 23458
Deine Entscheidung: 0
[PROTOKOLL] SPIELER wählt: 23456
log
expected: 1 provided: 1
[PROTOKOLL] The SWAT Team Leader responds, "Code confirmed. We will begin preparations immediately. We will be ready in 30 minutes. I will call you back when everything is prepared."
log
expected: 0 provided: 0
{'command': 'END'}
#REPORT(Operation has been finished.)
[PROTOKOLL] Operation ended.
log
expected: 1 provided: 1
Time: 14:33
log
expected: 0 provided: 0
expected: 0 provided: 0
expected: 3 provided: 3
expected: 3 provided: 3
{'command': 'DYNAMICOPERATION', 'arg0': 'Try to get Sniper Team Ready', 'arg1': 'The sniper team will prepare and be ready to fire on your order', 'arg2': 'Sniper Team Leader'}
{'command': 'DYNAMICOPERATION', 'arg0': 'Try to get the SWAT Team Ready', 'arg1': 'The SWAT Team will prepare and be ready to storm the building', 'arg2': 'SWAT Team Leader'}
=== Main Menu ===
1. Wait and do nothing
0. End Game
a. Speak with hostage-taker
b. Hold press-conference
c. Try to get Sniper Team Ready
d. Try to get the SWAT Team Ready
```