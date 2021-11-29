## TA's Feedback
Changed the format and notation for the UML. It is now using notations from PlantUML. Made sure to match the UML with the rest of the code from project part 4. For example, Habits class is connected to more classes in other packages. Habits class is no longer used in updated AddFragment since it directly adds to the database. DayHabits, Events, Following, and other classes are also connected to more. SettingsFragment is indeed used by MainActivity since the bottom navigation fragment is binded in Main. Also made sure to see separations to show object-oriented intention. Further, the UML also tries to show which activity or fragment started the other ones.

From project part 2 crc cards, Habit class is indeed used as an instance of a habit. The calendarView is connected to the HomeFragment class. Overall, all the classes of the code are all connected in some way, as shown in the UML for project part 4.

### A Brief Overview
Login Package:
A user can log in or sign in depending on their authorizations from the database.

Home Package:
This is where the user can track their habits and habit events using different functionalities via classes.

Settings Package:
This is where the user can see their profile via classes. This will be implemented more on Part 4.

Add Package:
This is where the user can add a habit via the given classes.

Habit Package:
A package for the user's habits and different functionalities.

Habit event Package:
A package for the user's habit events and different functionalities.

Sharing Package:
A package to let the user view other users' public habits.

Following Package:
A package to let the user accept or deny requests to follow.

## UML

![uml](https://user-images.githubusercontent.com/40973251/143951367-156f7d1e-b246-4754-af51-b1b60882a7b7.jpg)