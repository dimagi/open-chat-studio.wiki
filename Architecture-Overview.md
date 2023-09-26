# A high level overview of the Architecture

![image](https://github.com/dimagi/open-chat-studio/assets/64970009/4818fd0f-ea1f-454e-ad1b-fb217eb55a18)

### Ad hoc bot messages
These are messages that originates from
- Reminders
- No activity pings

There is a [periodic celery task](https://github.com/dimagi/open-chat-studio/blob/ff1c1a7bb09ca83031ddc0da69a2e02fc3ec3d71/gpt_playground/celery.py#L21-L28) that checks for pending messages that need to be sent to the user. When a message is triggered, it is typically sent to the Channel by means of a call to a client library. For the `Web` channel though, things work a bit differently. The UI polls the backend for new messages using a `since` parameter. This is then used to return all messages that were created after the `since` parameter, so "sending" an AI message to the UI is done by simply adding a new record in the message history of type `AI`.