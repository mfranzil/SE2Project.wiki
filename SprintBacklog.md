# Sprint Backlog

For more in-depth information about the work allocation and SCRUM process, visit the [Project Report](./ProjectReport).

## Sprint #1

**Sprint goal**: Implement sign-up and log-in functionality, develop Line Placing, Writing a Review and Reading a Review API

**Expected sprint duration**: 21/11/2019 - 24/11/2019

**Expected product backlog items**:

| ID   | Title            | Imp (1) | Est (2) |
| ---- | ---------------- | ------- | ------- |
| `01` | Login/Signup     | 100     | 70      |
| `02` | Line Placing     | 80      | 10      |
| `03` | Writing a Review | 70      | 40      |
| `04` | Reading a Review | 60      | 30      |

**Needed work**:

* Set up the project skeleton.
* Create GET and POST handlers for sign-up, log-in, and user retrieval (`01`), using hash-salt tecniques for authentication.
* Create GET and POST handlers for line placing (`02`).
* Create GET and POST handlers for review handling (`03`, `04`).
* Document and write tests for the features above.

### Results for Sprint #1

**Actual sprint duration**: *21/11/2019 - 04/12/2019*

**Completed product backlog items**:

| ID   | Title              | Imp (1) | Est (2) |
| ---- | ------------------ | ------- | ------- |
| `01` | Login/Signup       | 100     | 70      |
| `02` | Line Placing       | 80      | 10      |
| `03` | Writing a Review   | 70      | 40      |
| `04` | Reading a Review   | 60      | 30      |
| `05` | Lines near a point | 50      | 60      |

**Velocity**: 14700 *story points*

**Commentary**:

The sprint lasted more than expected due to a lack of experience and technical problems.

At the end of the sprint, we managed to successfully implement backlog items `01` to `04`. In addition, we also managed to deliver feature `05`. For these backlog items, we implemented the code part.

In addition to the backlog items, the Database layer was successfully implemented with all entities, Travis was set up along with Jest and some tests were made.

## Sprint #2

**Sprint goal**: Implement pictures in reviews, danger signalling, and user ranks.

**Expected sprint duration**: 05/12/2019 - 09/12/2019

**Expected product backlog items**:

| ID   | Title               | Imp (1) | Est (2) |
| ---- | ------------------- | ------- | ------- |
| `08` | Pictures in Reviews | 30      | 80      |
| `09` | Danger Signalling   | 40      | 10      |
| `10` | User Ranks          | 10      | 15      |

**Needed work**:

* Implement authentication check for all services.
* Update GET handler for review including pictures linked to that review, and create additional GET handlers for photos (`08`).
* Create a new DB table for dangerous places and create GET and POST handlers for it (`09`).
* Develop an algorithm for calculating user ranks (`10`).
* Document and write tests for the features above.

### Results for Sprint #2

**Actual sprint duration**: *05/12/2019 - 10/12/2019*

**Completed product backlog items**:

| ID   | Title               | Imp (1) | Est (2) |
| ---- | ------------------- | ------- | ------- |
| `08` | Pictures in Reviews | 30      | 80      |

**Velocity**: 2400 *story points*

**Commentary**:

At the end of the sprint, we managed to successfully implement backlog item `08`. Backlog item `10` was deferred to the following sprint.

We also realized that the estimation for backlog item `09` was too low. We implemented the code at the Database layer, but failed to complete it by the end of the sprint, and the API was therefore dropped.

The huge drop in velocity was attributed to the fact that we overestimated some stories in the first sprint and underestimated stories in the second sprint.

## Sprint #3

**Sprint goal**: Implement chats and user ranks.

**Expected sprint duration**: 11/12/2019 - 13/12/2019

**Expected product backlog items**:

| ID   | Title               | Imp (1) | Est (2) |
| ---- | ------------------- | ------- | ------- |
| `06` | In-App Chat (1-1)   | 10      | 100     |
| `07` | In-App Chat (group) | 15      | 120     |
| `10` | User Ranks          | 10      | 15      |

**Needed work**:

* Create additional GET handlers for photos (`08`).
* Develop an algorithm for calculating user ranks (`10`).
* Implement from scratch services and routes for chat APIs (`06`, `07`).
* Document and write tests for the features above.
* Refine and bug fix all the code in preparation for the deadline.
* Deploy API v1 to Heroku.

### Results for Sprint #3

**Actual sprint duration**: *as expected*

**Completed product backlog items**:

| ID   | Title               | Imp (1) | Est (2) |
| ---- | ------------------- | ------- | ------- |
| `06` | In-App Chat (1-1)   | 10      | 100     |
| `07` | In-App Chat (group) | 15      | 120     |
| `10` | User Ranks          | 10      | 15      |

**Velocity**: 2950 *story points*

**Commentary**:

We successfully implemented all backlog items and finished all the needed work, including completion the Photos API (`08`), adding a method for retrieving a particular photo using GET.

We also focues on fixing major bugs throughout the code, refactoring error handling and perfecting Swagger documentation. At the end, we managed to set up Heroku and deploy API version 1 to it.

## Final results

Please see the [Project Report](./ProjectReport) page for information.

## Appendix: table notation

(1): Importance (out of 100)
(2): Estimation of Cost
