# What is the Star System?
The star system is a new scoring system, exclusive to Shadow Engine, that displays how many stars you gain each song or week (max of 5 per song). The star system is inspired by Ubisoft's hit game **Just Dance's** star system.

How many stars you earn in a song is displayed on the star bar, as shown below:
(Left: Normal Star Bar / Right: Pixel Star Bar)

![starbar](https://github.com/user-attachments/assets/62cd37f6-3ab6-4fea-8aec-89bd42319a0a) ![starbar-pixel](https://github.com/user-attachments/assets/42e7a787-e184-4176-9d52-3ad677b3ad1a)

Additionally, you can get achievements for getting all 15 stars for the 7 main weeks on **hard mode**.

![star achievements](https://github.com/user-attachments/assets/a6de18ad-4b5b-494c-b18a-a336dc1f4d4c)

# How do I use the system in my mod?
To start, first add your songs to the data and song folders, either in the assets folder or the mods folder. For this tutorial, I'll load a shitty old mod of mines that I made back in June 2024.

![image](https://github.com/user-attachments/assets/fa0af939-1509-432d-b5f2-8483b679413b)

After that, open the game up and go to freeplay. Scroll to the song you want, and change your playback rate to 3x and enable botplay, just to make things easier.

![image](https://github.com/user-attachments/assets/479aabdc-f7ed-43d1-9442-18186a84c9b9)

### Caculating The Star Bar Score
In Shadow Engine, instead of letting the game choose the score for each rating in a song, I decided to allow modders to customize their own score. Head over to the "Star Bar" tab in charting state, and you should see something like this:

![image](https://github.com/user-attachments/assets/dc2b5e63-3dc6-4265-843e-09b72e780b0a)

Even though you can put any amount you want, for the best experience, you should try to keep the star bar slightly below the maximum. To do this, for now, we will ignore the other ratings, and only focus on the sick rating. Start by inputting any value you want (recommended to start with 1), and test your chart.

If the star bar is too low or too high by the end of the song, keep testing new values until you have one that feels comfortable for your song.

Once you have a value for the "sicks" rating, take that value and divide it by 4. If the number comes out to be a decimal, either round up or down that number, and subtract that number from your "sicks" value. That value will be for your "goods" rating. Subtract the value 2 more times until you reach a similar number to what you got when you divided by 4. It should look something like this at the end:

![image](https://github.com/user-attachments/assets/c28b593e-d260-419f-b095-612cd72308b5)

Or, if your lazy and don't want to do any math, put any value you want.

Congrats! You have now added the star system into your own song.

### Adding an achievement for a week based on the star system
If you want to add an achievement for your own week after gaining the maximum amount of stars possible for that song, first, create your achievement file. Name it `yourweeknamehere_fullstar`.

Go to `Achievements.hx`, and add your achievement anywhere.

![image](https://github.com/user-attachments/assets/ba17fcd1-b192-4936-a27b-57167800d658)

If your week has less or more than 15 stars, go to `Playstate.hx` and find where `checkForAchievement()` is handled.

![image](https://github.com/user-attachments/assets/0b00f325-516d-4b78-a54f-65a4da7469ca)

Create a condition that handles the achievement differently if the number of stars you gained is not 15, similar to shown below:

![image](https://github.com/user-attachments/assets/4b7a9777-2d5e-4de1-8fb9-ac731d670e6a)

Congrats! You have added an achievement for your week based on the star system.