### Cleaning data
My goal is to clean data to useful arrays of data.  
At the start, I used the survey data from the datavis course.   
Further in my progress, I start cleaning data from the RDW API's.  

### Content
[Survey data column: Aantal glazen water per dag](https://github.com/NathanNeelis/frontend-data/wiki/cleaning#survey-data-column-aantal-glazen-water-per-dag)  
[Survey data column: Kleur ogen](https://github.com/NathanNeelis/frontend-data/wiki/cleaning#survey-data-column-oog-kleur)  
[RDW data: ...]()  
_Cleaning RDW data or other data from API's will be added later on_

## Survey data column: Aantal glazen water per dag
Because my coding skills are still a bit rusty, I started off with an easy data column to clean.  
The data in this column are the amount of glasses water the participant drinks each day.  

#### Original column information
* 93 datapoints 
* string data

#### To do list
* remove all empty keys
* convert strings to number / integer data.

#### Remove all empty keys
In order to use the data, I want to remove all empty keys in the array.  
The code below is how:  
```javascript
function removeEmptySlots(arr) {
    let cleanData = arr.filter(keys => keys != "");
    return cleanData;
}
```

#### Convert strings to integers
To use this data I can imagine one would prefer the data in numbers (integers) instead of strings.  
In the code below I convert the string to integers by using the following code:
````javascript
function stringToNumbers(arr) {
    let newCleanData = arr.map(x => +x);
    return newCleanData;
}
````
Resource: https://stackoverflow.com/questions/15677869/how-to-convert-a-string-of-numbers-to-an-array-of-numbers

#### New clean column information
* 92 datapoints 
* numbers


## Survey data column: Oog kleur
To challenge myself a bit further I choose to clean the eye color data column.  
I want all eye colors to be a HEX color code.  

#### Original column information
* 93 datapoints 
* string data
* Most of the data is a Hex color code (#d2691e)

#### To do list
* Convert all input to lowercase
* Convert all color names to hex color codes
* Remove all spaces in-between strings
* Check if there is a hashtag in front of the code

#### Convert all input to lowercase
Before I can start converting all color names to hex color codes, I want all color names to have lowercases.  
Below here is the code I wrote to convert all array data to lowercases:  
````javascript
function toLowerCase(arr) {
    let newCleanData = arr.map(x => x.toLowerCase());
    return newCleanData;
}
````

#### Convert all color names to hex color codes
To have a uniform array of hex color codes I have to convert all color names to color codes.  
I checked on a website (see resources) which color name pares with which hex color code.  
After that I converted the names by using the .replace() method shown in the code below:    
Not all of these color names are present in the original data, but for future data, I took all of the main colors to convert.  
````javascript
function replaceColorNamesToHexcolors(arr) {
    var cleanData = arr.map(
        x => {
            return x
                .replace(/blauw/, '#0000FF')
                .replace(/blue/, '#0000FF')
                .replace(/groen/, '#008000')
                .replace(/green/, '#008000')
                .replace(/bruin/, '#A52A2A')
                .replace(/brown/, '#A52A2A')
                .replace(/rood/, '#FF0000')
                .replace(/red/, '#FF0000')
                .replace(/roze/, '#FFC0CB')
                .replace(/pink/, '#FFC0CB')
                .replace(/oranje/, '#FFA500')
                .replace(/orange/, '#FFA500')
                .replace(/geel/, '#FFFF00')
                .replace(/yellow/, '#FFFF00')
                .replace(/paars/, '#800080')
                .replace(/purple/, '#800080')
                .replace(/grijs/, '#808080')
                .replace(/gray/, '#808080')
                .replace(/wit/, '#FFFFFF')
                .replace(/white/, '#FFFFFF');
        });
    return cleanData; // Array with colornames converted to hex colors.
}
````

Resource: https://stackoverflow.com/questions/953311/replace-string-in-javascript-array  
Resource: https://stackoverflow.com/questions/7990879/how-to-combine-str-replace-expressions-in-javascript  
Resource: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace  
Resource: Color data https://htmlcolorcodes.com/color-names/  

#### Remove all spaces in strings
There were some data points that had a space between the # and the color code.  
To make these data entries to valid color codes I have to remove the spaces.
````javascript
function removeSpaces(arr) {
    let cleanData = arr.map(keys => keys.replace(/ /, ''));
    return cleanData; 
}
````

#### Check if there is a hashtag in front of the code
There are a few data entries that just have the color code without the hashtag.  
To make sure these are valid color codes I have to add a hashtag in front of the code.  
I got a bit stuck here, because I wanted to do this with (indexOf()), but concluded that this wasn't going to work.  
I took a sneak peek at the code of my support group member 'Marco' and found out he was using the charAt() method, this was my break through.  
````javascript
function hexCheck(arr) { // Check if arrayItems start with #
    let cleanData = arr;
    for (result in cleanData) {
        if (arr[result].charAt(0) !== '#') { // If the first char is nog a # 
            cleanData[result] = '#' + cleanData[result] // add the # infront of the string
        }
    }
    return cleanData // return array with added #
}
````
Resource: https://github.com/marcoFijan/functional-programming/blob/bfa470db102b7c095bc4bf9d1bccae51cfcb6129/index.js#L58-L70  

#### New data information
So after all my data cleaning I still have 93 entry points. But there are still 2 data points not valid.  
One is a combination of color code and color name.  
The other is an RGB entry point.  
At this point, the course advances toward the RDW datasets, and for now I decided to move on. 

## Cleaning NS API dataset

## Cleaning NPR dataset
Opening the NPR dataset, it contains around 8000 entries of the following objects:  
```javascript
  "ParkingFacilities": [
    {
      "name": "P+R Station Appingedam (Appingedam)",
      "identifier": "fc749565-1fe9-42f0-920a-3b4e718d62f9",
      "staticDataUrl": "https://npropendata.rdw.nl//parkingdata/v2/static/fc749565-1fe9-42f0-920a-3b4e718d62f9",
      "limitedAccess": false,
      "staticDataLastUpdated": 1601717435
    },
```
As my concept involves P+R data, I can easily filter on the name to get a new array of P+R parking facilities.  
I noticed when trying to filter that I got an error because there are one or more objects without a name key in the object.  
I removed these objects by using the following code:  
This is not best practice, and later on, I change missing data to 'UNKOWN'.  
```javascript
function removeNoName(allData) {
    let newArray = allData.filter(obj => Object.keys(obj).includes("name"));
    return newArray
}
Resource: https://stackoverflow.com/questions/51367551/how-to-remove-object-from-array-if-property-in-object-do-not-exist
```

Now I can filter for P+R parking areas by using the following code:  
```javascript
function filterPrParking(allData) {
    let substring = 'P+R';
    let prParkingArray = [];
    for (let i = 0; i < allData.length; i++) {
        if (allData[i].name.indexOf(substring) !== -1) {
            prParkingArray.push(allData[i])
        }
    }
    return prParkingArray;
}
``` 
This function filtered overall object names and went looking for object names containing 'P+R' in the name.  
This returned an array of 405 objects. So down from 8k to 405.

In the online courses, someone noticed that the identifier in the object is the last part of the unique URL to fetch all data.  
So I had to filter out an array of all identifiers. I did so with the following code:  
```javascript
function filterID(prData) {
    return prData.map(prParkingData => prParkingData.identifier) // returns array with PR parking ID's
}
```
The next step was to create all URLs to start fetching.  
Setting up a base URL where I could paste the identifier after so I had a fetchable URL in `promiseAllPr`  
This gave me an Array of about 405 promises that are about to fetch  
Credits for my teacher Laurens for showing us how in [this example](https://vizhub.com/Razpudding/c5c7d502bd4346f3bd25edfc043ec655?edit=files&file=index.js)
``` javascript
const endpointNPR = 'https://npropendata.rdw.nl/parkingdata/v2/';
const baseURL = endpointNPR + 'static/';

const promiseAllPr = makeURLs(baseURL, prParkingIDs);

function makeURLs(baseURL, IDs) {
    return IDs.map(id => getData(baseURL + id))
}

async function getData(url) {
    const response = await fetch(url);
    const data = await response.json();
    return data;
}

```
So now I have an array with a lot of promises about to fire.  
I noticed my teacher (Laurens) got rate-limited on 429 fetches and I had to make 405, so would it work?  
```javascript
const wrappedData = await Promise.all(promiseAllPr)
const prDataArray = unwrapData(wrappedData);

function unwrapData(wrappedData) {
    return wrappedData.map(item => item.parkingFacilityInformation)
}

fs.writeFileSync('./result.json', JSON.stringify(prDataArray, null, 4));
```
Yes, it did work! I now had a data array with objects wrapped into 1 object called `parkingFacilityInformation`.  
Laurens wrote an awesome function that removes that outer object and returns a nice array with my data. So I re-used his function here.
After that, I wanted to save my data object into a new JSON file. So I wouldn't have to fetch 405 data points every time I reload my page.
In the end, I saved this JSON file into a Github Gist so I could fetch the object from there later on.
