# Projects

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