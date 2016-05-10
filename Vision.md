Project Vision:

1.	Executive Summary
2.	Problem: 
LaLa Coffee shop is struggling with the huge competition in the coffee industry. LaLa would like to do something unique to retain current customers and encourage repeat customers as well as attracting new customers.
LaLa has proposed a game that customers could play on their smart phone. This game would promote the business by rewarding players with vouchers such as free coffees and ‘buy one get one free’ offers.
The game will be free to play, any time, as many times as you want.
	2.1 About the game.
		The game use interface will consist of a small ‘ribbon’ on the top of the screen/window to communicate information like the players score (explained later). The rest of the user interface will be the game field in which the player will interact with the game. 
The player will use either a mouse or touch (for touch screens) as the input for this game.
The game will have a timer, displayed on the ribbon, and will run the game loop as long as the timer has no reached zero. The longer the game runs the higher the score will rise. When the game ends a store reward will be given to the player, the higher the score is the higher the chance of a better reward. Therefore, the objective of the player is to keep the game running for as long as possible.
On the game field multiple images will be drawn to the field. There will be many different types of images on the screen. The images will disappear after a short time and some more will be drawn. The player may click to remove an image from the screen and based on what image is clicked the player will have his game time extended or be reduced.
A player may play as many times as they like.


3.	Initial architecture: 
High-level technical architecture being followed, and, if appropriate, any alternatives considered and why they weren’t chosen. 
We will be using the SwinGame framework in context of C# programming language. 
We will use an Object Orientated Paradigm. 
These option were chosen for efficiency, languages such as C++ would make the work slightly more difficult and the project would not make full use of the benefits of the language. The familiarity of the programming team with C# will also be able to help with the development of this project.
Using the object oriented Para grim will allows us to create many different images/objects with different properties such as appearance, time on screen, extension or reduction of time, etc. and allow us to use them in a common streamlined way. We will achieve this by using an abstract class for the images without proper implementation and then build child objects with different implementation.
These images will be used by a unique class that controls the user interface. This class will hold the different images in a ‘list’. We will use a list because of the dynamic storage that it provides. 
  
	

4.	Scope/initial requirements: 
A summary of the scope, potentially including a list of the major stakeholder goals to be addressed. A scope overview diagram is often useful, such as a use case diagram or a business process diagram. 
This game must provide a graphical user input that is both appealing and reflects the branding and the ‘look and feel’ of the business. The game will distribute in-store rewards based on high scores and achievements. The rewards must be reasonable in both value and frequency and also reflect the current business metrics.

5.	Cost estimation & Funding strategy:
The estimated cost of the project, presented as a range, and an indication of the funding approach for the project. 
The project will require 3 personal, 2 employed as developers and 1 as a project manager. These staff, being students, will be hired as slightly less than industry standard wage. Project Manager/owner $80/per hour. Developers $60/per hour.
The project prototype should be completed over 4 weeks at approximately 12 hours a week per person.
Person	Hours	Wage	Total
Monii	48	$80ph	3840
Chris	48	$60ph	2880
Zul	48	$60ph	2880
Total cost to business: $9600

6.	Release plan:
The project schedule showing number of iterations, their durations, and expected release dates. May use a high-level Gantt chart.
The project will be using a low level agile delivery method that will encourage quick development from the early phase in the project. The project will also use weekly iterations allowing us to have a very dynamic backlog and continue to focus on the tasks that are of the highest priority to our stakeholders.

7.	Risks:
A list of the critical project risks, mitigation strategies, and contingency plans.
•	Time: We have a very tight schedule to complete this prototype and small issues could cause this project to not be delivered on time.
•	The project lost 2 members prior to first iteration and the involvement of only 3 members puts increased stress on current members and may cause issues in completing the tasks. Also if 1 member is sick or unable to work, the team will struggle to deliver the project on time.
•	Acceptance, the open nature of the scope could cause some misunderstandings between the stakeholder and the project team causing an unexpected or unwanted prototype being a waste of time and money.

8.	Assumptions:
A list of key assumptions and decisions (if applicable).
We have permission to use SwinGame in a commercial venture.

9.	Software development process:
An indication of the process being followed (if applicable).
The project will use a test driven development style.
We will also use a low level agile methodology, specific methodology to be announced.

10.	Other project details (where applicable): 
a.	team makeup (resourcing plan)
•	Monii – Project owner / Developer / Tester
•	Chris – Developer / Designer /Tester
•	Zulkifli – Developer / Designer / Tester
b.	budget constraints
c.	communication plans
Team will communicate using Slack
d.	escalation procedures, and



e.	governance strategy. 
