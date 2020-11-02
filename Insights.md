When looking through all the parking datasets I came up with some questions to research.  

### Insights:
[How many parking spots, electric, disabled](https://github.com/NathanNeelis/frontend-data/wiki/Insights#how-many-normal-electric-and-disabled-parking-spots)  
[Train stations and parking spots](https://github.com/NathanNeelis/frontend-data/wiki/Insights#at-which-train-stations-are-there-parking-spots)  
[Looking through the data](https://github.com/NathanNeelis/frontend-data/wiki/Insights#looking-at-the-data)  
[ANWB & TomTom api data. Promosing!](https://github.com/NathanNeelis/frontend-data/wiki/Insights#finding-some-more-data)  

### How many normal, electric, and disabled parking spots?
Dataset: [Specifications parking area](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s)  
Thoughts: I would like to know where all parking areas are on a map and how many parking spots there are available. And from all these parking spots, how many are there with electric charging points? And maybe I can continue with mapping total disabled spots and extra-large spots.  

Datavis
<img width="1259" alt="Schermafbeelding 2020-10-23 om 09 59 05" src="https://user-images.githubusercontent.com/55492381/96972145-656c6b00-1516-11eb-8e45-5b39a0fb1ea7.png">

### At which train stations are there parking spots?
Dataset: Multiple. RDW: Geodata? And NS: Location train stations? I also noticed they have parking data available?  
I wasn't able yet to connect to the NS API  

Thoughts: Making a geographical map for parking places near train stations and maybe inform the reader about electric charge spots and the amount of disabled spots?  

<img width="1005" alt="Schermafbeelding 2020-10-26 om 17 57 44" src="https://user-images.githubusercontent.com/55492381/97203235-d5981c80-17b4-11eb-83b7-5b41a726e56d.png">

## Looking at the data
So I started with mapping some datasets in an excel sheet to find interesting insights. But when doing this someone came with an awesome PDF that listed all datasets and what's in them. So I printed the PDF and started marking down interesting datapoints.  

<img width="1470" alt="Schermafbeelding 2020-10-30 om 11 07 05" src="https://user-images.githubusercontent.com/55492381/97692474-19826e80-1aa0-11eb-9ca6-844df16f653d.png">

![IMG_2825](https://user-images.githubusercontent.com/55492381/97692852-96154d00-1aa0-11eb-8b6c-e144978a571c.JPG)


## Finding some more data
So when I was looking for more data I came along the website of the [ANWB](https://www.anwb.nl/verkeer/routeplanner?displayType=instructions).
I noticed that they have a lot of information about all kinds of parking areas and electric charging spots. After poking around and asking in my support group, I found out, at about the same time as Randy that the data comes from the [TomTom Api](https://developer.tomtom.com/on-street-parking/documentation). I have requested access to this API but haven't got a key yet. Fingers crossed to get access 🤞.

<img width="1072" alt="Schermafbeelding 2020-10-30 om 11 16 13" src="https://user-images.githubusercontent.com/55492381/97693356-57cc5d80-1aa1-11eb-975b-333df983a50a.png">
