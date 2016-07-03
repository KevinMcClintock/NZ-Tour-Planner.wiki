Welcome to the NZ-Tour-Planner wiki!


# Description of Android Application.
					
![](http://i.imgur.com/192kkHO.png)  
After the loading of the splash screen the user is presented with the option to search locations throughout New Zealand where they would like to plan their trip. The user can filter the locations down to regions and districts. This screenshot was taken quite early in development and the “Type of Accommodation” was later changed to filter not only Accommodation but also care hire, local attractions etc. The search options were auto suggestive, so they guessed what the user was trying to type and would full in the rest of the text. Once the user hit the search button the strings are passed into the call that’s made to the SOAP web service. All of this is happening in a background thread.

![](http://i.imgur.com/5nDDJiD.png)

After the call is made the data is populated into a staggered grid view that keeps the original side of the thumbnail. Here the images are loaded in sections rather than all at the same time to keep load times to a minimum.

![](http://i.imgur.com/dqSYrK4.png)

Once the user clicks on the Hotel/Activity they want they get a detailed description of the place. Note that since this in this screenshot was from an earlier build it’s missing the option to book a reservation with the clients. The images a presented on a horizontal image scroller. Using the location geographic codes from the webservice I can populate them into a call to the googlemaps app and see the location of any Hotel/Activity. Pressing the “Call Us Now” will ring the business, sending an Email will open your email app and give you the option to either use a generic template or full in the text manually. The other 3 others don’t really need explaining and they are just URL’s

![](http://i.imgur.com/5LcN8zl.png)

Other options included in the Application are the “About page” which has a description of the company and an option to send them feedback. The “Get Listed” option I will talk about below. And “Terms of Use” just a standard Terms and condition page with a wall of text.

![](http://i.imgur.com/ifIz03d.png)

Because the webservice didn’t belong to the company if a business wanted to be added to the app a “Get Listed” option was added. The business would full in the mandatory fields and hit register. This would send a notification to NZ tourplanner and from there they could talk with the webservice hosts about getting this business added.










 



 
 
 






