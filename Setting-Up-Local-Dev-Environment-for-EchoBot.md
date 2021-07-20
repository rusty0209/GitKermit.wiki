Welcome to the GitKermit wiki!

All steps are detailed [here](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-quickstart-create-bot?view=azure-bot-service-4.0&tabs=python%2Cvs)

1. Download the correct version of Python! I used [Python 3.8.3](https://www.python.org/downloads/release/python-383/)
2. Clone the GitKermit repo into your workspace
3. Within GitKermit/src/echo-bot, run the following commands: 
`pip install botbuilder-core`
`pip install asyncio`
`pip install aiohttp`
`pip install cookiecutter==1.7.0`
4. Download the [Bot Framework Emulator](https://github.com/microsoft/BotFramework-Emulator/blob/master/README.md). You can enable admin access to put the application directly into your Applications folder or simply drag and drop into your desktop. 
5. Change config.py to a different port number. If you get an error message similar to "port already in use", choose a different port number. 
6.  Run python3 app.py 
7. In the emulator app, add the link http://localhost:<port_number>/api/messages
