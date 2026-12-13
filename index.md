# LittNebula
[![ci-nextjs-application-template](https://github.com/littnebula/littnebulaapp/actions/workflows/ci.yml/badge.svg)](https://github.com/littnebula/littnebulaapp/actions/workflows/ci.yml)

## Table of contents
* [Overview](#overview)
* [User Guide](#user-guide)
* [Community Feedback](#community-feedback)
* [Developer Guide](#developer-guide)
* [Development History](#development-history)
* [Continuous Integration](#continuous-integration)
* [Project Milestones](#project-milestones)
* [Deployment](#deployment)
* [Example enhancements](#example-enhancements)
* [Contact Us](#contact-us)

## Overview
A hub where users can upload text, to be generated into word cloud data (word frequency dictionaries) that can be displayed as a visual cluster of words or an organized list, with tools for sharing, collaboration, research, and analysis. Word cloud data provides an analysis of both individual and collective thoughts from authors of a specific time period or culture, comparing the frequency of words and ideas used in different bodies of text and showing how they may change over time. 

LittNebula is a name inspired by the power of language and paying homage to ancient latin, one of the origins of the most widely spoken language in the world, where “Litt” is a shorthand for littera, meaning Literature and “Nebula”, meaning cloud. The modern concept of nebulas relating to space and astronomy invokes the same feeling of grandeur and depth that the research enabled by word clouds. Reinforcing this connection, the LittNebula utilizes a theme reminiscent of cosmology and astrological bodies in its color scheme, symbols, and terminology. 

For quick qualitative analyses, Territories, which contain the word frequency data of a given source text, will have analytical data derived from a series of calculations of averages, ratios and percentages based on the types of words, their respective frequency ranges and overall distributions of the words across the text. Territories will have a corrseponding "Astra" or Star that is generated from the analytics calculated, to be used for easy visual identification and comparison. 

In space, when floating dust and debris collects into a cohesive, distinct mass, it is often labeled as a Nebula, and when those Nebulas consolidate that mass into a single point, they form a Star. In LittNebula, it is these "Astrus" formed by these "Nebulas" of dust and fragments that drive our capacity to research and compare human Literature.  

Our organization can be found [here](https://github.com/littnebula).

The is webpage utilizes software engineering frameworks and templates such as:
* [React](https://reactjs.org/) for component-based UI implementation and routing.
* [React Bootstrap](https://react-bootstrap.github.io/) CSS Framework for UI design.
* [Nextjs-Application-Template](https://ics-software-engineering.github.io/nextjs-application-template/) Application Template Starter

## User Guide

The front page for any new user will give a brief message on what they can do, with links to the landing, search, and login or registration page. Clicking on the center logo will direct you to the organization home page, this webpage, you are currently at.
### Landing Page
![](doc/landingpagem3.png)
Immediately any visitor, login in or otherwise will be able to search, view and analyze cloud data, which will be referred  to as territories. To bookmark, perform comparative analysis, and create new territories, visitors must be logged in. 

### Registration
![](doc/registerm3.png)
On the registration page, new users will be asked to supply their email address and a password for authentication.

### User Homepage
![](doc/dashboardm3.png)
Upon successfully logging in users will be met with their curated dashboard which will display the territories they have created, have editing privileges to, have bookmarked for easy access and a list of their most recent territories interacted with. Users are able to create, display, and edit clusters to analyze two or more territories.

### Create New Territory
![](doc/createwordcloudm3.png)
Plain text copies of the literary sources to be explored are allowed, Users can copy and paste text into a text area, which will be extracted and displayed in to the same input text area for users to review. Below the source text display, are options for the user to define such as the kind of language used in the source text, the the citations for each source text used, including links, tags for more better search results, a title and description of the word cloud data, and the visibility of the territory to other users on the webpage. For cosmetic options to better differentiate Territories, users can modify the main color and icon that will be displayed alongside the Word Cloud.

### Edit Territory
![](doc/editwordcloudm3.png)
After creating the word cloud data, users are directed to the edit page of that word cloud data, where they can immediately see every unique word that was found, the number of times each one shows up, and options for excluding words, merging word frequencies for similar words, and modifying other aspects of the territory. Users may also change the language of a Territory however, this will only change the Language displayed not how the words are parsed from a given source, doing so requires creating a new Territory with the same text. 

### View Territory
![](doc/viewterritorym3.png)
After creating a territory, users will be able to view their word cloud and analyze their word cloud with a variety of charts and graphs. Public Territories can be viewed and searched by all visitors, Restricted Territories can only be viewed by those with a direct link to the examination page, and Private Territories can only be accessed by the creator and assigned editors.

### Create New Cluster
![](doc/createclusterm3.png)
![](doc/addmanym3.png)
Users are able choose available word cloud territories to view in a cluster for analyzing, with options restricted to only the word clouds they have created or have bookmarked. Users are also able to add Territories in batch .txt file uploads, with the option to instantly collect them into a new cluster.

### View Cluster
![](doc/viewclusterpagem3.png)
![](doc/clusterwebm3.png)
![](doc/clustertrendm3.png)
After creating a cluster, users will be able to view word cloud territories in an overview, web, split, or trending display for analysis. In depth analysis using charts and graphs are available to view along with word lists, descriptions, and comments. Overview provides the wordcloud and astra generated from merging the Territories into one. Web highlights the relative frequencies of the words in each Territory's word cloud and any words that are shared through edges connecting the same words. Split view gives users the option to quickly compare each Territory's scale and Astra. Trending is a more focused word sharing analysis for tracking the counts of each word in the Trending set, throughout all territories.

### View Profiles
![](doc/viewprofilepagem3.png)
Registered users will be able to view current profiles that are registered in the database. They will be able to view others profiles and their associated public word clouds.

### Report
![](doc/userreportm3.png)
All users can report a territory or cluster. Reports get sent to admins to review. 

### Searching
![](doc/searchpagem3.png)
For searching for the specific territories, users can input key words in titles, or for specific topics, filtering all public territories by their tags. 
They can also search for other users registered in the database. For private territories, users can only access those via their bookmarks or by accessing the direct links shared by the owners of those territories.

### Admin
![](doc/usermanagementm3.png)
![](doc/reportpagem3.png)
![](doc/adminmanagem3.png)
Admins are able to view all registered users and view their profiles within the database.
Admins can also view current active reports on a user and any past reports that have been resolved.
Once a ban report has been submitted by an admin, they must go through the report and resolve it to fully implement the ban. Admins can enter comments at each step.

### Legal Disclaimer
![](doc/legaldisclaimerm3.png)
A Legal notice that protects the faculty of LittNebula from liability in cases of copyright infringment and outlines courses of action that will be taken when an infringment has been exposed to the team. 

## Community Feedback
We are interested in your experience using LittNebula! If you would like, please take a couple of minutes to email us at LitteraNebulaTeam@gmail.com, telling us about any issues, suggestion for improvements or other comments on your use of the site and how we can improve the site to enhance that experience.

Throughout the development of LittNebula input from students hailing from a variety of fields such as law, chemistry, medicine, and art have provided feedback that has been integral to look, feel, and utility of LittNebula. 

Early on in the project, the LittNebula Team was unsure of how to expand the use of the "Word Cloud" concept to enable better qualitative research, due to personal disinterest in the topic, however this sentiment was shared by many students of UH Manoa who experienced the web application in its infancy, with testimonies such as: 
> I honestly would never use this outside of like... maybe on old essays just to see what it would look like
> I could probably use this with like a lawsuit or court case to see what words stood out, but that stuff is kinda not that useful you know?
> it's kinda awkward using it on my phone....

From these responses, LittNebula realized that to make the webpage better, they should not restrict themselves to only using word clouds to display data, instead they devised new ways to operate on that same word frequency model, reshaping it into various charts, tangled word webs, scatter plots, and condensing all that new information into a single 5 point polygonal representation of word Cloud, known as an Astra. Using this Astra, vast swaths of text could be condense into simple visual models that could be easily compared and analyzed, with these Astra mapped to various traits of a written work that combine to describe the general "character" of those texts. This approach to analyzing can be used to study the unique writing styles and literary habits of authors, literature within distinct genres, time periods, and even text generated by algorithms. The potential for expanding LittNebula's capabilities can even reach into mapping the "emotions and tone" of text.

More feedback included the redesign of certain ui elements and styles for how items are listed to cater to mobile users. Though much of the ui has been revamped to enable a smoother experience for mobile users, there still remain a handful of pages that are restricted to the desktop view.


## Developer Guide

### Installation

1. **Install PostgreSQL** and create a database for your app:
	```bash
	createdb littnebuladb
	```

2. **Clone this template** (or use the "Use this template" button on GitHub to create your own repo).

3. **Install dependencies:**
	```bash
	npm install
	```

4. **Create your .env file:**
	- Copy `sample.env` to `.env` and update the `DATABASE_URL` to match your PostgreSQL setup.

5. **Run database migrations:**
	```bash
	npx prisma migrate dev
	```

6. **Generate Prisma client:**
	```bash
	npx prisma generate
	```

7. **Seed the database:**
	```bash
	npm run seed
	```

8. **Start the development server:**
	```bash
	npm run dev
	```

The app will be available at [http://localhost:3000](http://localhost:3000).

See the [template documentation](http://ics-software-engineering.github.io/nextjs-application-template/) for more details and walkthroughs.

### Deployment
Following the Steps above to setup the project on your local device,
For deploying this project to Vercel, Ensure that you have

* Created a Vercel account
* A Prisma database created that is affiliated with that Vercel account
* Installed vercel to your project, install globally for multiple projects that use vercel

```
$ npm i -g vercel
```

1. **Vercel Project Setup**
Create a new project in your Vercel dashboard and connect your own github repository where the project files are located to that Vercel project. Link the online database to your Vercel project if not already done.
In your local environment, install vercel and run the command below in the project directory.
```
$ vercel link
```
2. **Connecting to Online Database**
Retrieve your vercel database environment variables using the command 
```
$ vercel env pull
```
Ensure that the project database schema is pushed to the online database using 
```
$ npx prisma db push
```
3. **Seeding Online Database**
Proceed to seed your database with 
```
$ npx prisma db seed
```
and check from your Vercel dashboard for a successful database update. 
If database contains new users, the project has been successfully deployed.
Verify by logging into one of the default users: john@foo.com or admin@foo.com

### Application Design

LittNebula is based upon [Nextjs-Application-Template](https://ics-software-engineering.github.io/nextjs-application-template/). Please use the videos and documentation at this site to better acquaint yourself with the basic application design in LittNebula.

UI Design and focus attempts a hybrid style that blends mobile navigations and buttons with wider desktop viewports.

### Data model

LittNebula utilizes the 5 primary models: 
* Users 
* Wordclouds
* Collections
* Comments 
* Reports

Users must have a unique email and a corresponding password for authentication. 
Each user will have collections of unique wordcloud ids to denote which wordclouds they own, have editing priviliges to, or have bookmarked for review.

New users can create Wordclouds
Each Wordcloud will contain a dictionary of unique words and the amount of times they appear in the given source text, the total number of words in those source text, the language used, citations for each text used to generate the word cloud, a title and description describing what the wordcloud is about, tags for more detailed search results, and a collection of comments by users. 

All wordclouds and comments will have a unique Id, an owner string, and an editors string array property that will be used to show who created them and who has access to modify or delete them.

Join tables will be used for tracking bookmarked WordClouds and recently viewed WordClouds for each user

For both Users and Wordclouds, a customizable display color and icon are modifiable by the user at any time (Currently only wordclouds are mutable, users will have a separate pop menu in future updates)

For Advance operations and research into word clouds of large swaths of text, users can create Collections of wordclouds called clusters, where wordclouds can be compared against the aggregate data, analysing where specific words are concentrated or shared between different territories. Individual words can be focused on in a separate panel to observe how their frequencies change between each territory.

Comments are available in both Territories (WordClouds) and Clusters (Collections) for users to give feedback and ask questions.

Reports will be available to user to help notify admins of specific users, wordclouds, or clusters that violate the use policy of the web app. Admins can make their own reports. Reports document the context, reason, users or posts involved, and the actions admins have or have not taken so far. Abuse of the report system is also subject to reporting, conducted by Administrators of LittNebula.

## Development History
* 2026-11-05 : Create development document for initial planning of project execution. 
* 2026-11-06 : Create organization Homepage and web application repository. 
* 2026-11-12 : Database Migrated and interacting with Vercel Deployed Webpage
* 2026-11-14 : Users interactions with database, Creating, Editing, and Deleting entries are implemented
* 2026-11-17 : Milestone 1 Project tasks completed and merged to main branch
* 2026-11-26 : Collection analysis features implemented into Web App
* 2026-11-29 : Milestone 2 Project tasks completed and merged to main branch
* 2026-12-06 : Added Major Overhaul of Territory and Cluster Analysis features
* 2026-12-11 : Finalized Reporting System
* 2026-12-12 : Milestone 3 Project tasks completed and merged to main branch

[Effort Estimation Data Table](https://docs.google.com/spreadsheets/d/1khXvByQukl3KQl1FbQFQZYc5ErXzuMwDcx1zHsAPF2Q/edit?usp=sharing)


## Continuous Integration
LittNebula is developed in accordance with coding standards outlined with ESlint and at every commit, unit testing is performed and documented through github actions.

## Deployment

LittNebula is deployed on Vercel and can be accessed here:

[https://littnebulaapp.vercel.app/](https://littnebulaapp.vercel.app/)

## Project Milestones

### Milestone 1 (M1)

Our [M1 Project page](https://github.com/orgs/littnebula/projects/2) shows all issues created and completed with full time estimations.
* Basic mockup pages for home page, user profile, viewing, creating and editing word clouds, search, and admin dashboard
* Users can create, modify, and share word clouds
* Users can comment on, bookmark, and view wordclouds other users have made 

### Milestone 2 (M2)

Our [M2 Project page](https://github.com/orgs/littnebula/projects/4) shows all issues created and completed with full time estimations.
* Word Clouds can be analyzed and grouped together in Collections
* Updated styles for Word cloud viewing links and searching
* Included Legal Notice / Disclaimer for use of Web App

### Milestone 3 (M3)
Our [M3 Project page](https://github.com/orgs/littnebula/projects/5) shows the current issues planned for the third milestone.
* Word Clouds provide more indepth analytics data for users to review
* Word Clouds and Clusters generate a single Astra that represents the overall "character" of a given work or seires of works, through 5 key aspects (Focus, Variety, Complexity, Mass, and Sampling)
* Clusters Display shared words and relative word frequencies in a web of bubbles corresponding to each entry in a word cloud
* Clusters can compare the Astra configurations of each Territory in the split view panel
* Most Buttons and UI now use custom styles, rather than default bootstrap classes
* Landing Page and Search now use up more space to display more Word clouds and items in the given screen dimensions
* Reporting System implemented to enable admins the ability to ban users

## Example Enhancements

There are a number of simple enhancements you can make to the system to become better acquainted with the codebase:
* Allow users to upload their own profile picture
* Assigning a thumbnail to each Territory rather than an icon, and a preview of the word cloud when cursor is hovering over a link to view it
* Expand the Analysis features for wordclouds to allow for sorting Territories, displaying more analytics
* Add new aspect of the Territories that deals withthe emotional valence of a given source text, calculated from the overall positive or negative emotional connotations associated with certain words.
* Expand the source text input to allow files like docx, pdf, or code file like jsx or tsx, whose contents are extracted and pasted into the input box.
* Create a more robust search engine that can still give results for key words, or tags that are slightly misspelled and allow the selection of mutliple tags at once. 
* Optimize how data is stored and retrieved when loading relevant pages that display them, reducing load times to fractions of a second
* Allowing users to bookmark wordclouds and clusters from the links instead of just the viewing pages.


## Contact Us

LittNebula is designed, implemented, and maintained by [Kevin Lee](https://leek7.github.io/) and [Au Quang](https://quangau0298.github.io/).

[Team Contract](https://docs.google.com/document/d/1K-Z6O15edzg4vVwJW1Ri5eDH_MEYKxb6_zQOc_Yk1P4/edit?tab=t.0)

For any further questions on our organization or project, please contact us at LitteraNebulaTeam@gmail.com
