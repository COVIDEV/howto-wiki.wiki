:sparkles: **Welcome to the COVIDEV wiki!** :sparkles:

In this article we are going to explain the core concepts and workflow with GitHub Projects, issues, milestones in our organization.

#### First is first
First of all we definitely recommend to setup [git-flow](https://github.com/nvie/gitflow) utility to make life easier, because our repositories are based on Vincent Driessen's branching model (also if you are not familiar with such kind of repository organization better to read at least [this guide](http://nvie.com/git-model)).

#### Introduction
We have tried a lot of project management tools like Trello, Asana, JIRA and etc. which has lead us to not over engineer and over complicate processes that can be done easy, simple and all-in-one place. Thanks GitHub for providing us not only with repositories, but also with such kind of simple and helpful organisation and project management services.

#### Core concepts
Basically, the idea is to store major milestones with accompanying notes to the GitHub projects boards in scope of organization, not the projects one. It's important to link these boards with corresponding milestones. The reason is to get the decoupled, short and clean roadmap for each project. We should also pay attention to critical issues, blockers and urgent actions by mark the board with something I called "emoji label", but not digging into the milestone details, better to link the corresponding issues/sub-milestones and persons responsible for particular parts. Do not mind about "emoji label" at the moment, going to explain such labels a little bit later, now it's time to talk about smaller, but much more important pieces of our management machine 🤣.

#### Milestoning
The building blocks of any milestone has moved a little bit down to the "project repository" scope. At first this kind of separation cleaning up the boards structure and shows naked roadmap. At second allows us to move all the issues exactly to the their "project repository" scope. In other words, as result, we have some kind of abstraction excluding everything distracting of a particular issue (task/enhancement/feature/etc). Maybe you want to ask how the developers should figure out the ordering and don't miss any critical issue in time? The answer is going to be easy as hell if you thought about priorities, but it's not enough and not so flexible anyway. And here come tags and groups in game to group and organise in better way. If you thought about "emoji label" mentioned earlier, you are probably wrong, they need us for another kind of job :)

#### Tagging, Grouping, Labeling
Okay, developers has some major milestones they don't care about actually at all, because the main assistants and flow controllers, or more simply friends, here is Tags, Groups and Labels. Better to see how they can be helpful and make our life much easier by organizing our product issues for example this way:

| Groups        | Tags                                    |
| ------------- | --------------------------------------- |
| platform      | mobile, web, desktop                    |    
| env           | test, dev, staging,  prod               |
| exp           | literal, UI, UX, transport              |
| improv        | enhancement, feature, optimization      |
| bug           | minor, critical, redunant, blocking     |
| inactive      | deprecated, wontfix, duplicate, blocked |
| pending       | inprogress, watchlist, nofeedback       |

In term of GitHub Labels we can add something like below:<br />
<img src="https://github.com/COVIDEV/howto-wiki/blob/master/TagsAndGroups.png" width="400">

As you can see we can easily imagine and add any kind of groups with corresponding tags which will help us to organize and distinguish all the issues as we want to. The last piece is "emoji label":

| The Meaning      | Emoji                  |
| ---------------  |----------------------- |
| Urgent/Critical  | :red_circle:           |
| Warning/Question | :large_orange_diamond: |
| Request/Edition  | :large_blue_circle:    |
| Info/Announcement| :black_circle:         |
| Review/Test/Beta | :white_circle:         |

With mapping kind of this one, we can easily mark boards with some distinctive sign to easily act in case of emergency.

Hope you like our nice and flexible organization of issues without third-party products and all-in-one solution.<br />
To be continued...