# Project Maintainability Status

**Rating:**
Maintainability Score: C (using A–F scale)

**Assessment Summary:**

Based on the experience while resolving the following issues in the project:
- [Issue 1: Accept empty input source mapping (mapping null)](https://github.com/brunofigalves/camunda/wiki/Issue-1:-Accept-empty-input-source-mapping-(mapping-null)-%2312961)
- [Issue 2: Search Process Definition does not filter by version tag (v1 API)](https://github.com/brunofigalves/camunda/wiki/Issue-2:-Search-Process-Definition-does-not-filter-by-version-tag-(v1-API)-%2330398)

We rate the maintainability of this project as C. The source code is modular and logically separated, but it has changed at a quite fast pace, with many issues being opened every day. There is also some lack of documentation to help new contributors understand the different abstraction levels of the project. This increases the time and effort required to fix the issues raised, especially for the new contributors, but there is strong community support. Below is a breakdown of the maintainability-related knowledge artifacts.


## 1. Source Code Quality

The project is structured in several modules, which is good since each module isolates different responsibilities. However, it is not clear the responsibilities of each model and how they interact between them. This fact created additional difficulties in understanding what is intended in some of the opened issues since it is not easy to figure out which parts are required to change, despite most of them being labeled with the module where changes might be required.

When comparing with similar frameworks like Flowable, the differences are clear, and we can see that the name of each Flowable module helps new contributors to get the overall picture of the project. So, let's take the DMN modules as an example. 

While in Flowable, the modules are well identified, and it is clear where the engine model, API, XML parser, or framework integrations (e.g., Spring) are, as we can see in the following figure.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0e0de548-7985-4ede-9f80-5ee5670d95a7" width="200"/>
</p>

In Camunda, the modules are not self-explanatory. For instance, the DMN modules are inside the Zeebe, and it looks like this module is only responsible for the workflow part, so that APIs to manage or search for process instances are apart from it, but it is not clear where.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2031aa1c-d69b-45fc-aeae-cf94bbcd53e5" width="200"/>
</p>

This forced us to perform some reverse engineering to understand some flows so that we could contribute to one of the issues raised.

Besides that, the quality process seems very accurate, with several tests covering the code. It is fair to say that for each contribution, most of the lines of code were adding new test scenarios. At the same time, it looks like the project has a very mature Continuous Integration (CI) pipeline based on GitHub Actions with all the checks running when a pull request (PR) is opened and blocking the merging until all checks are passing.

Some of these checks are important to keep the health of the source code, and since this is an open-source project with many contributors, it is important to ensure that some practices are enforced in terms of:
- Dependency Management
- Code Formatting
- Test Coverage
- Etc.

Therefore, it would be good to have more diagrams explaining the overall architecture of the project to understand the main responsibilities of each module and their dependencies. This would help the code quality of the contributors' PR by providing guidance on the naming conventions, testing practices, and other relevant aspects, especially since they may be working autonomously.

## 2. Documentation

To assess the documentation and its value in this project, it is better to start at its `README` file. In there, we can see a brief description of Camunda and its features. This file also lists and describes the various clusters and components included in this project. Each component contains a link to the project's documentation web page, containing detailed descriptions on how they are implemented.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c2e6f3b0-0c40-49bb-9b04-bfc95ac56e3c" width="600"/>
</p>

However, despite this thorough documentation, the project lacks some documentation on how all the components come together in the actual source code, which may cause developers, specially new contributors, some problems in understanding the project in its full scope.

On the other hand, one big advantage of this documentation is the `Contributions Guide`, which is a detailed document on how new contributors can add theirs contributions to the project, from running the program, to selecting an issue, opening pull requests and interacting with reviewers. This ensures that the contribution process occurs smoothly and consistently.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7e13ebe4-8986-4fca-a846-3033cef887f0" width="300"/>
</p>

Overall, this project contains extensive and detailed documentation, specially for contributions, but the volume of the project makes it difficult for new contributors to understand the program in all its components, regardless of documentation.

## 3. Community Support

The Camunda project benefits significantly from an active and supportive community, as evidenced by interactions on its public GitHub issues. This community engagement is a key factor in the project's maintainability.

Maintainers and core team members are notably responsive and actively participate in discussions. For instance, queries from potential contributors regarding issue status or requests for pull request reviews often receive timely feedback, sometimes within the same day or a couple of days. This level of engagement is encouraging, especially for newcomers. Product managers also contribute by highlighting the impact of contributions, further motivating community involvement.

The project makes clear efforts to welcome new contributors, for example, by labeling certain issues as "good first issues." Our own experience contributing to the project, even as part of an academic endeavor, was met with a constructive and receptive attitude from the team. The process of submitting, reviewing, and merging contributions appears well-managed.

GitHub issues serve as a transparent and effective platform for technical dialogue, progress tracking, and problem-solving. The Camunda team actively manages these discussions, ensuring issues are appropriately categorized and that fixes are integrated and, where necessary, backported.

In summary, the community, particularly the core team, fosters a responsive, collaborative, and supportive environment. This is invaluable for a large open-source project, aiding contributors in navigating its complexities and positively influencing its overall maintainability.