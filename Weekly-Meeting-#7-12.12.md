# **Attendance:**
Dor Ma'ayan (Advisor)
Matan Pugach, Itamar Ordani, Ofir Alexi, Saifun Naveh, Yoav Zuriel, Yarin Schlafir, Shai Zeevi.

# **Topics of Discussion:**

## **Recap since the last meeting** - during the past 2 weeks (one of which was Hannukah) the team split up into 2 micro-teams. The parking micro-team consisted of Yoav & Yarin, the rest constituted the bot micro-team.
The parking website currently supports sign-up & sign-in, parking reservation, viewing all the parking spots.
The parking idea was handled on the usual repository while the bot idea was transferred to the new repository "team1-bot".
- Yoav & Yarin split up the work between them randomly. The parking project is not implemented in Java.
- The bot idea has migrated to Java and is now integrated with the Spartanizer.
- A new feature has emerged which can tell the user what his next HW assignment is. (For now, the user must disclose his username & password).
- The new feature of course filtering can help the user find a course via a few basic parameters.

## **The new sprint**: 19.12.2019
It will include all the issues marked as "19.12 Sprint" in the issues list. We'll attempt advanced features for the bot


1. Azure development standards:
- Function  Package per feature "bot.technion.<ThemeName>.<FeatureName>" for example bot.technion.Courses.Info.
- All implemented under a interface handler.
2. Working as a team standards:
- Define a 'general deadline for deployment' - Monday at 23:30.
- Thursday will be testing& Review day.
- Bug report: commented in the issue + bug label
- Open a wiki page on running locally for testing purposes