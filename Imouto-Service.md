# Installation
After copying a program to a necessary folder you need to configure some parsing settings. After first run, "settings.xml" file will appear in the program root folder.

It should looks like this:

    <?xml version="1.0" encoding="utf-8"?>  
    <SettingsM xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">  
        <SankakuLoadDelay>4761</SankakuLoadDelay>  
        <DanbooruLoadDelay>7200</DanbooruLoadDelay>  
    </SettingsM>

## Sankaku
If you want to parse Sankaku, you need to create a Sankaku account ([you can do it here](https://chan.sankakucomplex.com/user/signup)). Sankaku doesn't provide unauthorized access to critical pages, so it's necessary.
Also, Sankaku allows only ~340 request per 1600 seconds (source: experiments), so minimum recommended delay is 4761. 

After you create your account, you will need login and password hash.

You can get password hash in chrome, for example, by pressing on Sankaku CTRL+SHIFT+J, then "Resources" tab, on left panel: "Cookies" -> chan.sankakucomplex.com. Find the line with name "pass_hash" and copy it's value.

Now, you can fill settings file like this:

    <?xml version="1.0" encoding="utf-8"?>  
    <SettingsM xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">  
        <SankakuLogin>%YOUR_LOGIN%</SankakuLogin>
        <SankakuPassHash>%YOUR_PASS_HASH%</SankakuPassHash>
        <SankakuLoadDelay>4761</SankakuLoadDelay>
        <DanbooruLoadDelay>7200</DanbooruLoadDelay>  
    </SettingsM>

## Danbooru

Unlike the Sankaku, Danbooru can be used without account. But it only allows 500 request by 1 hour. It's fairly not enough for comfort work. So it's recommended to also [create Danbooru account here](https://danbooru.donmai.us/users/new). Information you need is login and ApiKey. ApiKey is presented in last line of your profile statistic.

With default account Danbooru allows 3000 requests per hour. It's more than enough. In delay field write ~1240.
If you have gold account, you can do 10000 requests per hour, so put in delay field ~360.

Now you can put it in settings file:

    <?xml version="1.0" encoding="utf-8"?>  
    <SettingsM xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">  
        <SankakuLogin>%YOUR_SANKAKU_LOGIN%</SankakuLogin>
        <SankakuPassHash>%YOUR_SANKAKU_PASS_HASH%</SankakuPassHash>
        <SankakuLoadDelay>4761</SankakuLoadDelay>
        <DanbooruLogin>%YOUR_DANBOORU_LOGIN%</DanbooruLogin>
        <DanbooruApiKey>%YOUR_DANBOORU_APIKEY</DanbooruApiKey>
        <DanbooruLoadDelay>1240</DanbooruLoadDelay>  
    </SettingsM>

New settings will be used after saving this file and restarting the ImoutoService program.

# Tray icon and menu
Imouto Service tray icon indicates, that program is currently running.

Tray menu

![Tray menu](https://dl.dropbox.com/s/36b2p450w1ysev2/2015-10-10_15-55-38.png)

+Pause parsing
As you can see for many booru sites you have limited numbers of allowed requests. If you browse this site and see some "Too many requests" errors, you can pause program parsing process by clicking this button and resume it later

+Force parsing queue update
If you think that there were some errors and recent images wasn't parsed well, you can press this button.

+Force history update
The ImoutoService update history every 30 minutes. You can run this process manually by clicking this button.

+Start integrity check
This button start the integrity check process. The process described bellow.

+Reset tags counts (not on screenshot)
Process of recalculation tags count in your collection.

# Functionality

## Integrity check
Integrity check provides information about filesystem state of collection. It check hash in file name, correctness of a file (based on hash) and also check if all files, that are stored in DB exist in filesystem.
All output information can be found in logs.

## Parsing tags and notes

Base function of Imouto Service is to parse image information from popular booru sites based on their md5 hash. Tags and other system information stored in db (/db folder). Imouto Service provide tags information to Imouto Navigator.

In order to add some images to system, you need first configure collections from Imouto Navigator.

## Logs

All actions in Imouto Service writes in log. You can freely delete old logs, if you don't need them.