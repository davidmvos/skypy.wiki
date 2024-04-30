# The Mayor class
*Previously called politics*

## Introduction
_**NOTE**: We will use this code as basic code. If you want to ty these examples, just copy and paste this before you try the example._
```python
import skypy
skypyapi = skypy.skypy()
politicsapi = skypyapi.politics()
```
The politics class is there to get the current election results or the current mayor.

# Functions
## getCurrentMayor
Gets the current mayor an his perks. Using Quickmode, it will only return its name and class. Quickmode is FALSE by default.
### Usage
```python
getCurrentMayor(optional quickmode: bool = False)
```
### Examples
*(Mayor which is active here: Diana in year 213)*

Example without quickmode (... = data left out due to space)
```python
print(politicsapi.getCurrentMayor()) # {'key': 'pets', 'name': 'Diana', 'perks': {...}, 'election': {...}}
```
Example with quickmode
```python
print(politicsapi.getCurrentMayor(quickmode=True)) # { 'name': 'Diana', 'key': 'pets'}
```

## getCurrentElection
Gets the current election results. Using Quickmode only gets the canidates list with all the child data (= skips election year). Setting full to False will skip the child data
### Usage
```python
getCurrentElection(optional quickmode:bool =False, optional full:bool =True)
```
### Examples
*(Election yr 214)*
(... = data left out due to space)

Example without quick mode
```python
print(politicsapi.getCurrentElection()) # {'year': 214, 'candidates': [{'key': 'fishing', 'name': 'Marina', 'perks': [...], 'votes': 108936}, {'key': 'dungeons', 'name': 'Paul', 'perks': [...], 'votes': 18656}, {'key': 'economist', 'name': 'Diaz', 'perks': [...], 'votes': 22977}, {'key': 'wizard', 'name': 'Barry', 'perks': [...], 'votes': 17539}, {'key': 'mining', 'name': 'Cole', 'perks': [...], 'votes': 274575}]}
```
Example with quick mode
```python
print(politicsapi.getCurrentElection(quickmode=True)) # {'Marina': {'name': 'Marina', 'key': 'fishing', 'votes': 109045, 'perks': [...]}, 'Paul': {'name': 'Paul', 'key': 'dungeons', 'votes': 18823, 'perks': [...]}, 'Diaz': {'name': 'Diaz', 'key': 'economist', 'votes': 23058, 'perks': [...]}, 'Barry': {'name': 'Barry', 'key': 'wizard', 'votes': 17632, 'perks': [...]}, 'Cole': {'name': 'Cole', 'key': 'mining', 'votes': 275292, 'perks': [...]}}
```

Example with quick mode and without full mode
```python
print(politicsapi.getCurrentElection(quickmode=True, full=False)) # {'Marina': {'name': 'Marina', 'key': 'fishing', 'votes': 109068}, 'Paul': {'name': 'Paul', 'key': 'dungeons', 'votes': 18840}, 'Diaz': {'name': 'Diaz', 'key': 'economist', 'votes': 23097}, 'Barry': {'name': 'Barry', 'key': 'wizard', 'votes': 17633}, 'Cole': {'name': 'Cole', 'key': 'mining', 'votes': 275516}}
```
## getElectionResults
Gets only the election votes.

### Usage
```python
getElectionResults()
```

### Examples
*(Election yr 214)*
```python
print(politicsapi.getElectionResults()) # {'Marina': 109163, 'Paul': 18863, 'Diaz': 23142, 'Barry': 17636, 'Cole': 275875}
```



