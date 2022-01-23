# AsyncStorage Keys
A list of all keys stored in AsyncStorage that can be retrieved:
```
// Average Period Length of the User, may be NULL
averagePeriodLength: float
// Average Period Length of the User, may be NULL
averageCycleLength: float

// From Onboarding
initialPeriodStart: Date
// From Onboarding 
initialPeriodLength: int

// User's tracking Preferences
trackFlow: bool 
trackMood: bool
trackSleep: bool
trackCramps: bool
trackExercise: bool 


```

# Models 

## ```Logging Symptoms```
The symptoms of each day are stored in the following JSON format: 
```
class DayInfo: 
{
    "Flow”:  FLOW_LEVEL,
    “Mood”: MOOD_LEVEL,
    "Sleep": float, 
    "Cramps": CRAMP_LEVEL, 
    "Exercise: {EXERCISE_TYPE: float, EXERCISE_TYPE: float },
    "Notes": string
}
```

## ```Calendar```

Calendar related values can be retrieved using the year and month. For a specific day of a year, retrieve the indexed value in the array for info from that day.  

```
class CalendarInfo: 
Year: {
    Month: [
        DayInfo
    ]
}
```

### Calendar Example

```
“2022”: {
    // Array size 31
    “January”: [{
                   “Flow”:  “LIGHT”,
                   “Mood”: “HAPPY”,
                   "Sleep": "7.5", 
                   "Cramps": "MEDIUM", 
                   "Exercise: {"BIKING": "0.5", "RUNNING": "1" },
                   "Notes": "Happy new year! My resolution is to log symptoms every day."
                }, 
                {
                    “Flow”:  "NONE",
                    “Mood”: “SAD”,
                }, 
                null, 
                ..., 
               ], 
    // Array size 28 or 29 if leap year
    “February”: [...], 
    // Array size 31
    “March”: [...], 
    ...
}
```

##  ```Enums ```
```
enum FLOW_LEVEL {
    NONE, 
    LIGHT, 
    MEDIUM, 
    HEAVY, 
    SPOTTING
}
```

```
enum MOOD_LEVEL {
    HAPPY, 
    SAD, 
    NEUTRAL, 
    SICK, 
    ANGRY
    CUSTOM
}
```

```
enum CRAMP_LEVEL {
    NEUTRAL, 
    BAD, 
    TERRIBLE, 
    GOOD, 
    NONE
}
```

```
enum EXERCISE_TYPE {
    CARDIO, 
    YOGA, 
    STRENGTH,
    TEAM, 
    MARTIAL ARTS,
    CUSTOM
}
```