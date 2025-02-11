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