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
``` static functionName(x: string, y: boolean): ReturnValue ```

### Returns
- What does it return? In most cases a promise, but if you are retrieving a value, specify the type, or domain of values if applicable  

***

# Onboarding

## POSTInitialPeriodLength
- This will create the user's initial period length
- JSONifies periodLength into a string and then calls ```AsyncStorage.setItem()``` using "periodLength" as the key and the periodLength string as the value

### Signature
``` static POSTInitialPeriodLength(periodLength: int): Promise```

### Returns
- A promise resolving when the set operation is completed. 

## POSTInitialPeriodStart
- This will create entries for the user's last period given the start date of their last period
- Calls ```AsyncStorage.setItem()``` using year as the key and a dictionary mapping month to a certain number of day arrays as the value
- The number of day arrays is determined by whether the user previously entered their usual period length
- 5 consecutive entries of medium flow would be initialized as default if the user did not provide their usual period length

### Signature
``` static POSTInitialPeriodStart(periodStart: date): Promise```

### Returns
- A promise resolving when the set operation is completed. 

## POSTSymptomsToTrack
- This will create the user's initial tracking preferences for what symptoms to track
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

***

# Settings

## DELETEAccountData
- This will removes the whole AsyncStorage data, for all clients, libraries, etc. 
- Calls ```AsyncStorage.clear()```

### Signature
``` static DELETEAccountData(): Promise```

### Returns
- A promise resolving when the set operation is completed. 

## GETTrackingPreferences
- This will get whether the user wants to track a certain symptom
- Calls ```AsyncStorage.getItem()``` using the symptom as the key

### Signature
``` static GETTrackingPreferences(symptom: str): bool```

### Returns
- A boolean representing whether the user wants to track this symptom.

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