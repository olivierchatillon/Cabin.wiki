Welcome to the Cabin Pricing wiki!
CREWZ organize all inclusive cruises aboard catamarans in the most beautiful islands .
# How it works :
When someone is interested in our cruises, he can either<br>
°book a private catamaran <br>
or<br>
°book a cabin if he is alone are in couple. <br>
We focus on single cabin booking here.
# DESIGN ELEMENTS
## FONT
TITLE :
Bebas neue (bold in capital letter) Download font here
Color #48b7dc
Capital letter
HEADING :
Bebas neue (bold in capital letter)
Color #626870
Capital letter
TEXT :
Tittilium (regular) Download font here
Color #323940
Lower case
SPECIAL TEXT
Tittilium
Color #f2b230
Lower case
**IMPORTANT : Design and development must be mobile first.**

# Integration
Where : https://crewz-catamaran.com/croisiere-a-la-cabine/<br>
<a href="https://ibb.co/mT3DsRg"><img src="https://i.ibb.co/Rbqvngd/Capture-d-e-cran-2020-11-03-a-13-21-37.png" alt="Capture-d-e-cran-2020-11-03-a-13-21-37" border="0"></a><br>
Ask for wordpress credential

## We connect third party software : https://www.sednasystem.io/our-services/sedna-api/<br>
This third party software is our booking system. It means when a client book, this software take care of the booking and payement.
We call it "Sedna"

##Client data collect and display<br>
Each time a client book online. We need to collect following information from Sedna third party software :
°First Name
°Birthday
°City and Country
We display these data (all participants) according to each week. Please see mock up below "Clients data display feature"

# Mock up
Cabin pricing front with skyscanner feature
![General mock up](<a href="https://ibb.co/9pFG8zW"><img src="https://i.ibb.co/BfXwzdB/Capture-d-e-cran-2020-11-05-a-13-22-25.png" alt="Capture-d-e-cran-2020-11-05-a-13-22-25" border="0"></a>)
***

When user clicks on drop-down listing : 
![Drop-down listing](<a href="https://imgbb.com/"><img src="https://i.ibb.co/nbyzPM5/Capture-d-e-cran-2020-11-05-a-10-52-56.png" alt="Capture-d-e-cran-2020-11-05-a-10-52-56" border="0"></a>)

## Sedna integration
Dates, number of nights, prices, availability are data collected from sedna.<br>
We will have completed these datas directly on Sedna.<br>
Sedna must be responsive to mobile<br>

## Data mock up Explanation
"790€" display the lowest price triggered from Sedna database.
"Vols AR depuis Paris" : We need to connect with "Skyscanner API"  to display this feature. Prices triggered from skyscanner API (according to selected departure and return dates)
"Nombre de passager par catamaran" : User select the number of persons. A cabin is for 2 persons. Number of cabin below increase if number of persons >2.
"Departure" date, "arrival" date, "nb of nights", "prices" are collected from Sedna
User should be able to have a great scrolling experience, especially on mobile. There will a lot of lines.
Price depends on the number of persons selected.

"RESERVER" Call To Action button : <br>
If no flights, then redirect to Sedna booking system for online payement
If flights are included, button redirects to a form where user can drop his phone number and adress email. Dates selected and price are sent with user data to hello@crewz.io<br> Ask me for a mock up<br>

"Découvrez ceux qui ont..." shows clients data who already paid for this week.
Data per persons are displayed just below the line.
