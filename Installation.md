# PokeAlarm - Installation
___

Installing PokeAlarm is very simple and can be done on any type of machine. Every machines that can run [PokemonGo-Map][PoGo-MapGit], is able to run PokeAlarm.

1. Setup and run [PokemonGo-Map][PoGo-MapGit]. They have a detailed wiki and [easy installation plan][PoGo-MapInstall]
2. Navigate to the folder you want to store PokeAlarm in.
  * Run the following comamand to create a copy in the folder ```git clone https://github.com/kvangent/PokeAlarm.git```
  * Or download the .zip file and extract it in this folder
3. Go into the Alarm folder and run the following command through the commandprompt: ```pip install -r requirements.txt```  
   This will install all the required software for the alarm.
4. Create a copy of the ```alarms.json.default``` file and rename it to ```alarms.json```. Edit the configuration settings to fit your needs and set the values for your alarms.   
**Please keep in mind that you will also need to install your service correctly.**
5. Start the PokeAlarm with ```python runwebhook.py```. You should receive a notification right away, this is to the let you know that everything is working correctly.   
6. Start the PokemonGo-Map with your usual command, but add ```-wh http://127.0.0.1:4000``` (or the listening address you specified earlier). You can put this in the config.ini file as well.  
   You can have multiple alarms pointing at the same alarm.
7. PokeAlarm should log to the console every time it sees a pokemon and will say that a notification is triggered or not and why depending on the pokemon and it's values.  
   If you're not receiving anything, please check your PokemonGo-Map's command, the address and the port settings on PokeAlarm

[PoGo-MapGit]: https://github.com/PokemonGoMap/PokemonGo-Map
[PoGo-MapWiki]: https://pgm.readthedocs.io/en/develop/index.html
[PoGo-MapInstall]: https://pgm.readthedocs.io/en/develop/basic-install/index.html