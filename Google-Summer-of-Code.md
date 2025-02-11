Spend your summer doing something exciting and valuable for the open-source community, and join Google Summer of Code. Read more about how the program works on [this page](https://summerofcode.withgoogle.com/).

## Announcements

Please subscribe [this discussion](https://github.com/dimagi/open-chat-studio/discussions/1174) and check it regularly for important announcements. 

## Prerequisite task

We require one pull request sent to our Open Chat Studio repository from each potential GSoC contributor before accepting participation for GSoC. We would like to see if you know how to code, use git and GitHub, and your coding style. To fulfill this requirement, please:

1. Visit the [Open Chat Studio Good First Issues board](https://github.com/orgs/dimagi/projects/3/views/1?filterQuery=label%3A%22good+first+issue%22).
2. Select one of the unassigned tickets and comment on it with `.take`.
3. Discuss the solution with the Open Chat Studio developers.
4. Implement it according to the [OCS contribution guide](https://github.com/dimagi/open-chat-studio/blob/master/CONTRIBUTING.md).
5. If you encounter any issues reach out on the discussion forum.
5. Create a new pull request with your work.
6. Wait for the review and eventual merge.

Please note the above task is mandatory. However, we reserve the right to review and merge only the selected PRs. Not merging or closing your PR doesn't change your chances of being accepted for GSoC.

## Application Template

Your application should consist of the following parts:
1. About you
    1. Your full name
    2. Your university/current enrollment
    3. The timezone you live in
    4. Short bio
    5. Your experience in programming (especially Python & Django)
2. About the project
    1. What is your choice?
    2. Why did you choose this specific idea?
    3. How much time do you plan to invest in the project? 
    4. Provide an abstract of the solution
    5. Provide a detailed timeline of how you want to implement the project (include the main points you want to cover and dates)
3. General questions
    1. How do you know Open Chat Studio?
    2. What do you know about Open Chat Studio? 
    3. Have you already contributed to the Open Chat Studio project? (please include links)
    4. How could you apply it to your professional development?
    5. Describe any other career development plan you have for the summer in addition to GSoC.
    6. Why should we pick you?
4. Tasks
    1. Link to your pull request (for the prerequisite task – the top part of this document), even if it is already merged or closed

Proposal examples can be found [here](https://google.github.io/gsocguides/student/proposal-example-1) and [here](https://google.github.io/gsocguides/student/proposal-example-2). Please get in touch with us early to discuss your application with the mentor.

# Projects for 2025

Here’s a project description tailored for Google Summer of Code:

---

## Enhancing Attachment Support and Configuration in Open Chat Studio

Open Chat Studio is a platform for building conversational AI applications. This project focuses on enhancing the flexibility and functionality of the platform by enabling broader support for attachments and improving bot settings for managing uploads. Key features to be developed include:

1. **Support for Receiving Attachments Across Channels**: Currently, attachments can only be received when assistants are in use. This enhancement will allow attachments (images, documents, etc.) to be received from various web and other communication channels, broadening the scope of interaction between users and the bot.

2. **Expanded Bot Settings for Upload Control**: A new, more generic settings interface will be introduced to allow bots to control the types of attachments they can receive. This will include options to enable or restrict certain file types, such as images and documents, making it easier for developers to manage uploads according to their use case.

3. **LLM Runnable Update for Attachment Support**: The LLM (Large Language Model) runnable will be updated to support attachments. This update will allow the system to process and utilize attachments in interactions, enhancing the ability of the AI to respond to users based on the content of the received attachments.

4. **Audio Output Configuration for LLM**: The platform will be enhanced to include support for configuring audio output in LLMs. This will allow developers to customize how the bot responds with audio, opening up new possibilities for audio-driven interactions.

**Expected Outcomes**:

- Improved interaction capabilities across multiple channels.
- More control over attachment handling and configuration for developers.
- Enhanced user experience by allowing the bot to handle different types of media and output formats.
- A more flexible Open Chat Studio that caters to diverse use cases, from customer support to creative content generation.

Issue: https://github.com/dimagi/open-chat-studio/issues/1137

---

## AI Help Integration for Open Chat Studio

This project aims to integrate AI-powered help functionality into the Open Chat Studio (OCS) platform for web users. The goal is to provide users with intelligent, context-sensitive assistance that enhances their experience, whether they need help writing code, troubleshooting issues, or navigating the platform’s documentation.

The project will involve the following key areas:

1. **Global AI Provider Integration**: A key component of the project is the integration of a global AI provider that will serve as the primary help resource for users across the platform. This will be separate from the per-team LLM (Large Language Model) providers currently used in OCS. An alternative approach to consider is providing an admin view, allowing team-specific AI providers to be selected.

2. **Help Bot Framework**: A basic framework will be developed to make it easy to implement and use a "help bot" within the product. This framework will ensure that the help bot is integrated seamlessly across the platform and can provide context-aware assistance.

3. **UI Toolkit for Help Bot Exposure**: To expose the help bot functionality on the platform’s user interface, a UI toolkit will be developed. This toolkit may consider using existing solutions like the [[Open Chat Studio Widget](https://www.npmjs.com/package/open-chat-studio-widget)](https://www.npmjs.com/package/open-chat-studio-widget) to provide a general-purpose, easily deployable bot interface.

**Use Cases**:

- **Code Assistance**: The help bot will assist users in writing code for specific languages such as Python and Node.js, offering examples and debugging help.
- **Node-Specific Help in Pipelines**: The bot will provide context-specific help for users working with Node in pipelines, offering insights into common tasks and best practices.
- **General Help with Documentation**: The help bot will provide answers to general questions by referencing the platform’s documentation, making it easier for users to find the information they need.

**Expected Outcomes**:

- A seamless AI-powered help bot integrated into the OCS platform.
- Flexible AI provider management with options for global and team-specific configurations.
- Improved user experience with an easy-to-use interface for accessing help on demand.
- Enhanced platform utility, offering help with coding, troubleshooting, and documentation navigation.

Issue: https://github.com/dimagi/open-chat-studio/issues/1135

---

## Contribution guidelines

Contribution guidelines can be found [here](https://github.com/diamgi/open-chat-studio/blob/master/CONTRIBUTING.md).

## Contact us

1. Open Open Chat Studio [discussions tab](https://github.com/dimagi/open-chat-studio/discussions)
2. Start [a new discussion](https://github.com/dimagi/open-chat-studio/discussions) by pushing the green button (if you cannot see the button, it means you're not logged in)
3. Ask your question (please be aware everything you post there is publicly available)

Please get in touch with us early to discuss your application with the mentor. Mentors will do their best to reply to all contributors.