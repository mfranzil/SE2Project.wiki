# Project Report

The following is a report detailing the SCRUM process used, the decisions made and the work implemented for the Software Engineering 2 exam project.

This report was written by the "**NonSonoPrompt**" group, consisting of Matteo Franzil, Simone Nascivera, Daniele Parmeggiani, Stefano Facchini, and Paolo Baiguera.

## Introduction

The goal of the project was to capture user requirements for a system, develop and deploy it using SCRUM with a VCS.

We chose to divide the group roles as following:

* **Product owner** - Simone Nascivera
* **Scrum master** - Matteo Franzil
* **Developing team** - Daniele Parmeggiani, Stefano Facchini, Paolo Baiguera

All five of us fully participated in the development process and we kept these roles only for the SCRUM meetings.

## The system

After some research, the product owner found a potential customer, whose idea was to create a system to permit storage, creation and research of [slacklines](https://en.wikipedia.org/wiki/Slacklining) for easy access from users. This system could be further expanded into a full-fledged platform with user authentication, line reviews, and more.

At the first meeting, the product owner discussed the customer's requests with the team. We assigned importance and required time to each request with planning poker, prioritizing line placement and line review features as they were considered the core part of the system by the customer.

In the end, we settled on 10 user stories, which are available in the [Product Backlog](./ProductBacklog).

### Final API list

The following is a summary of the implemented features for <quick reference. Please refer to the Product Backlog for information about the user story IDs.

| API          | Method                         | User Story ID    | Description                                                                                      |
| ------------ | ------------------------------ | ---------------- | ------------------------------------------------------------------------------------------------ |
| signup       | POST                           | `01`             | Creates a new user.                                                                              |
| login        | POST                           | `01`             | Authenticates as a user.                                                                         |
| users        | GET                            | `01`, `10`       | Returns the user list.                                                                           |
| chats        | POST                           | `06`, `07`       | Creates a new chat.                                                                              |
| chats/{id}   | PATCH<br>DELETE<br>POST<br>GET | `06`, `07`       | Joins a chat.<br>Leaves a chat.<br>Sends a message to a chat.<br>Retrieves messages from a chat. |
| lines        | GET<br>POST                    | `02`             | Retrieves all the lines.<br>Creates a new line.                                                  |
| lines/{id}   | GET                            | `02`             | Retrieves a line by ID.                                                                          |
| reviews      | GET<br>POST                    | `03`, `04`, `08` | Retrieves all the reviews.<br>Creates a new review.                                              |
| reviews/{id} | GET                            | `03`, `04`, `08` | Retrieves a review by ID.                                                                        |
| retrieve     | GET                            | `05`             | Retrieves all lines near a point.                                                                |
| photo        | GET<br>POST                    | `08`             | Retrieves all photos.<br>Creates a new photo.                                                    |

## The SCRUM process

We divided our work into three different SCRUM sprints, whose descriptions can be found in detail in the [Sprint Backlog](./SprintBacklog).

We decided not to release a new version after each sprint, but to release `v1` after the third sprint as the first and the second sprints resulted in software that was deemed not polished enough for release and had breaking bugs that seriously affected performance and usability.

### Work allocation

We did three sprint planning meetings: one at the beginning of the first sprint, one between the first and the second sprint, and one between the second and the third sprints. In these meetings, we discussed what we managed to do in the sprint and we immediately planned the following one.

User stories in each sprint were chosen in order of their importance. We greatly overestimated story points in the first sprint and as such the velocity was skewed immensely. We reconsidered points for the following user stories, and coupled with a shorter sprint duration resulted in a lower velocity overall.

In the first sprint, work was mainly focused on creating the database, creating Data Access Objects for the tables, and implementing APIs for line placement, retrieval, and review submission. In the second sprint, work was focused on refining code quality from the previous print (including Travis integration and the writing of a few tests), implement photo uploads and user ranking (which was ultimately delayed to the next sprint). In the final sprint, we focused on Heroku deployment and on a final cleanup.

Due to issues explained in the following paragraph, daily scrum meetings were almost impossible to be  everyday and we resorted to using instant messagging platforms such as Telegram for resolving issues and discussing the work to be done.

### Issues

During the three sprints, we encountered several problems that affected both our efficiency and our work allocation, and finally impacted on the output of three sprints.

All of the five members of the team had no previous experience in JavaScript and NodeJS programming, apart from a little with JavaScript client-side, used in previous web programming projects. The issue was resolved, albeit slowly and with breaking bugs appearing in the code (mainly due to some JavaScript language features), and at the end it impacted on our efficiency and delayed the end of the first two sprints.

The main issue, however, were other impending deadlines and distance, which ultimately affected our ability to meet up and organize daily scrum meetings. Three of us worked part-time, all of us lived in five different and distant locations, and we all had additional university projects that ended up overlapping. This further delayed sprints and ultimately was the cause for the dropping of backlog item `09`.

Finally, at the end of the final sprint, a misunderstanding occurred and some changes did not make it into the third sprint and therefore into the deadline. These changes can be found in the [changes-under-consideration](https://github.com/mfranzil/SE2Project/tree/changes-under-consideration) branch.

### Conclusion

At the end, nine (9) out of ten (10) items from the Product Backlog were implemented. The documentation was completed using the OpenAPI standard on SwaggerHub, and the application was successfully deployed on Heroku. Including changes from the *changes-under-consideration* branch, all features work as expected in a local environment, while due to DB limitations from ElephantSQL and timeout limitations from Heroku, some requests to `/review` apparently time out; we unfortunately had not enough time to investigate this issue.
