### Livechat widget

Wireframes for Character limit
![character limit](https://user-images.githubusercontent.com/47213420/88195594-d6715d80-cc5d-11ea-9ecc-16185be91972.png)

Alternatives for options as suggested by ona.
![options alternative](https://user-images.githubusercontent.com/47213420/88195559-cf4a4f80-cc5d-11ea-8b3b-2a92cd156189.png)

Disabled text field UI
![Livechat- Quick reply](https://user-images.githubusercontent.com/47213420/88195602-d8d3b780-cc5d-11ea-8ff1-e2e5fb3c69a3.png)

Change deptt UI
![Livechat- Change department](https://user-images.githubusercontent.com/47213420/88196420-cc039380-cc5e-11ea-959b-0c7191f773f3.png)



### RC PWA Chatroom
Analyzing all the collected data including TCTSY survey, found out that many people were facing trouble locating threads and discussions. So I've mainly tried to solve that problem.

![](https://user-images.githubusercontent.com/47213420/88542493-240e1180-d034-11ea-8720-f6415b6e9fd8.png)

## Exploration with chat bubbles 
Here's the view of the chatroom with chat bubbles. However, it Won't recommend using chat bubbles here because as the survey suggests, most of our users use RC for professional purposes. The information circulated via RC rooms will be more of like long notices or announcements. The interface with the chat bubbles definitely looks cool and better than that without them but using them in such a case may cause more clutter. Chat bubbles can be avoided here to give more breathing space to the text and it will also avoid infinite scrolls in case of long messages. This argument is backed by the fact that other chatting platforms like slack and discord don't use chat bubbles. Telegram is not a good example to compare to at this point because our user base is entirely different from that of telegram. Telegram is more inclined towards being a friendly chatting platform that RC is not ( As I've already compared our user base in the competitor analysis issue #306 ). However, I can try making a more detailed list of pros and cons of chat bubbles vs no chat bubbles if you like but for now, I'd suggest we should go with the no chat bubbles interface.

![](https://user-images.githubusercontent.com/47213420/88865345-431fc580-d225-11ea-9475-925ea480e083.png)

## Discussions in the chatroom 
As far as I understand it is a good feature because as Flora's survey results suggest, that people stop using RC because they face difficulty finding the topics that concern them. Threads are a great way to keep the discussions related to one topic in the same place but they don't provide options like replying to a particular message, react on it, or create another thread inside that thread. For example, We may consider a channel dedicated to RC GSoC discussions. GSoC has a lot of ongoing projects, and we can create separate discussions under the GSoC channel covering all the projects that are going on. It helps in keeping similar information in one place. So basically IMO, a discussion is like a subchannel under a parent channel. Much similar to the relation of the project boards and issues in Github.

Please find the detailed discussions in the issue [#361](https://github.com/WideChat/Rocket.Chat/issues/361): 
[Fastrack] propose a few obvious changes to the composer and chatroom view

## Placement for the items of the three-dot menu
![](https://user-images.githubusercontent.com/47213420/88932132-4f466a00-d29b-11ea-8c05-b4cf27c85f53.png)

![](https://user-images.githubusercontent.com/47213420/88865345-431fc580-d225-11ea-9475-925ea480e083.png)