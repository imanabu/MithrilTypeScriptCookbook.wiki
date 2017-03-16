Starting a log time ago working in ASP.NET and also more recently in Play Framework, there are some aspects of why I feel that the "server side" stuff should be considered as an important mix in your architecture.

## Your Server is Plugged into the Wall

Anytime you do a long computation, it will have to consume power and by doing all that in the mobile device
you are essentially eating the battery life. If you do too much of that, soon your customer base will begin to remove your app. 

Fortunately, your server is plugged into, and most likely, into a redundant array of power supplies and you can also
use many CPUs at once. 

For this reason, you should think a bit seriously about making a full Single Page App (SPA) and make it do everything on mobile. 

## A Large Script Set Costs Users

A huge script set costs users connection charges. Bare in mind, especially that people who have to roam internationally will be heavily penalized by kilobytes transacted. So that's another reason for keeping the mobile side lean.

## How Much Scripts Do You Really Need

Another issue with a big SPAs is that it may load a lot of scripts a lot of which is not needed for its core functions. For example, a user profile or 
configuration page may be used only a fraction of the percentage of the entire life-time of the app. 

So why not segment your app so that your main part is an SPA with much less amount of JavaScript and when the user wants to change their user profile or whatever once in a blue moon, just load and start another mini SPA just for that purpose or for that matter, even delegate that to a few Submit web pages.

With a very lightweight framework like Mithril, you could just create a bunch of those mini SPAs, they will load fast, launch fast and can quickly change contexts.

