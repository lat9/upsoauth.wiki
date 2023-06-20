Navigate to https://developer.ups.com/ and sign in with your UPS account credentials; if you don't yet have an account, create one.  From that page, click on the **Create an Application** button.
![image](https://github.com/lat9/upsoauth/assets/2685585/3b3e8db9-22ba-4b1c-a252-1073218fee08)

Click the Add Apps link 
![image](https://github.com/lat9/upsoauth/assets/2685585/6100f935-500f-4cb4-b745-116411026513)

From the top dropdown, choose _I want to integrate UPS technology into my business_ and from the bottom dropdown, associate an existing account or create a new one
![image](https://github.com/lat9/upsoauth/assets/2685585/984b163b-527d-4c8f-aa57-eaf9ae38f962)

Fill out the "Who should we contact form" that's displayed next, paying attention to the email address shown at the top of that page.  That will be the email address that UPS uses to (er) contact you:
![image](https://github.com/lat9/upsoauth/assets/2685585/d12f215f-a20d-4455-b119-ebf884004bdb)

From the next page, give your App a name and choose the Products associated with the App.  **O Auth** will be chosen automatically; you'll need to tick the boxes next to **Rating** and **Time in Transit** products.  Note, too, that the Callback URL isn't needed, so it can be left blank.
![image](https://github.com/lat9/upsoauth/assets/2685585/2cb8c192-4de0-40fc-ab42-c81a4f23937c)

You'll see a confirmation page next that contains your _Client ID_ and _Client Secret_ (just click on the eyeball icon to view).  These two values are required to enable the `upsoauth` shipping module.
![image](https://github.com/lat9/upsoauth/assets/2685585/80296ac4-97aa-4d12-88bd-4913aa5ebf6c)

Note, too, that you can always login to your Developer account and return to your [My Apps](https://developer.ups.com/apps?loc=en_US) page to view this information at a later time.


