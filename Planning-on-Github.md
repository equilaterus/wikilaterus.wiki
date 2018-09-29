# Overview

Planning on Github is strange at first sight: names and artifacts seems to be confusing. In this page we will explain the structure that we follow on **equilaterus** to do effective planning on Github.

## Conventions

* **Issues**: According to their *label*, an *issue* can represent:  
  * **Bug label**: An error to be fixed.  
  * **No label**: Any kind of task.
  * **Epic label**: A milestone. You need to create it on the **issues tab** as it isn't a default Github label.

* **Milestones**:  A milestone is a collection of **issues**, they represent a feature or set of bugs that, being finished will generate, value for the final product. *Each Milestone must have a issue with it name, it require to being labeled as an Epic and it description will contain a link to the Milestone url*, this allows managing milestones on the kanban board (you cannot include a Milestone directly on the kanban so it need to be an issue representing it).

* **Projects**: Contains a collections of issues that team will be working on during a product iteration. If an issue represents an **Epic** it is not necessary to add all issues inside the Epic into the project as long as you can use the link in the description of the Milestone.

## Screenshots

### Projects

![A project](https://equilaterus.github.io/assets/img/planning/projects.PNG)

> A Project that contains simple dev tasks and milestones

## Issues (backlog)

![Backlog](https://equilaterus.github.io/assets/img/planning/backlog.PNG)

> This view contains all issues. You will see some of them with the **Epic Label**, do not confuse them with the Milestones, they're just the representation to be used on the *Project Boards*.

### Milestones 

![Milestones](https://equilaterus.github.io/assets/img/planning/milestones.PNG)

> You can found the current **Milestones** inside *Issues tab -> Milestones*. If you open one of them you will see all *issues* that are part of aMilestone.

### Inside an issue representing a Milestone

![Inside an issue representing a Milestone](https://equilaterus.github.io/assets/img/planning/milestone-inside.PNG)

> On the backlog, if you open an issue with the *Epic label* you will see something like this.

 