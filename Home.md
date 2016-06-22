# moodle-block_catalogue

Plug-in for Moodle, the well-known Learning Management System. Provides a visual and central place for a teacher to access everything he can use in his course (activities, reports, blocks, …) Frequently used items can be marked as favorites for quick access. Unless the teacher wants to delete or move an activity or block, he no longer needs to switch to editing mode.

A manager interface is included. There, managers can :
* Edit the descriptions.
* Edit the documentation links.
* Hide or show items to the teachers.

## Authors 
Brice Errandonea brice.errandonea@u-cergy.fr, Salma El-mrabah salma.el-mrabah@u-cergy.fr

This plug-in was initially developped for : 

![Logo of Université de Cergy-Pontoise](https://upload.wikimedia.org/wikipedia/fr/thumb/b/b1/Universit%C3%A9_de_Cergy-Pontoise_%28logo%29.svg/langfr-200px-Universit%C3%A9_de_Cergy-Pontoise_%28logo%29.svg.png)

Université de Cergy-Pontoise 

33, boulevard du Port 

95011 Cergy-Pontoise cedex FRANCE 

https://www.u-cergy.fr

## Moodle versions 
Developped on Moodle 2.9, using the theme theme_archaius, by Daniel Munera. 
Successfully tested on Moodle 2.6.4, 2.9, 2.9.4, 3.1+

## Structure 
The catalogue contains several lists. Each list is divided in categories. Each category contains items.

7 lists of items are available :
* Activities : divided in 3 categories (Exercises, Collaboration, Other)
* Blocks : 3 categories (Monitor learners, Communicate with learners, Other)
* Custom labels : Requires the plug-in "mod_customlabels", by Valery Fremaux. 3 categories (Pedagogical elements, Structural elements, Other elements).
* Enrolments : 2 categories (Users and groups, Enrolment methods)
* Grades : 3 categories (Grade settings, Grade reports, "Outcomes, competencies, badges")
* Reports : 1 category
* Resources : 1 category

The site administrator can choose which ones of these lists will be displayed in the block, and in which order.
