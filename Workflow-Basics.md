:sparkles: **Welcome to the COVIDEV wiki!** :sparkles:

In this article we are going to explain the core concepts and workflow with GitHub Projects, issues, milestones in our organization.

#### First is first
First of all we definitely recommend to setup [git-flow](https://github.com/nvie/gitflow) utility to make life easier, because our repositories are based on Vincent Driessen's branching model (also if you are not familiar with such kind of repository organization better to read at least [this guide](http://nvie.com/git-model)).

#### Introduction
We have tried a lot of project management tools like Trello, Asana, JIRA and etc. which has lead us to not over engineer and over complicate processes that can be done easy, simple and all-in-one place. Thanks GitHub for providing us not only with repositories, but also with such kind of simple and helpful organization and project management services.

#### Core concepts
Basically, the idea is to store major milestones with accompanying notes to the GitHub projects boards in scope of organization, not the projects one. It's important to link these boards with corresponding milestones. The reason is to get decoupled, short and clean roadmap for each project. We should also pay attention to critical issues, blockers and urgent actions, by tagging the board somehow, I decided to use specific "emoji" for this purposes. Another important idiom is to not digging into the milestone details in this scope, but not forget to link the corresponding issues/sub-milestones and responsible persons to move it forward as well. Do not mind about "emoji" at the moment, I will explain how they can be really helpful a little bit later, now it's time to talk about smaller, but much more important pieces of our management machine 🤣.

#### Milestoning
The building blocks of any milestone has moved a little bit down to the "project repository" scope. At first this kind of separation cleaning up the boards structure and shows naked roadmap. At second allows us to move all the issues exactly to the their "project repository" scope. In other words, in the end, we have some kind of abstracted everything distracting of a particular issue (task/enhancement/feature/etc). Maybe you want to ask how the developers figure out in which order is better to react and don't miss any critical issues? The answers going to be simple as hell, especially if we thought about priorities, but it's not enough and not so flexible anyway. Here come Tags and Groups to play. They can help us group and organize issues in better way.

#### Tagging, Grouping, Labeling
Okay, developers has some major milestones they should don't care about at all, better to care about main assistants and flow controllers, or more simply our new friends. Tags, Groups and Labels. Better to see how we can use them by examples below:

| Groups        | Tags                                    |
| ------------- | --------------------------------------- |
| platform      | mobile, web, desktop                    |    
| env           | test, dev, staging,  prod               |
| exp           | literal, UI, UX, transport              |
| improv        | enhancement, feature, optimization      |
| bug           | minor, critical, redunant, blocking     |
| inactive      | deprecated, wontfix, duplicate, blocked |
| pending       | inprogress, watchlist, nofeedback       |

In term of GitHub we can organize issues Labels in many ways, for example:<br />
<img src="https://github.com/COVIDEV/howto-wiki/blob/master/TagsAndGroups.png" width="400">

Now we can easily imagine and add any kind of groups with corresponding tags which will help us to organize and distinguish all the issues as we want. At last "emoji label" left:

| The Meaning      | Emoji                  |
| ---------------  |----------------------- |
| Urgent/Critical  | :red_circle:           |
| Warning/Question | :large_orange_diamond: |
| Request/Edition  | :large_blue_circle:    |
| Info/Announcement| :black_circle:         |
| Review/Test/Beta | :white_circle:         |

With mapping like this one, we can easily tag boards with some distinctive sign and easily react in case of emergency.

Hope you like our nice and flexible organization of issues without third-party products as all-in-one solution.<br />
To be continued...