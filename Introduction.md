:sparkles: **Welcome to the COVIDEV wiki!** :sparkles:

Here we going to provide the core concepts and workflow explanation with GitHub Projects, issues, milestones and etc.

#### First is first
First of all it's better to setup [git-flow](https://github.com/nvie/gitflow) utility to make life easier, because we are using Vincent Driessen's branching model in our projects (also if you are not familiar with this branching model it is recommended to read at least [this guide](http://nvie.com/git-model)).

#### Introduction
We have tried some project management tools like Asana, JIRA and etc. which has lead us to not over engineer and over complicate something that can be done easy, simple and all in one place. Thanks GitHub for providing us not only with repositories, but with such kind of productive and amazing services which can help us in organisation and project management.

#### Core concepts
Basically the idea is to put primary milestones and their notes to the GitHub projects boards on the organisation level. This type of boards should be linked with the corresponding milestones and contains short notes (checklists). This approach provides an opportunity to not only see the overall big picture for each project, but also some critical questions or blockers with the responsible person as well. The notes should not explain the detailed milestone description, the role of notes is to link the corresponding issues/milestones and persons responsible for particular parts, and, if have some critical issues or blockers can marked by "emoji labels" to take more attention or any kind of meaning we need as well linking to the problematic issue, but we will get back to this a little bit later, now let's talk about smaller, but most important pieces of our management machine 🤣.

#### Milestoning
The building blocks of each milestone is going a little bit down to the "project repository" level. This kind of separation cleaning up the core Projects picture from the details, and allows to put all these small parts of milestone exactly to the "project repository" they according to. In other words we have some kind of abstraction from this big milestone story and everything else except of particular issue (task/enhancement/feature/etc). How the developers should figure out the ordering and don't miss anything critical? The answer is going to be easy as hell with priorities, but not for us, because we can use tags and groups to create much more organised, decoupled and in the same time grouped parts. Now is a good time to remember about "emoji labels" mentioned earlier :)

#### Tagging, Grouping, Labeling
Okay, developers has some milestones on the top of ice peak and actually they should not care about them at all, the main assistants and flow controllers or more simply friends here is Tags, Groups and Labels, so now we are going to see how they can be helpful and make our life much easier. Let's start from Groups and Tags and see why they come together and how we can organise our product issues by example:

| Groups        | Tags                                    |
| ------------- | --------------------------------------- |
| platform      | mobile, web, desktop                    |    
| env           | test, dev, staging,  prod               |
| exp           | literal, UI, UX, transport              |
| improv        | enhancement, feature, optimization      |
| bug           | minor, critical, redunant, blocking     |
| inactive      | deprecated, wontfix, duplicate, blocked |
| pending       | inprogress, watchlist, nofeedback       |

In term of GitHub Labels it can be done like this:<br />
<img src="https://github.com/COVIDEV/howto-wiki/blob/master/TagsAndGroups.png" width="400">

As you can see above we can imagine and create any kind of group with corresponding tags which will help us to organize and divide all the issues as we want to. And the last piece called "emoji label" will be very useful for labeling different types of notes in our project boards. Better to see it in action:

| The Meaning      | Emoji                  |
| ---------------  |----------------------- |
| Urgent/Critical  | :red_circle:           |
| Warning/Question | :large_orange_diamond: |
| Request/Edition  | :large_blue_circle:    |
| Info/Announcement| :black_circle:         |
| Review/Test/Beta | :white_circle:         |

Now we can see nice and flexible organisation of issues without third-party systems and everything in one place.<br />
To be continued...