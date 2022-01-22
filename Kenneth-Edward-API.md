
# Year View

*TODO*: Where to mention the structure of the stored year data? Here? It's also relevant for other pages of the wiki, so idk.

## ```GETYearData```
- Makes API request to AsyncStorage to access symptoms for the entire year
- It calls ```getItem``` with the year as the key. What ```AsyncStorage API(s)``` does it call? In what order? 
- It will check the length of the stored array for each month to verify validity of each one. It will do so by verifying that the number of elements (representing days) in each month has a size of 28-31.

### Signature
``` static GETYearData(year: int): Promise ```

### Returns
- Promise resolving when operation finishes. Contains a dict of month objects for the year. If the year is not yet stored, return an empty dict.



# Month View

## Filtering by Symptoms

*TODO*: Idk if this is the type of thing to include in API? I think it's not so I'm not editing this.


Just use GETYearData and store in local variable (Should have info for whole year loaded in local memory, so we don’t need to re-query Async Storage whenever scrolling)

Store lists for each symptom on startup (cache it), and when SelectedView is changed, switch to corresponding list.

## ```POSTMostRecentCalendarState```
- Saves user's current selected view, selected month, and selected year, to preserve the thing they are looking at. Meant to be used when user exits calendar page in any way.
- Calls ```setItem``` with key "selectedView", storing ```selectedView```
- Then, calls ```setItem``` with key "selectedMonth", storing ```selectedMonth```
- Then, calls ```setItem``` with key "selectedYear", storing ```selectedYear```
- returns a promise resolving when all ``setItem``` calls are done.

### Signature
``` static POSTMostRecentCalendarState(selectedView: string, selectedMonth: integer, selectedYear: integer): Promise```

## ```GETMostRecentCalendarState```
- Retrieves user's previous selected view, selected month, and selected year, to preserve the thing they are looking at. Meant to be used when user returns to the calendar page in any way.
- Calls ```getItem``` with key "selectedView", and stores result in a dictionary under key "selectedView"
- Then, calls ```getItem``` with key "selectedMonth", and stores result in dictionary under key "selectedMonth"
- Then, calls ```getItem``` with key "selectedYear", and stores result in dictionary under key "selectedMonth"`
- returns a promise resolving when all ```getItem``` operations complete. Promise contains a dictionary of ```{"selectedView": selectedView, "selectedMonth": selectedMonth, "selectedYear": selectedYear}```

### Signature
``` static GETMostRecentCalendarState(): Promise```

