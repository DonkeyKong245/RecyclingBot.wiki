In order to deploy .NET Core application in Heroku we have to use [Docker containerization](https://www.docker.com). [Heroku](https://www.heroku.com) doesn't support .NET applications.

# Prerequisits
In order to deploy the bot you will need:
* Heroku account ("Free" plan is enough) for cloud deployment;
* Docker account for containerization;
* Telegram bot API key in order to communicate with Telegram;
* Properly configured `appsettings.json` for your .NET project.

## Docker file  
For this project, we used automatically generated Dockerfile (Visual Studio '19) with some small changes. You can find it in [here](https://github.com/DonkeyKong245/RecyclingBot/blob/master/RecyclingBot/RecyclingBot/Dockerfile).

* `ENV ASPNETCORE_URLS=http://*:$PORT`  
You may notice that `ASPNETCORE_URLS` differs from default. That's because Heroku allows to listen only on a single port provided (for free account). We can peek the port via environment variable `PORT`.

* `CMD ["dotnet", "RecyclingBot.dll"]`  
Heroku may expect `CMD` command instead of default `ENTRYPOINT`. More over, you won't be able to get the source of the problem because all you see is `unexpected formation update response status: code=..` (which is not really helpful). This is just Heroku deployment specifics. The problem may occur if you use "simple" Heroku `push` method (heroku.yml).

## Telegram API key
You can create your own Telegram API key using [this](https://core.telegram.org/bots#6-botfather) manual.

## appsettings.json
You application settings file has to contain bot configuration:
`"RecyclingBot": {
    "Username": <your_bot_username>,
    "ApiToken": <your_api_token>,  
    "WebhookDomain": "https://recycling-bot.herokuapp.com",  
    "WebhookPath": <your_webhook_path>  
  }`  
You can read more [here](https://core.telegram.org/bots/webhooks) about Telegram webhook managment.

# Deployment
* Open command prompt in your project directory
* Run Docker
* Build an image using `docker build -f "<relative_path_to_your_dockerfile" -t "registry.heroku.com/<name_of_your_app>/web" .`
   * `-f "<relative_path_to_your_dockerfile"` specifies Dockerfile you want to use
   * `-t "registry.heroku.com/<name_of_your_app>/web"` specifies tag you want to use for the image. You will need to use this pattern in order to simplify deployment. If you won't tag your image like this then Docker will push the image in the next steps to Docker hub instead of Heroku server
   * `.` specifies folder you want to use as building root
   * More [here](https://docs.docker.com/engine/reference/commandline/build/)
* Login to Heroku using `heroku login`
* Login to Heroku container using `heroku container:login`
* Create Heroku application using `heroku create -a <name_of_your_app>`
* Login to Docker with your Heroku access token using `docker login --username=<heroku_email> --password=$(heroku auth:token) registry.heroku.com`
* Push your image using `docker push "registry.heroku.com/<name_of_your_app>/web"`
* Release your application using heroku `container:release web -a <name_of_your_app>`