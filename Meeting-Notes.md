Here are all our meeting notes.

# January 14 2022

### Key topics:

### What are the current issue(s)?

-   Traffics arent optimized to external factors (human errors like accidents extreme surplus)
-   Not optmised for foot traffic (no traffic why make someone wait 30 seconds to change light???)
-   Cars idling creating more pollution
-   Designed for drivers (every person should be equal except emergency vehicles)

### What's our goal?

-   System of traffic lights that communicate to eachother and provide the end user (pedestrians and drivers) with the least amount of waiting time

### What is our final product/service?

-   Retrainable/transferable model that optmizes traffic lights for an urban area (this includes unity simulation for visualization)

### What is our minimum viable product?

-   Working model (for a specific city) and show traffic metric improvements (via text format)

### How to measure success?

-   View the mean wait time of every person at specfic intersections

### What is the market product?

-   Same as final product

### When will future meetings be held?

-   8:30 pm on Thursdays weekly

### Reaching out to prof Branco?

-   Greg reach out for her schedule and we will figure out time
    -   Edit: Meetings are Bi-Weekly at 3pm starting January 25th 2022 https://uottawa-ca.zoom.us/j/91757809128?pwd=bWxTdythbWFhT2kxUFVQajZsMHZaZz09

## Our task for next week?

-   Schedule meetings with Prof Branco
-   Talk to professor lethbridge about finding someone at the city with exact knowledge of traffic light configurations

### Research topics:

### **ACTION**: Find one or two research papers and do a summary about it

-   Traffic light configurations
-   Existing traffic prediction models
-   Find city specifc traffic data (not highway)
-   Find more common issues with current traffic in (Toronto or where we can find data)
-   How we can use unity

# January 20 2022

## Key Topics:

### Last opportunity to change project ideas...

-   Echo friendly instacart...
-   Companies like table, microsoft power BI, they have tools for data visulizations, see what data they have
-   PollHub
-   More trust in traffic light after this meeting

### Scope minimization?

-   Start with one intersection for first semester than branch to other afterwards

### **ACTION** Task for the next week:

-   Meet with professor branco -> talk about project feasability
-   Talk to Lethbridge regarding coding concerns and project deadlines and project critereas
-   Come up with new project ideas

# January 21 2022

Meeting with Lethbridge Jan 21st

## How to conform with requirements?

Don't worry about that, just make sure you have progress to show

## Final product for ML project?

-   We will not be able to install this physically, our case is Proof of case experiment
-   Outcome: simulation environment
-   Another idea: Use Machine learning to make time adjustments
-   SUMO simulation: use toronto dataset volume
-   start with one intersection
-   IDEA: USE SIMULATION using real data

# January 24 2022

## Meeting with Prof Branco tomorrow

-   Introduce everyone
-   our experience of machine learning
-   Talk about what we envision: System of traffic lights that communicate to eachother and provide the end user (pedestrians and drivers) with the least amount of waiting time for a city disctrict in Toronto
-   Go over project scope of toronto
-   talk about the data we have
-   explain research we have conducted
    -   SUMO Soorya
    -   Reinforcement learning -> Q-learning
    -   Deep learning to predict traffic flow given historic data (including weather) (vehicle traffic only)
-   Ask feasability of our project
-   Open the floor to the professor
-   Goal of the

## Project scope

-   Narrow scope to Toronto. We have data for that.
-   Low-level solution is still a win for us

## New research

## How can we modify/utilize what has been done and make our project different

-   Focus on Toronto we have 750 000 13 time minute intervals from 1984 to 2021
-   Financial or entertainment disctrict
-   specific set of lights
-   include walking, cars, bikes (topic including more scooters)

## Models

-   RL -> Q-Learning
-   Deep

## New ideas

### Future meeting discussion on Friday

-   Tinder for project partners (Espcially with covid)
-   Decentralized kickstarter
-   Decentralized casino

# January 25 2022

Meeting with professor Branco Jan 25th 2022,

First meeting with Professor Branco regarding Traffic Light AI application

## Professor stated she thinks the following are valid ideas:

-   Focusing area of study to one point (such as one intersection)
-   Collecting weather related data
-   Including ttc cars (for Toronto)

## Initial points brought up by professor:

-   There is more to than just one intersection
-   Changing one intersection greatly influences surrounding ones
-   Start with one though is a good idea

## Suggestions as to how to evaluated model:

-   Average wait time for each person
-   Measure the average training time of model
-   Measure average prediction time of model (Example: Naive models predict faster but could be not as good)
-   The actual model size (these metrics give us perspective on all different models)

## Defining a clear goal

-   Setting a baseline and improving on it
    -   Using more minor metrics (example: flow and average wait time)

## Suggested plan for first four months

1. Define experiment in one spot
2. 1st simulation with normal data (allows baseline metrics)
3. Another simulation with basic very basic/simple model (allows baseline metrics)
4. slowly improve model in every iteration

## Professor's opinion on feasability?

-   Definintely feasible in 8 months
-   Lots of tools available and prepared (start with those)
-   We can go learn particular algorithms and combine different algorithms
-   She does not expect that many issues from our goals and what we have been telling her
-   We will have a good experience if we continue with this.

## Professor's possible roles in project:

-   2 terms winter and fall
-   She is supposed to client
-   Help with alternatives
-   Propose solutions and advice when we are sometime stuck

## Other points to remember

-   A model may be look good and nice but if it can't perform in the required time it can lead to traffic congestion!
-   We should compare to what is already in place.
-   Important to remeber have temporal trends on model.
-   There a peaks in some moments of the day
-   We will want later to refine evaluation on certain time of the day.
-   Are we more effective on what time range of the day?
-   We can analyse the effects of the model on different times of the day.
-   KEEP TRACK OF PERFORMANCE ON Different time slots.

## TODO before next meeting:

-   have intersection selected
-   more analysis on that interseciton
-   more data on that interseciton
-   more research papers.
-   different techniques
-   weather data
-   start looking into sumo and our data

## What is our final prodcut:

-   Writing research paper
-   Simulations of several iterations
-   End up with prototype possibly ? (We can focus on this after ending )

# January 28 2022

## Next meeting with professor Branco:

-   Select intersection before hand
-   Using Compute Canada?

## Dividing tasks:

### Mark - SUMO:

-   Looking everything sumo
-   Tutorials
-   Documentation

### Greg and Soorya - Reading and research papers:

-   Should be main focus
-   Find out what works
-   What does not work
-   different approaches
-   details of specific reports

### Hrithik - General data analysis on weather, traffic, other:

-   Hrithik will look
-   Try to use data to answer questions
-   Try to find occurences of traffic jams
-   average number of pedestrians
-   average wait of all stakeholders in intersection
-   Finding where the most traffic Jam is

# January 31 2022

## Data issues:

-   Data from Toronto is severly lacking number of days
-   Need to find new datasets

## UTD19

-   Downloading data set will take several hours
-   Contains data for city of toronto

# February 2 2022

## Data issues

## Reaching out to prof Branco about data

## Suggestions

## Greg

-   Reaching out to Toronto research team
-   reaching out to personal contact
-   reach out to prof branco with all available information for data
-   move to weekly meetings with prof branco
-   Yuri

Add data to drive
add notebook

# February 7 2022

## Data updates:

-   Bathurst and Kiing street
-   Second largest amount of data points 139 706 data points
-   consistent amount of data thorugh 2017-2018
-   Bathurst St/ King St W

## findings from scenario -Soorya:

-   issues with finding wide spread data
-   Had two scenarios
    -   one intersection with a lot a date withing one month
    -   One intersection with data spread out over one year
-   Weather data was hourly, made assumption and divided weather equally over their 5 minute intervals

## Things to before meeting with prof tomorrow:

-   Show Hrithik intersection data
-   Bathurst and king (most complicated)
-   Young and king (medium complicated)
-   Richmond and jarvis (easiest)
-   show each street on google maps
-   1 business week for each month from November 2017 - October 2018
-   Talk about traffic flow prediction
-   Moving to weekly meetings with prof
-   Where to focus on (traffic flow prediction)

## weather data:

-   Open weather API
-   still looking at weather data

# February 9 2022

In class resume of what group 17 is doing:

-   Deeper dive into data analysis
-   Meeting with client later today, planning to move our biweekly
    meetings to weekly as our project is starting to pick up some pace
-   Narrowed down which intersections we will start our study with
    -   We have three A very complex, not so complex, a basic one
-   Looking for weather data with precipication
-   Talked to other industry professionals about acqruing data/talk about lack of data. Reach our to a
    professor at UNB, Researchers from Cyro Egypt that worked at UofT, one other economics expert.
-   Take an approach of prediction traffic flow in 15 minute intervals use last couple of intervals
-   Right now we are looking into creating a very basic traffic flow prediction
-   Have someone on the team working on becoming a SUMO (Simulation of Urban MObility) expert

Meeting with Prof Branco Feb 9th 2022

## Intro:

-   Review of our data

## Intersection:

-   Removing TTC just means one less thing to predict
-   Think about bycicles each 15 minutes in each one of the directions;
-   What we build for bycicles is its own model; predicting cars;
-   Problem may be have much data we have to train each one of the models
-   Try Contacting city of Toronto if they have more data (maybe even more recent!)
-   Prof thinking: if we start with model on past data in intersection, use one week to train next week, how good are we using past 5 days hte next 5 days;
-   Used model similar to data streams
-   Train and test consider time
-   we can use previous window to predict next window observe the accuracy, retrain with that new infor
-   train on 15 minutes, prequential evaluation
-   use first date to predict next data
-   see what we can extrapolate;
-   try with one week with the week of next month
-   Bigger windows means more data to perfom
-   seperation between weeks could be an issue
-   but if the best model is using one day to predict next, use that one
-   we need to test if wider window is better or smaller window is better
-   We need weather and historucal data (precipitation, visiability, temperature (whatever we can collcect, even catagorical values, more specific is better, as much detail as possible))
-   bicycle rental data with weather (can predict how many bicycles will be rented using weather ) (just an example)
-   Professor in Kanata North (to see he can do or anything interesting)

## Soorya Research paper:

-   spelling mistakes in research paper = discredited

## For us next week;

-   Look into building small model (working on specific time window)
-   Finding weather data
-   Reach out to city of Toronto

# February 15 2022

## Prof Branco update:

-   Generating Data
-   great news
-   may have access to lab
-   Professor Burak Kantarci (la)

## Data update:

-   City of Toronto data looking like may

## Advice for prediction:

-   Look into window time series model
-   Need to take window into account
-   Multiflow: https://scikit-multiflow.github.io/
-   Riverl Flow: https://riverml.xyz/latest/
-   Use these models
-   Avoid calssification

## For next week:

-   Research papers
-   Generating sumo data
-   Time series model
-   Toronto data
-   Research papers

# February 28 2022

## Acquiring data from city of Toronto:

-   Currently still waiting on response, they said withing two weeks (Starting Feb 22, 2022)
-   Will follow up on Wednesday

## Traffic prediciton

-   River ML - Hrithik will try and
-   Scikit-learn very similar (similar models) incremental learning varies little

## Sumo Update

-   Maybe tomorrow we discuss this

## Deep Q Learning approach:

-   Talk about the possibility of using simulation data
-   Youtube series to follow for a good base: [here](https://www.youtube.com/playlist?list=PLZbbT5o_s2xoWNVdDudn51XM8lOuZ_Njv)

## What to cover with professor Branco tomorrow:

-   Talking about visiting lab
-   Deep Q Learning
-   Present how incremental learning went

# March 1 2022

## Review:

-   Small review of what was discussed yesterday (City of Toronto)

## Soorya Approach of using some error to compare effcacity of RiverFlow model:

-   This is not main goal
-   Good compairison metric

## Hrithik discussion about River:

-   Prediciting bicycles going East
-   Standard Scaling; some gaps in knowledge
-   Question: Lets say we train and predict (accuracy of 90% for example): How do we put that back in training?
    River should take care of this for us, pretention? is option in River to do this, will print plot and take care of this
    the idea of this is you have model trainined on 100 instances you predict 101. Train and predict next value; how do we account for inaccuracy?
    we don't look at it too much, we care more about how the model is behaving more over time. Maybe look into multiflow, we want to see evoluation of metrics
-   mean squared error is better metric,
-   mean abs error gives exact difference
-   focus on real values
-   Suggestion to avoid leakage (you can compose a pipeline)

## Greg

-   Optmizie things a bit
-   We want to past decisions
-   Look into compute canada tutorial (1 hour, guide us through how to run our jobs)
-   Compute canada

## Things Prof Branco has planned:

-   Check with professor Bourac when we could visit adn what information could be useful for us to visit.
-   Talk about to do virtual tour

## On our end:

-   Mark: Sumo simulation
-   Hrithik continue to work on sliding windo prediction
-   Greg, look more into DeepQLearning,

# March 8 2022

## What to chat about

-   Mark progress with SUMO
-   Greg & Soorya struggling with River

## Linear Regression:

-   Problem with models currently
-   Linear regression should work

## Meeting with Porf Branco Tmr:

-   Show Graphs (Mark and Greg)
-   Hrithik update on model
-   Change of scope for first semester getting accurate flow
-   Meeting at simulation LAB ASAP
-   Flow prediction:
    -   Should we predict volume for each leg/dir for each car type for each intersection
    -   Sinusidoal approach (bigger error but we can move on in project)

# March 9 2022

## Issues with weather data:

-   Fixed them (mode/interpolation, previous values)
-   Keep track of these issues because we can write about this
-   Avoid mode

## Suggestion

-   There is possibility of doing inputation using a model . Use all data to predict column

## Clarification of the standard scaler

## Send dates for lab meetup

# March 10 2022

## Tackling more data issues:

-   Sent another email to city toronto asking for clarification
-   If there is no fix for the data or no explanation we can run with it or go to professor burak;

## Hoping city of Toronto can save us

## Follow up wiht Prof Branco:

-   Meeting with prof Burak;

# March 14 2022

## Finding client

-   Hrithik talking to Casey
-   Confirm with Prof Branco
-   Meeting with professor Branco tomorrow

## Prioritization of things

-   Meeting with TA and/or professor but after meeting with Client
-   Confirm what needs to be done
-   Avoid grade being affected
-   Writing requirements for application
-   UI prototypes
-   CI/CD
-   Delegate tasks after tomorrow

## Project wise

-   React Front-End
-   Node JS backend
-   Final demo, showcase front-end

## Meeting with Prof Branco

-   Push back
-   Given we are far into semester and the fact we have not had a ton of progress in comparison to other groups taking the course... After hearing professor lethbridge speak in our lecture last friday, may not be the best idea in from an academic standpoint. We do have memebers with much better web development experience

# March 15 2022

## Client wise

-   Does not want to leave us without a client
-   Casey Li is most likely our first option
-   Possibly reach out to more clients if Casey can't

Hrithik will meet with protential client today at 5:30pm

# March 21 2022

### First meeting with Casey
* Introductions of each student

### Review of requiremnets
* Hrithik explaining requirements available on wiki
* Feeback from Casey:
	* Maybe add, brief description of observatory
	* Talk about MVP
	* Its okay to aim higher but really scale MVP down so small so we are 99% we will hit those features
	* Small, ugly and feature deprieved it is... it still brings value
	* Once we are past MVP everything else is gravy
* Mark asking what service would you like to see included:
	* Some of the tools we use that have apis, github, trello, freshbooks, payment evolution and google suite stuff (google calendar)
* Our target audience is general population but we can narrow scope to Casey as our user
	* Casey Feeback: it may make it easier for us to get feedback because he can give us real use cases. For example; number of cards in each colum in trello; Freshbooks the number of hours each team member has worked; Integration with some of these apps may be rough
	* If we get 2 or more services working clearly it would prove the concept. 
	* If we are okay with this it would remove friction
* Mark introducing Passport JS
	* Casey feedback from client perspective: dont care what we use, just pick any two you are giving me benefit (one could work but we want to prove multiservice application)
	* Trello and github
* Hrithik to mark -> How passport work? -> you receive token -> use token for get and post requests
* Back to list of services for first MVP:
	* Github 
	* Google suite (gmail or google calendar (% of time booked in meetings) ) [Google calendar second]
	* Trello
	* Freshbooks (Casey first pick)
		* Not a lot of inforation not easily given but its there 

### Simple UI/UX design feeback 
* Casey feeback:
	* With this project do a super strict MVP (email, password, show freshbooks graph this is the MMVP)
	* For the project we want to finish at the end of the next semester:
		* Is it we choose graphs for the user or can you really create own graphs? (in terms of middle MVP)
			* Hrithik response we hope users create the chart
			* Once we know service and whats available we can setup default graphs (cookie cutter graphs)
		* Casey envision onboarding preview ( click here to change y axis) (now try changing x axis)
		* be very strict on types of graphs we can build for MVP
		* OBuild our app from front to back (only certain graph, only certain data, only certain colour then slowly add more)
	* End of this course login link freshbooks and build my first graph
	* Have specific integration points but the layer above those points needs to be generic (data from freshbooks massage it into a generic datasets)
	* Our front end graph should know as little as possible from that application 
	* Our grpah will just take is date numbers and values
	* Generic and scalable
* Casey: should we set a goal of a graph to create?; Lets start really simple; select fresbooks I want to see total amount of time logged for the entire team (x axis is day, y axis is number of hours logged)
	* If we get to that we will get more
* Casey google calendar: (x axis march 7th to march 14th, y axis number of hours scheudle in meetings)
* Pre

## Goal for presentation in 3 weeks
* Login
* connect to api
* pre created graph
* Casey: idc about anything else I just want to see graph, (cut out everything and get to the value)

## Goal before next meeting:
* Have it essentially done

### Backend with Mark

# April 4 2022

Meeting April 4th, With Casey


## Topics

### Hrithik Showing front end:
* Good progress

### Mark on backend update:
* Simple google calendar

### Next steps:
* Integrate backend front end
* get chart and populate
* Finish 90% of project by end of Summer
* reconvene first week of May or next circle

### Casey recommendation:
* Have a tool where you can re-arrange features easily (agile combined with some high level schedule)
* Between To-Do (Github project) have a high level view of what next two weeks are going to look like
* Don't waste too much time planning 
* Cover what we have done
* Any ideas just through them in to do

### Presentation:
* April 11th
* Code Freeze Friday April 8th

### Next step:
* Focus on exams after presentation


# July 25th, 2022

Meeting May 16th, With Casey


## Topics
* Hackathon weekend
	- Create MVP
	- Single service (probably google calendar)

### Casey Comments
* What might aid us in moving fast, get all of the non real dev stuff out of the way
	- Dont waste time on logistics or on set up
	- Only dev work
* Focus on one google calender integration
	- Have the one complete flow from start to end done
	
# July 25th, 2022

Meeting May 16th, With Casey


## Topics
* Hackathon weekend
	- Create MVP
	- Single service (probably google calendar)

### Casey Comments
* What might aid us in moving fast, get all of the non real dev stuff out of the way
	- Dont waste time on logistics or on set up
	- Only dev work
* Focus on one google calender integration
	- Have the one complete flow from start to end done
	
# September 12th, 2022

Meeting September 12th, With Casey

## Topics
* Plan until october 20th
	- Penalty for missing meetings/work sessions = coffee for all other members (there are exceptions of course)
	- meeting mon, tue, wed, thur for 2 hours
* Flask demo for connecting to Google calendar

* Simple questions for data
	 - List at end with meetings of people
		- See over a course of week or month how many hours am I spending with people i am encoutering (client)
		- How many meetings spent per client
		- Secify a list of address as a group of people (everyone with @bite is one group everyone with @anything else)
		- Suggestion of when you have a free slot ...
		- say work 9-5 we have all events and gaps, literally have an export of text version of all free slots
		
### Casey Comments
- Anything where you get that end to end use case
- Does not really mater if graphs are good or bad (what is important is that it gets done)
- Get a good idea of what exaclty we want for oct 20th,
- The demo we showed him was a major milestone
- Satisfy your course requirements

## Gameplan
- Have one google calendar service for oct 20th,
- clean UI
- New meeting time biweekly meeting on wednesday's at 5pm





