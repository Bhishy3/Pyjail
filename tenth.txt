# Let your ideas run wild!
from csinsc import * 
from goodies import *

 
label .game_begin 
clear() 
print(" /======================================================================\ ") 
print(" ||                                                                    || ") 
print(" ||                              " + Colour.green  + "Welcome to" + Colour.reset + "                            || ") 
print(" ||                                                                    || ") 
print(" || "+ Colour.blue+"         /$$$$$$$                                   /$$ /$$"+ Colour.reset + "        || ") 
print(" ||   "+ Colour.blue+"      | $$__  $$                                |__/| $$"+ Colour.reset + "         || ") 
print(" ||   "+ Colour.blue+"      | $$  \ $$ /$$   /$$         /$$  /$$$$$$  /$$| $$"+ Colour.reset + "         || ") 
print(" ||   "+ Colour.blue+"      | $$$$$$$/| $$  | $$ /$$$$$$|__/ |____  $$| $$| $$"+ Colour.reset + "         || ") 
print(" ||  "+ Colour.blue+"       | $$____/ | $$  | $$|______/ /$$  /$$$$$$$| $$| $$ "+ Colour.reset + "        || ") 
print(" ||  "+ Colour.blue+"       | $$      | $$  | $$         | $$ /$$__  $$| $$| $$ "+ Colour.reset + "       || ") 
print(" ||   "+ Colour.blue+"      | $$      |  $$$$$$$         | $$|  $$$$$$$| $$| $$ "+ Colour.reset + "       || ") 
print(" ||   "+ Colour.blue+"      |__/       \____  $$         | $$ \_______/|__/|__/  "+ Colour.reset + "      || ") 
print(" ||    "+ Colour.blue+"                /$$  | $$   /$$  | $$                    "+ Colour.reset + "       || ") 
print(" ||   "+ Colour.blue+"                |  $$$$$$/  |  $$$$$$/                    "+ Colour.reset + "       || ") 
print(" ||   "+ Colour.blue+"                 \______/    \______/                     "+ Colour.reset + "       || ") 
print(" ||                                                                    || ") 
print(" \======================================================================/ ") 
 
input("                    Press [ENTER] to go to the main menu ") 

label .game_menu 
label .game_start 
clear() 
print(" /======================================================================\ ") 
print(" ||                                                                    || ") 
print(" ||                              " + Colour.green  + "Welcome to" + Colour.reset + "                            || ") 
print(" ||                                                                    || ") 
print(" || "+ Colour.blue+"         /$$$$$$$                                   /$$ /$$"+ Colour.reset + "        || ") 
print(" ||   "+ Colour.blue+"      | $$__  $$                                |__/| $$"+ Colour.reset + "         || ") 
print(" ||   "+ Colour.blue+"      | $$  \ $$ /$$   /$$         /$$  /$$$$$$  /$$| $$"+ Colour.reset + "         || ") 
print(" ||   "+ Colour.blue+"      | $$$$$$$/| $$  | $$ /$$$$$$|__/ |____  $$| $$| $$"+ Colour.reset + "         || ") 
print(" ||  "+ Colour.blue+"       | $$____/ | $$  | $$|______/ /$$  /$$$$$$$| $$| $$ "+ Colour.reset + "        || ") 
print(" ||  "+ Colour.blue+"       | $$      | $$  | $$         | $$ /$$__  $$| $$| $$ "+ Colour.reset + "       || ") 
print(" ||   "+ Colour.blue+"      | $$      |  $$$$$$$         | $$|  $$$$$$$| $$| $$ "+ Colour.reset + "       || ") 
print(" ||   "+ Colour.blue+"      |__/       \____  $$         | $$ \_______/|__/|__/  "+ Colour.reset + "      || ") 
print(" ||    "+ Colour.blue+"                /$$  | $$   /$$  | $$                    "+ Colour.reset + "       || ") 
print(" ||   "+ Colour.blue+"                |  $$$$$$/  |  $$$$$$/                    "+ Colour.reset + "       || ") 
print(" ||   "+ Colour.blue+"                 \______/    \______/                     "+ Colour.reset + "       || ") 
print(" ||                                                                    || ") 
print(" \======================================================================/ ") 
option = input("           [1] Play Game | [2] Map | [3] Credits | [4] Exit: ") 
 
if option == "3": 
    clear() 
    print(Colour.yellow + Style.bold + "Credits:" + Colour.reset) 
    print(Colour.grey + "- Developed using csinsc & goodies libraries" + Colour.reset) 
    sleep(0.5) 
    input("Press [ENTER] to return to menu.") 
    goto .game_menu 
 
if option == "2": 
    clear() 
    print(Colour.yellow + Style.bold + "MAP ROUTE: Cell -> Gym/Hallway -> Control Room -> Oval -> Perimeter" + Colour.reset) 
    print(Colour.grey + "Goal: Obtain a keycard to unlock the perimeter gate." + Colour.reset) 
    sleep(0.5) 
    input("Press [ENTER] to return to menu.") 
    goto .game_menu 
 
if option == "1":     
    # Prison Cell 
    label .prison_cell 
    clear() 
    print(r'''                    __            ================================
         Pyjail    /__\            ||     ||<(.)>||<(.)>||     || 
       ____________|  |            ||    _||     ||     ||_    || 
       |_|_|_|_|_|_|  |            ||   (__D     ||     C__)   || 
       |_|_|_|_|_|_|__|            ||   (__D     ||     C__)   ||
      A@\|_|_|_|_|_|/@@Aa          ||   (__D     ||     C__)   ||
   aaA@@@@@@@@@@@@@@@@@@@aaaA      ||   (__D     ||     C__)   ||
  A@@@@@@@@@@@@@@@@@@@@@@@@@@A     ||     ||     ||     ||     ||
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^  ================================
''')
    print(Colour.grey + "Location: Prison Cell" + Colour.reset) 
    slowPrint("You wake up to the cold, unforgiving steel bars of your prison cell", delay = 0.065)
    print(Colour.yellow + "A dim overhead light flickers, casting long shadows across the concrete floor. The heavy iron door opens..." + Colour.reset) 
    sleep(0.5) 
    label .cellask
    whereto = input("[1] Go to Gym | [2] Go to Hallway: ") 
    if whereto == "1": 
      goto .gym 
    if whereto == "2": 
      goto .hallway 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .prison_cell

    # Gym 
    label .gym 
    clear() 
    print(Colour.grey + "Location: Gym" + Colour.reset) 
    slowPrint("The prison gym is littered with heavy weights and tension. Inmates eye each other warily. A fellow inmate sits near the bench presses, watching the guards rotate their patrol.", delay = 0.065) 
    sleep(0.5) 
    whereto = input("[1] Talk to Cellmate | [2] Head to Perimeter | [3] Exit to Hallway: ") 
    if whereto == "1": 
      goto .find_cellmate 
    if whereto == "2": 
      goto .perimeter 
    if whereto == "3": 
      goto .hallway 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .gym 

    # Find cellmate 
    label .find_cellmate 
    clear() 
    print(Colour.grey + "Location: Gym" + Colour.reset) 
    slowPrint("You whisper to your peer, proposing a breakout. He nods slowly, weighing the risks. 'I can help, but what do you want to do?'", delay = 0.065) 
    sleep(0.5) 
    whereto = input("[1] Ask him to escape | [2] Ask him to distract guards: ") 
    if whereto == "1": 
      goto .ask_escape 
    if whereto == "2": 
      goto .distract 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .find_cellmate 

    # Distract guards - fail 
    label .ask_escape 
    clear() 
    slowPrint(Colour.red + "Your cellmate glares at you and flatly refuses, raising his voice enough to draw attention from the guards.", delay = 0.065 + Colour.reset) 
    sleep(0.5) 
    print(Colour.grey + "The guards catch you trying to escape and send you to solitary confinement.")
    print(Colour.red + Style.bold + "*** GAME OVER ***" + Colour.reset) 
    sleep(1.5) 
    input("Press [ENTER] to return to main menu.") 
    goto .game_menu 

    # Ask to escape 
    label .distract 
    clear() 
    print(Colour.grey + "Your cellmate agrees to assist you by causing a distraction." + Colour.reset) 
    sleep(0.5) 
    whereto = input("[1] Head to Cafeteria | [2] Slip into Bathrooms: ") 
    if whereto == "1": 
      goto .cafeteria 
    if whereto == "2": 
      goto .bathrooms 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .distract 

    # Bathrooms 
    label .bathrooms 
    clear() 
    slowPrint("You slip into the tiled restroom hoping for some quiet cover, but the sound of heavy boots echoes off the walls.", delay = 0.065)
    slowPrint(Colour.red + Style.bold + "Guards are patrolling the bathrooms. You get caught.", delay = 0.065 + Colour.reset) 
    sleep(0.5) 
    print(Colour.red + Style.bold + "*** GAME OVER ***" + Colour.reset) 
    sleep(1.5) 
    input("Press [ENTER] to return to main menu.") 
    goto .game_menu 

    # Cafeteria 
    label .cafeteria 
    clear() 
    slowPrint("The cafeteria is packed with restless inmates eating slop. Your peer nods at you, grabs a tray, and waits for your cue.", delay = 0.065)
    slowPrint(Colour.yellow + Style.bold + "Trays fly through the air and shouting erupts across the mess hall! The guards rush inward to break up the riot, abandoning their main posts.", delay = 0.065 + Colour.reset) 
    sleep(1) 
    goto .perimeter 

    # Perimeter of prison 
    label .perimeter 
    clear() 
    print(Colour.grey + "Location: Perimeter Gate (Locked)" + Colour.reset) 
    slowPrint("You reach the massive outer chain-link fence topped with barbed wire. Searchlights sweep across the concrete yard rhythmically.", delay = 0.065) 
    sleep(0.5) 
    whereto = input("[1] Search the ground | [2] Approach the Guard: ") 
    if whereto == "1": 
      goto .check_floor 
    if whereto == "2": 
      goto .ask_guard 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .perimeter 

    # Check floor 
    label .check_floor 
    clear() 
    slowPrint("You scan the cold concrete closely, inspecting every corner and crevice for anything useful left behind.", delay = 0.065)
    print(Colour.yellow + "Searching ground..." + Colour.reset) 
    sleep(0.5) 
    print(Colour.red + Style.bold + "Nothing found. Guards spotted you." + Colour.reset) 
    print(Colour.red + Style.bold + "*** GAME OVER ***" + Colour.reset) 
    sleep(1.5) 
    input("Press [ENTER] to return to main menu.") 
    goto .game_menu 

    # Ask the Guard 
    label .ask_guard 
    clear() 
    print(Colour.grey + "Location: Guard Post" + Colour.reset) 
    slowPrint("You tap on the desk. The guard jolts awake, glaring at you with suspicion.", delay = 0.065) 
    sleep(0.5) 
    whereto = input("[1] Ask 'Yo can I leave?' | [2] Ask 'Where can I sit? Im new here': ") 
    if whereto == "1": 
      goto .ask_leave 
    if whereto == "2": 
      goto .ask_sit 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .ask_guard 

    # Ask leave 
    label .ask_leave 
    clear() 
    slowPrint("You look the guard dead in the eye and politely ask to exit the facility.", delay = 0.065)
    print(Colour.red + Style.bold + "The guard scoffs, 'In my 10 years of working here no one has been quite this brave, y'know what sure leave I don't care I hate working here.'" + Style.reset) 
    print(Colour.grey + "He taps his key card opening the gate and says 'Bye!'" + Colour.reset) 
    sleep(0.5) 
    print(Colour.yellow + Style.bold + "*** SPECIAL ENDING ***")
    print("Congrats, you found the secret ending!" + Colour.reset)
    sleep(1.5) 
    input("Press [ENTER] to return to main menu.") 
    goto .game_menu 

    # Ask sit 
    label .ask_sit 
    clear() 
    slowPrint("The guard narrows his eyes, distracted for just a second as he reaches for his clipboard.")
    slowPrint(Colour.yellow + Style.bold + "Your fingers slip the plastic card right off the desk without him noticing a thing. You now hold the key to the outer perimeter!" + Colour.reset) 
    sleep(0.5) 
    whereto = input("[1] Run for the exit | [2] Grab extra supplies: ") 
    if whereto == "1": 
      goto .escape_win 
    if whereto == "2": 
      goto .get_supplies 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .ask_sit 

    # Get supplies 
    label .get_supplies 
    clear() 
    print(Colour.grey + "Location: Supply Corridor" + Colour.reset) 
    slowPrint("You rummage through a maintenance shed, uncovering emergency tools and gear left behind by workers.") 
    sleep(0.5) 
    whereto = input("[1] Check Weaponry | [2] ESCAPE NOW: ") 
    if whereto == "1": 
      goto .weaponry 
    if whereto == "2": 
      goto .escape_win 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .get_supplies 

    # Weaponry 
    label .weaponry 
    clear() 
    print(Colour.grey + "Location: Weaponry" + Colour.reset) 
    slowPrint("You equip yourself with heavy-duty tools and tactical gear. You are ready for whatever lies ahead.") 
    sleep(0.5) 
    whereto = input("[1] Search room | [2] ESCAPE NOW: ") 
    if whereto == "1": 
      goto .try_food 
    if whereto == "2": 
      goto .escape_win 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .weaponry 

    # Try food 
    label .try_food 
    clear() 
    slowPrint("You pause to grab some extra rations from a storage crate, losing valuable seconds.")
    slowPrint(Colour.red + Style.bold + "Guards enter the room and catch you.") 
    sleep(0.5) 
    print(Colour.red + Style.bold + "*** GAME OVER ***" + Colour.reset) 
    sleep(1.5) 
    input("Press [ENTER] to return to main menu.")   
    goto .game_menu   

    # ESCAPE WIN 
    label .escape_win 
    clear() 
    slowPrint("You make a frantic, full-speed dash toward the final gate, bursting past the barriers into the open world beyond!")
    print(Colour.green + Style.bold + "Keycard accepted. Perimeter gate unlocked." + Colour.reset) 
    sleep(0.5) 
    print(Colour.green + Style.bold + "*** VICTORY! YOU ESCAPED! ***" + Colour.reset) 
    sleep(1.5) 
    input("Press [ENTER] to return to main menu.") 
    goto .game_menu 

    # Hallway 
    label .hallway 
    clear() 
    print(r'''


      \                     ###########                 /
       \                    #########                 /
        \                                            /
         \                                          /
          \                                        /
           \                                      /
            \                                    /
             \_________________________________/
             |                                 |
             |                                 |
             |                                 |
             |            _________            |
             |           |         |           |
             |           |   ___   |           |
             |           I  |___|  |           |
             |           |         |           |
             |           |         |           |
             |           |         _|           |
             |           |        |#|          |  ;,
     -- ___  |           |         |           |   ;'
     H*/   ` |           |         |     _____|   .,`
     */     )|           I         |    \_____\    ;'
     /___.,';|           |         |    \\     \   ."`
     |     ; |___________|_________|______\\     \      ;:
     | ._' , /                              \\     \    .
     |,'    /                                \\     \
     ||    /                                  \\_____\
     ||   /                                    \_____|
     ||  /             ___________                   \
     || /             / =====o    |                   \
     ||/             /  |    /-\    |                    \
     //             /   |         |                     \
     //            /    |    ____ |______               \
    //            /    (O)  |    | |      \               \
   //            /          |____| |  0    \               \
  //            /                  o----  |________\                \
 /             /                        |     |  |                \
              /                         |        |                 \
             /                          |        |
''')
    print(Colour.grey + "Location: Hallway" + Colour.reset) 
    slowPrint("You step stealthily into the cold prison hallway." ) 
    
    print(Colour.brown + "The air smells like an industrial factory. ")
    sleep(1.5)
    print( Style.bold + Style.italics + Colour.reset + "Guard footsteps echo from the floor above.") 
    sleep(0.5) 
    whereto = input("[1] Check Control Room | [2] Go back to Gym: ") 
    if whereto == "1": 
      goto .control_room 
    if whereto == "2": 
      goto .gym 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .hallway 

    # Control Room 
    label .control_room 
    clear() 
    print(Colour.grey + "Location: Control Room Door (Locked)" + Colour.reset) 
    slowPrint("You slip inside the glowing, monitor-lined room while the guards are distracted. A sleek electronic security panel hums on the main desk.") 
    sleep(0.5) 
    whereto = input("[1] Override door lock | [2] Return to Gym: ") 
    if whereto == "1": 
      goto .break_in 
    if whereto == "2": 
      goto .gym 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .control_room 

    # Break in 
    label .break_in 
    clear() 
    print(Colour.yellow + Style.bold + "Bypassing door lock..." + Colour.reset) 
    sleep(0.5) 
    print(Colour.grey + "Door unlatched." + Colour.reset) 
    sleep(0.5) 
    whereto = input("[1] Subdue operator | [2] Access camera terminal: ") 
    if whereto == "1": 
      goto .knock_guard 
    if whereto == "2": 
      goto .hack_cameras 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .break_in 

    # Hack cameras 
    label .hack_cameras 
    clear() 
    slowPrint("You hook up your makeshift device to the junction box. The monitor flickers, giving you a temporary digital blind spot.")
    slowPrint(Colour.red + Style.bold + "The camera glitch clears just a second too late, and armed guards swarm your position. ACCESS DENIED." + Colour.reset) 
    sleep(0.5) 
    print(Colour.red + Style.bold + "*** GAME OVER ***" + Colour.reset) 
    sleep(1.5) 
    input("Press [ENTER] to return to main menu.")   
    goto .game_menu   

    # Knock guard out 
    label .knock_guard 
    clear() 
    slowPrint("You lunge forward with a swift strike, putting the guard down before he can sound the alarm.")
    print(Colour.yellow + Style.bold + "Operator subdued. Exit corridor accessible." + Colour.reset) 
    sleep(0.5) 
    whereto = input("[1] Head out to Oval | [2] Go to Control Tower: ") 
    if whereto == "1": 
      goto .oval 
    if whereto == "2": 
      goto .control_tower 
    print(Colour.red + "Invalid choice!" + Colour.reset) 
    sleep(1.5) 
    goto .knock_guard 

    # Control Tower 
    label .control_tower 
    clear() 
    slowPrint("You climb the metal stairs to the high-security monitoring station. A lone guard is dozing off near the main surveillance monitors.")
    slowPrint(Colour.red + Style.bold + "The noise echoes through the tower, and hands grab you from behind before you can react." + Colour.reset) 
    sleep(0.5) 
    print(Colour.red + Style.bold + "*** GAME OVER ***" + Colour.reset) 
    sleep(1.5) 
    input("Press [ENTER] to return to main menu.") 
    goto .game_menu 

    # Oval 
    label .oval 
    clear() 
    print(Colour.grey + "Location: Oval" + Colour.reset) 
    slowPrint("The open prison sports oval stands between you and the final outer gate. Security cameras pan across the turf.")
    print(Colour.yellow + Style.bold + "Crossing oval toward perimeter..." + Colour.reset) 
    sleep(1) 
    goto .perimeter 

if option == "4": 
    clear() 
    print(Colour.grey + "Exiting..." + Colour.reset) 
    sleep(0.5) 
    input("Press [ENTER] to exit.") 
    goto .game_begin 

print(Colour.red + "Invalid choice!" + Colour.reset) 
input("Press [ENTER] to return to menu.") 
goto .game_menu
