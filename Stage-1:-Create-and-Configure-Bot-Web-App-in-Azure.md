## Stage 1: Create and Configure Bot Web App in Azure

**Create Azure Bot Web App**
- Bot Web App was created using the Microsoft [article](https://docs.microsoft.com/en-gb/azure/bot-service/abs-quickstart?view=azure-bot-service-4.0). 'Echo Bot' Bot Template was used.
- Connect the Bot to Direct Line Speech (DLS) channel using the Microsoft [article](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-channel-connect-directlinespeech?view=azure-bot-service-4.0).
- Ignore the last step of downloading the code from Azure portal.
- Microsoft GitHub [source template](https://github.com/microsoft/BotBuilder-Samples/tree/master/experimental/directline-speech/csharp_dotnetcore/02.echo-bot)    was used which    covers basic Direct Link Speech (DLS)    configurations.
- There are many bot templates to choose from. For a good comparison, review the    [link](https://marketplace.visualstudio.com/items?itemName=BotBuilder.botbuilderv4)    and choose the template that suits the requirements and make    necessary configurations needed for DLS in the code.
- Dialogs based bot template such as Core Bot is a preferred choice for production scenarios. [Template Source code with    DLS](https://github.com/microsoft/BotBuilder-Samples/tree/master/experimental/directline-speech/csharp_dotnetcore/13.core-bot).