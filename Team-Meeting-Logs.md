# Team Stand-up Meeting Logs
## Team Meeting 7th October 2024 11:00 - 11:10 in EL DLL
Discussion : 
* Add extra reviewer so pull requests don't get stuck because someone is inactive. 
* Catch up on pull requests
* Current state : 
> * ElMaestroZ has finished Figma for OverviewScreen
> * ElMaestroZ has finished Navigation 
> * App logo almost finished by Alejandro 
> * Camera works however permissions have to be added (ricardo and matvitn)


## Team Meeting 14th October 2024 11:00 - 11:10 in EL DLL ~ Scrum Master Alex
Quick meeting, only half the members present
* Busy weekend for everyone
* Current state:
> * Not much work achieved
> * Plan to meetup again Wednesday morning with more work done

# Team Meeting 28th October 2024 11:30 - 11:45 on video call ~ Scrum Master Alejandro

### Discussion : 
- added new task in relations to the feedback from M1, such as the wireframe, more tests, add screens to Figma, ... 
- We discussed the progress made before the meeting and objectives for this week

### Current State : 
>  - Kevin finished some tests from M1 (PR still needs to be accepted)
>  - Ricardo, Paul & Alejandro attempted to add the sonarCloud, but did not succeed. Thankfully Robin was able to finish the job.
>  - Alex added the OpenAi API for the recipes. Some changes still need to be done, but the basics are there and the rest of the team can build upon it. (PR still needs to be accepted)

There will be more on Wednesday

## Team meeting 30th October 2024 16:00 - 16:15 ~ Scrum Master Alejandro

### Discussion:
- We discussed what was completed between Monday and Wednesday

### Current State:
> - Alex completed the OpenAi API 
> - Kevin's end-to-end tests where finished (still needs to be accepted)
> - Mateus and Alex discussed the current state of the new API
> - Alejandro fixed a bug with the logIn and fixed the bottomBarNavigation 


Mateus and Alex discussed the current state of the new API 

## Team meeting 1th November 2024 10:15 - 11h ~ Scrum Master Alejandro

### Discussion: 
-We discussed what was completed at the end of the week

### Current State:
> - Alex finished and pushed the OpenAI API and added test, modified the ViewModel
> - Alex started started the edamam API
> - Kevin is developing the individual food screen
> - Robin fixed bugs and updated libraries
> - Paul refactored the foodItems cards
> - Mateus changed the text block for the dates in the scanner, and the error handling
> - Ricardo added the Pop up for the scanner
> - Alejandro updated the Recipes Screens to be more compatible with the ViewModel
> - Alejandro detected a bug with the sonarCloud

## Team Meeting 4th November @ 11:00 - 11:15 ~ Scrum Master Ricardo

### Discussion:
- We discussed what was completed last week and we planned our tasks for before our midterms

### Current State:
> - Nothing relevant done over the weekend
> - Paul and Robbin are starting the shared household screens.
> - Kevin will take over that in next sprint.
> - Kevin is making end 2 end tests.
> - Ricardo and Mateus are making tests for the new scanner
> - Alex is finishing the Open Ai + edamame APIs.

## Team Meeting 8th November @ 10:00 - 10:45 ~ Scrum Master Ricardo

### Current State:
> - Kevin did the individual food item screens.
> - Alejandro did the add recipe screen but couldn't finish before the meeting so hasn't pushed to main.
> - Alex did the image fetching from the Open food facts api and wrote tests food items food facts and models.
> - Robin refactored the logic of the households, no duplicate households.
> - Paul refactored the logic of the households so multiple people can be in one household.
> - Ricardo added more UI to the scanner, now there's a modal bottom sheet that expands, couldn't push to main because tests werent ready.
> - Mateus added the tests for the new UI but didnt finish.

## Team Meeting 11th November @ 11:00 - 11:15 ~ Scrum Master Robin

### Current State:
> - Kevin is finishing tests and adding an edit screen for individual food items.
> - Alejandro finished add recipe screen with error management and tests, will start working on the figma.
> - Alex will do profile screen related improvements.
> - Robin started work on wireframe.
> - Paul will start working on household logic.
> - Ricardo will start his tasks shortly.
> - Mateus was absent.

## Team Meeting 13th November @ 16:10 - 16:30 ~ Scrum Master Robin

### Current State:
> - Kevin Pushed his PR and started work on end-to-end test, needs to wait on Mateus for tests.
> - Alejandro Finished add recipe screen tests and figma, needs to do a few changes because his PR has some issues.
> - Alex did the image fetch from API.
> - Robin almost finished the wireframe and is working on bugfixes.
> - Paul Almost finished multiple user feature, the bugs should be gone.
> - Ricardo Will finish UI for scanner bottom sheet.
> - Mateus Refactored a bunch of files and needs one more review, will start work on dark mode.

## Team Meeting 20th November @ 16:10 - 16:30 ~ Scrum Master Kevin

### Current State:
> - Kevin add a individualFoodItem delete and going to re-structure the database
> - Alejandro Add filters for recipe screen and overall refactor the code.
> - Alex Create structure to generate recipes and work on offline mode.
> - Robin Revamped email list in household creation, changes to houseHoldViewModel
> - Paul Implementing the invitations, its pretty bad.
> - Ricardo Fixed bugs and changed some elements in the overview corresponding the dates being displayed.
> - Mateus Discussion on how to do the recipe query and the openAI queries.

Discussed throughly the needs to householdViewModel and what to do about the offline mode.

## Team Meeting 25th November @ 11:00 - 11:30 ~ Scrum Master Mateus

### Current State:
> - Kevin: Has been trying to find ways to split household view model, started extracting foodItems related things from the household ViewModel into a separate class  
> - Alejandro: Hasn't done anything yet, plans to extract common UI components into functions for better reuse (like the components of the AddRecipeScreen) 
> - Alex: Still finishing the recipes ViewModel to interact with FireBase (finishing adjusting the tests), plans to start the imaging caching for offline mode 
> - Robin: Has adjusted the APK workflow to take in the keystore so that it works when built, Plans to do the figma for the recipe execution screens 
> - Paul: Finished the invitations for households, removed some bugs, plans to add tests for them and PR should be up by the end of the day 
> - Ricardo: Hasn't done anything yet, plans to do the recipe execution screens  
> - Mateus: Hasn't done anything yet, plans to fix some bugs introduced with the strings.xml refactoring and then finishing the recipe generation screens 

Despite some people focusing specifically on reworking the backend, the people who are working on other things will be ready to help in case the task is more overwhelming than it seems.

## Team Meeting 3rd December @ 14:35 - 14:50 ~ Scrum Master Paul

Current State : 
> - Kevin: 
> - Alejandro: Alejandro is dependent on the completion of Alex's tasks and therefore has not yet contributed. Plans to do the addRecipeViewModel and individual Recipe screens.
> - Alex: Has almost finished the RecipleViewModel and the recipe generation screen.
> - Robin: has reimplemented the reset text feature in the search bars. Plans to push the householdCreationScreenViewModel which should be done tonight. Will also do the figma for the recipe generation screen.
> - Paul: has written the invitation model, view model and screen. Plans to implement the profile screen view model.
> - Ricardo: Has written the food item model and the household model.
> - Mateus: Has written the user model.

This week there is a real focus on the backend as it was creating problems. We are making good steady progress towards a better architecture. 

## Team Meeting 9th December @ 16:00-16:25 ~ Scrum Master Alex
> - Kevin- improved FoodItems, no working on uploading your own images
> - Ricardo -adapting tests for hilt – try to finish by tonight. Going to work on UI for executing a recipe
> - Paul- updated the flow in mainactivity-	no working on overview ViewModel
> - Alejandro- fixing his gradle. Now updating recipe ViewModel with Alex
> - Matteus refactored scanner. Barcodescannerviewmodel using hilt.	-work with alex on foodfacts model
> - Alex- working on AI Recipe Generation screen. Working on updating ViewModels with Matteus and Alejandro.

> Blockers: We need to finish up the new models -> so that Robin can finish up the hilt integration -> so that main compiles -> so that we can push any new PR


## Team Meeting 10th December @ 14:30 ~ Scrum Master Alex
 - ROBIN FIXES BIG ISSUE FROM MAINACTIVITY
> - agreed on work to be done, and discussed the current blockers. Everyone is working hard to clear hte blockers by tonight so Robin can do his big PR
> Blockers: We need to finish up the new models -> so that Robin can finish up the hilt integration -> so that main compiles -> so that we can push any new PR


## Team Meeting 11th December @ 16:00 ~ Scrum Master Alex
> - Matheus fixes barcode crash and more
> - Alejandro - worked on review requested changes, recipeScreen viewModel
> - Kevin - reviewed PR with Matteus, work on Spotify API
> - Robin - fixed launch effect sign in bug, login navigation bug, food item retrieving bug
> - Paul - fix the invitations
> - Ricardo - Tried to fix sign in along with Robin
> - Alex - worked on recipe generation UI workflow with steps and ViewModel



Team needs more meetings this week, we have a lot of work to do concerning the model architecture


## Team Meeting 16th December @17:00 ~ Scrum Master Alejandro
> - Mateus - has been researching the issue with the await(). He believes that it should be done asynchronously.
> - Kevin - integrating his feature with the hilt. Mateus and Kevin are going to meet up to help each other. He has also started an end-to-end tests
> - Robin - cleanup, renaming, removing useless todos ...
> - Paul - refactor something into the tests he made last week, he also needed to update the test to work with Mateus' changes to the household type. He has started the unit test for the ViewModels
> - Ricardo - started to try to make UI tests. He is blocked with the Hilt. He is also making the UI for the consuming a Recipe look better
> - Alex - he has started the android tests. He will start making to Figma
> - Alejandro - I have been making the EditRecipeScreen. I will also add tests. 

## Team Meeting 18th December @17:00 ~ Scrum Master Alejandro
> - Mateus - he has added the asynchronous for the firebase (using listeners). he still need to make a PR. he has also centered the permission on the camera. he has made some correction for the confirmation delete household. He has also corrected the string to long function. he will make ui tests and ViewModel tests. 
> - Kevin - He has made a feature too be able to add your own images. he has also made tests for this feature.
> - Robin - He has made a end-to-end test. While making the tests, he has found bugs. He will continue to make more end-to-end test
> - Paul - He has written the tests for the view models. in that PR, there some extensions that help Mateus. he is going to start the profile screen UI test.
> - Ricardo - He has fixed a bug that would crash the app. He has added UI test for the Invitations, sign in, easter egg, bottom navigations, selection drawer, top app bar. 
> - Alex - he has worked on the UI generation tests. He has the made the key for the flow. 
> - Alejandro - I have stopped making the EditRecipeScreen as there was no more time. I have started making UI tests for the recipes screen and the recipes viewmodel
