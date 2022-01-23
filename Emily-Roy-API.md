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

## ```GETsymptomsForDate```
- Retrieves the user's symptom data for the given date.
- Calls ```getItem()``` with the year as the key value, then navigate to the desired date with the given month, and day to get data.

### Signature
``` GETsymptomsForDate(<day: int><month: int><year: int>): Promise ```

### Returns
- Returns promise resolving when the set operation is completed. Promise contains a dictionary of the day's symptoms {"Flow": "light", "Mood": "sad", ...} if it previously existed, otherwise the promise contains a default version of the symptoms.


## ```POSTsymptomsForDate```
- Posts the user's symptom data into the local storage for the given date.
- Calls ```mergeItem()``` with the year as the key value, and the JSONified symptom data as the value, {month: [...,{symptoms},...].

### Signature
``` POSTsymptomsForDate(<day: int><month: int><year: int>,Object(flow: str, mood: str, cramps: str, sleep: float, exercise: array of str)): Promise ```

### Returns
- Returns promise resolving when the set operation is completed.

## ```LogMultiDayPeriod```
- Given an array of dates, for each date:
  * Check if a year/month combo exists, if not create that year/month and add this entry into it.
    * If index is empty (no data): add object with flow symptom = “MEDIUM”
    * Else (data already there): Flip the flow value (no flow -> medium flow, any other flow -> no flow)

- Calls ```mergeItem()``` with the year as the key value, and the JSONified symptom data as the value, {month: [...,{symptoms},...]. (maybe we can just call POSTsymptomsForDate.)

### Signature
``` LogMultiDayPeriod(array of dates): Promise ```

### Returns
- Returns promise resolving when the set operation is completed.