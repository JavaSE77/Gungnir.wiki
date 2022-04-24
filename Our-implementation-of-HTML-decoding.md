Hypertext markup language [HTML](https://en.wikipedia.org/wiki/HTML) is the standard scripting language websites are designed using. HTML is then paired with Cascading style sheets [CSS](https://en.wikipedia.org/wiki/CSS) to design a website with custom layouts for different devices, such as mobile devices. HTML is a static language, meaning all pages are rendered exactly as designed, and therefore, do not have dynamic elements. To get around this limitation, we used a very similar implementation to that used in Django. We embedded placeholders in our HTML that will be replaced with dynamic elements whenever the page response is sent to the user. The placeholder implementation can be found in `HTMLfileReader.java`

> HTML files with the following placeholders will be replaced with the corresponding variable:
>
> * "%URL%" is replaced with the URL setting in the config
> * "%ANGLE%" is replaced with the angle setting in the user settings singleton
> * "%WEIGHT%" is replaced with the weight setting in the user settings singleton
> * "%NAME%" is replaced with the weight setting in the user settings singleton
> * "%ANGLETUTORIAL%" is replaced with the angle tutorial URL set in the config
> * "%NAMETUTORIAL%" is replaced with the name tutorial URL set in the config
> * "%WEIGHTTUTORIAL%" is replaced with the weight tutorial URL set in the config
> * "%INCLUDECSS%" includes the default CSS repository we have in the project. All externally linked CSS should be placed in the file `website/nicepage.css`
> * "%INCLUDEBACKGROUND%" embeds the base 64 background image. See base 64 documentation
> * "%INCLUDELOGO%"  embeds the base 64 logo image. See base 64 documentation
> * "%DISTANCE%"  is replaced with the distance from the last record in the CSV
> * "%SPEED%" is replaced with the speed from the last record in the CSV
> * "%ACCELERATION%" is replaced with the acceleration from the last record in the CSV
> * "%FORCE%" is replaced with the force from the last record in the CSV
> * See CSV related documentation