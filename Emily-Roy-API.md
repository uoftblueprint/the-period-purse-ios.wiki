Helpful pages: 
- JS types: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures (JS is not strongly typed but let's be certain of what values are expected and retrieved)

***

BLANK FORMAT BELOW

***

# \<App Page\> 

## ```/<API Method Name/>```
- Add a description about what the method does
- What ```AsyncStorage API(s)``` does it call? In what order? 
- What does it store/modify? What ```key``` are you storing the value with in AsyncStorage? 
- What does it retrieve? What ```key``` are you looking up in AsyncStorage? Is it ok if it's not there? 
- What does it delete? What ```key``` are you deleting in AsyncStorage?

### Signature
``` static functionName(x: string, y: boolean): ReturnType ```

### Returns
- What does it return? In most cases a promise, but if you are retrieving a value, specify the type, or domain of values if applicable  

***

EXAMPLE BELOW (This is not a method we need on the app it's just a random one I'm using as an example)

***

# Log Daily Symptoms

## ```GETsymptomsForDate(pass in <day: int><month: int><year: int>)```
- Check if the year/month combo exists, if not create that year/month and add this entry into it.
- When you click onto any date in the month view, we will first check if that date has any prior saved period symptom data from the local storage.
- Calls ```getItem(<day: int><month: int><year: int>)``` -> might need to chain together a few getItems in promises

### Signature
``` static GETPeriodFlowOnChristmas(year: number): string ```

### Returns
- Returns the object of symptom values for that day ```{flow: "light", mood: "sad", ...}```, or a default version if it didn't exist (or null not sure which to choose yet).
