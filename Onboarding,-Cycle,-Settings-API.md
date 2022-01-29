# Onboarding

## POSTInitialPeriodLength
- This will create the user's initial period length
- JSONifies periodLength into a string and then calls ```AsyncStorage.setItem()``` using "periodLength" as the key and the periodLength string as the value and using "averagePeriodLength" as the key and the periodLength string as the value

### Signature
``` static POSTInitialPeriodLength(periodLength: int): Promise```

### Returns
- A promise resolving when the set operation is completed. 

## POSTInitialPeriodStart
- This will create entries for the user's last period given the start date of their last period
- Calls ```AsyncStorage.setItem()``` using year as the key and a dictionary mapping month to a certain number of day arrays as the value
- The number of day arrays is determined by whether the user previously entered their usual period length
- The creation only happens when the user has given inputs for both periodLength and periodStart

### Signature
``` static POSTInitialPeriodStart(periodStart: date): Promise```

### Returns
- A promise resolving when the set operation is completed. 

## POSTSymptomsToTrack
- This will create the user's initial tracking preferences for what symptoms to track
- At least one symptom has to be selected
- Calls ```AsyncStorage.setItem()``` using a specific symptom (string) as the key and the corresponding JSONified boolean as the value

### Signature
``` static POSTSymptomsToTrack(flow: bool, mood: bool, sleep: bool, cramps: bool, exercise: bool): Promise```

### Returns
- A promise resolving when the set operation is completed. 

***

# Cycle

## GETAveragePeriodLength
- This will get the user's average period length 
- Calls ```AsyncStorage.getItem()``` using "averagePeriodLength" as the key

### Signature
``` static GETAveragePeriodLength(): int ```

### Returns
- An integer representing the user's average period length or NULL if no data had been given.

## GETAverageCycleLength
- This will get the user's average cycle length 
- Calls ```AsyncStorage.getItem()``` using "averageCycleLength" as the key

### Signature
``` static GETAverageCycleLength(): int ```

### Returns
- An integer representing the user's average cycle length or NULL if no data had been given.

## GETIsOnPeriod
- Checks if the user is currently on their period 
- Checks to see if the current date has a flow recorded

### Signature
``` static GETIsOnPeriod(): bool```

### Returns
- a boolean stating if the user is on their period

## GETMostRecentPeriodStartDate
- Gets the start date of the most recent period

### Signature
``` static GETMostRecentPeriodStartDate(): str```

### Returns
- A string saying when the most recent period started

## GETCycleDonutPercent
- Produces the progress ring that displays where the user is at in their cycle
- Returns the percent away they are from their next period 
- calls on ```GETIsOnPeriod```
- calls on ```GETAverageCycleLength()```
- calls on ```GETMostRecentPeriodStartDate()```
- if the user is currently on their period, return 100.00
- if the user is not on their period, call ```GETMostRecentPeriodStartDate()```, ```GETAverageCycleLength()```, and the current date to calculate how far they are from their period starting as a percentage

### Signature
``` GETCycleDonutPercent(): float```

### Returns
- float denoting how far away they are from their next period by percentage

## POSTCycleDonutPercent
- Posts how far the user is to their period as a percentage
- calls setsItem("CycleDonutPercentage", float) 

### Signature
```POSTCycleDonutPercent(percent: float): Promise```

### Returns
-  A promise resolving when the set operation is completed. 

***

# Settings

## DELETEAccountData
- This will remove the whole AsyncStorage data, for all clients, libraries, etc. 
- Calls ```AsyncStorage.clear()```

### Signature
``` static DELETEAccountData(): Promise```

### Returns
- A promise resolving when the set operation is completed. 

## GETAllTrackingPreferences
- This will get whether the user wants to track a certain symptom
- Calls ```AsyncStorage.getItem()``` 

### Signature
``` static GETAllTrackingPreferences(): bool[]```

### Returns
- An array of 5 booleans representing whether the user wants to track [flow, mood, sleep, cramps, exercise]

## POSTUpdatePreferences
- This will update user's tracking preferences 
- Calls ```AsyncStorage.mergeItem()``` using the symptom as the key and the corresponding JSONified boolean as the value

### Signature
``` static POSTUpdatePreferences(flow: bool, mood: bool, sleep: bool, cramps: bool, exercise: bool): Promise```

### Returns
- A promise resolving when the set operation is completed. 

## POSTRemindLogPeriod
- This will update user's preferences for whether to get reminded about logging periods
- Calls ```AsyncStorage.setItem()``` using the “RemindLogPeriod” as the key and the given boolean as the value

### Signature
``` static POSTRemindLogPeriod(remind: bool): Promise```

### Returns
- A promise resolving when the set operation is completed. 

## POSTRemindLogSymptoms
- This will update user's preferences for whether to get reminded about logging symptoms
- Calls ```AsyncStorage.setItem()``` using the “RemindLogSymptoms” as the key and the given boolean as the value

### Signature
``` static POSTRemindLogSymptoms(remind: bool): Promise```

### Returns
- A promise resolving when the set operation is completed. 