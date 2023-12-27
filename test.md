An-Najah National University
Faculty of Engineering and Information Technology
Department of Computer Engineering
Advanced Software Engineering
Course Project – RESTful API – Fall 2023
Dr. Amjad AbuHassan
EcoTrack: Environmental Monitoring and Reporting Platform 
Done by :
Fatima AbuReesh
Housnia Mashaqi
Aya Jabali
In this project we developed a robust backend API for an Environmental
Monitoring and Reporting Platform. We use Node.js , Vs code , data base
SQL , Postman , Xampp , wiki and GitHub to do it .
These are the libraries we installed and used and running in port 3000 :
Main Features:
1.Data Collection
Users can submit environmental data from various sources, such as, manual
observations, or data uploads. Data can include temperature, humidity, water quality,
and more.And this code :

hsjkkjs
And the result in data base after running code :
2. User Profiles
Users can create and manage profiles to track their contributions and environmental
interests. They can also connect with others who share similar concerns or locations.
This screen is before add new user
Table of connections :
All tables in data base :
And this screen after add users:
3. Environmental Alerts
Set up an alerting system that notifies users about significant changes or concerning
trends in environmental data. Users can configure alert thresholds based on their
interests, if we add data in environmental_data table check if values > threshold it sent
Email :
The email :
Table user_Alert after :
4.Community Reporting:
Allow users to report environmental issues, such as pollution, deforestation, or
wildlife endangerment.
Report before :
Report after :
5.Sustainability Score
Develop a scoring system that assesses users' environmental contributions and sustainability
efforts based on the data they provide and the actions they take.
The result in users table :
6.Educational Resources
Offer educational resources, articles, and guides on environmental topics to raise awareness
and educate users on sustainable practices.
7. Open Data Access
Provide APIs for researchers, scientists, and organizations to access the aggregated
environmental data for research and analysis.
External API Integration:
1.Logging file feature (error log file):
is a file that contains a detailed record of events and errors that may occur
during the execution of an application or system. This file serves as a
diagnostic tool to identify and examine errors and issues that may arise during
program execution, monitoring and recording of errors effectively and
providing valuable information to enhance the quality of the program and
identify issues efficiently.
After that the app create a logfile.log :
if they are an error (as example in postman in body I sent Incomplete
information) and the result was :
If no errors the result was :
2. Adding files (photos) feature:
This feature, in short, creates a path for managing file uploads, saves the 
files that are uploaded to a server directory, and saves the file URLs in a 
database table called "photos." It offers suitable error handling for many 
situations, such as database failures and missing files.
3.Dress suggestion from weather condition feature:
these features can be combined to get a city's weather information and 
offer clothing recommendations depending on the temperature and 
weather description. Please be aware, though, that in order for the 
getWeatherData function to function as intended, you must define the 
apiKey variable and ensure that the Axios library is correctly imported 
and configured in your code.
The functions getWeatherData and suggestOutfit, which are defined in this 
code, can be used to obtain weather information for a certain city and 
recommend a suitable outfit based on the temperature and weather details.
3. Environmental data chart feature:
This code essentially fetches environmental data from a specified API 
endpoint, processes the data, and dynamically generates a line chart 
using the Chart.js library. The chart displays air quality, temperature, 
and humidity values over time. The chart is rendered within an HTML 
canvas element on the web page. The resulting web page provides a 
visual representation of the environmental data for analysis and 
interpretation.
Environmental data chart in database:
Environmental data chart in web page:
Environmental data chart in postman:
4.The calendar displays events with their titles and dates
feature:
This code creates a dynamic event calendar web page by fetching 
event data from a specified API endpoint, formatting the data, and 
rendering it using React Big Calendar. The calendar displays events 
with their titles and dates, allowing users to visualize and interact with 
scheduled activities. The use of React and Moment.js enhances the 
modularity and date formatting capabilities of the calendar 
component. The resulting web page serves as a user-friendly interface 
for managing and viewing events in a calendar format.
 It show events only dated more recently than today in the range:
No events in this range:
I have event in 23:
Button Day:
Button week:
***
> 
***
