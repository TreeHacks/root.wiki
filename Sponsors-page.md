# Sponsor account creation
Only admins have access to this functionality. Go to the "Bulk create users" tab and enter a newline-delimited list of email addresses, then select "Sponsor" for the group. A CSV will be downloaded with the email addresses and temporary generated password for the sponsors, which you can send to them.

![image](https://user-images.githubusercontent.com/1689183/50576613-54071b80-0de3-11e9-8117-0fd3a1b2198b.png)

*Note:* By default, temporary passwords will expire in 7 days if they are not used. To change the expiration time, go to the Cognito console to change this.

# Sponsor login
Sponsors can log in at [http://sponsors.treehacks.com](http://sponsors.treehacks.com) (which redirects to https://apply.treehacks.com/#sponsor=true; for dev - http://sponsors-dev.treehacks.com):

![image](https://user-images.githubusercontent.com/1689183/50561809-49ae2a00-0cdc-11e9-8a04-209c910fc007.png)

(Technically they can also log in at the regular log in page at apply.treehacks.com, but using sponsors.treehacks.com makes the login page look nicer)

They will be asked to change their password when they log in for the first time.

They can view a list of admitted students who haven't opted out, and export resumes as a zip or a CSV file of the data. The data exported will be limited to what is shown on the page by the filters.

![image](https://user-images.githubusercontent.com/1689183/50576584-fbd01980-0de2-11e9-9ac6-1f5e91daf723.png)