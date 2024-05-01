# The collections class
## Introduction
The collections class is a bit different from most other classes, as it is created with a category parameter, to indicate which category the collection is.

This class does not require authentication.

We will use this code as the base code on this page:
```python
import skypy
skypyapi = skypy.skypy("API-KEY") # Your API key
```

# Creating the class
There are multiple categories avaible. One of these must be passed as a parameter to the class. To get a list of all categories, you can use the following function:
```python
print(skypyapi.getAllCollectionCategories(True))
```
This yields the following output:
```python
>> ['FARMING', 'MINING', 'COMBAT', 'FORAGING', 'FISHING', 'RIFT']
```
This output is a list that contains all categories of the collections.
If you now want to get data from a collection, you will need its categroy. For example, the carrot collection is in the farming category.
This means that you create your collection class like this:
```python
farmingCollections = skypyapi.collection("Farming")
```
You are free to replace `Farming` with any other category you like. This is not case-sensitive, so you can type the `Mining` category for example like `Mining`, `MINING` or even `MiNiNg`.

Since you now have your desired category set up, you can access the Carrort collection like this:
```python
carrotCollection = farmingCollections["Carrot"]
```
Or like this:
```python
carrotCollection = farmingCollections.getCollection("Carrot")
```
This will return a list with all the tiers of the collection.

## Base code for function documentation
```python
import skypy
skypyapi = skypy.skypy("API-KEY") # Your API Key
myCollection = skypyapi.collection("Farming") # Category Name
```
You can replace farming with any other category
# Functions
## getAllCollectionCategories
Gets all collection categories

** Attention! This is not a method of the collection class!** This function is a method of the skypy class!
### Definition
```python
getAllCollectionCategories(shortmode:bool=False) -> dict
```
### Usage
```python
skypyapi.getAllCollectionCategories()
```

## renewCache
Renews the classes cache. A variable is used to store the response of the Hypixel API at the collections endpoint when initialising the class or calling this function.
### Definition
```python
renewCache() -> None
```
### Usage
```python
myCollection.renewCache()
```

## getCategory
Gets the whole category that was selected prior
### Definition
```python
getCategory() -> dict
```
### Usage
```
myCollection.getCategory()
```

## getAllCollections
Gets all collection names of the selected category
### Definition
```python
getAllCollections() -> list
```
### Usage
```python
myCollection.getAllCollections()
```
Would return when using the farming category:
```python
>> ['Cocoa Beans', 'Carrot', 'Cactus', 'Raw Chicken', 'Sugar Cane', 'Pumpkin', 'Wheat', 'Seeds', 'Mushroom', 'Raw Rabbit', 'Nether Wart', 'Mutton', 'Melon', 'Potato', 'Leather', 'Raw Porkchop', 'Feather']
```

## getCollection
Gets a collection of the selected category
### Definition
```python
getCollection(collection:str, full:bool=False) -> list
```
### Usage
```
myCollection.getCollection("Carrot")
```
Would return:
```python
>> [{'tier': 1, 'amountRequired': 100, 'unlocks': ['Carrot Minion Recipes', '+4 SkyBlock XP']}, { ... }, {'tier': 9, 'amountRequired': 100000, 'unlocks': ['+10,000 Farming Experience', '+4 SkyBlock XP']}]
```

## __getitem__
This is a shortcut for `getCollection(collection=key)`
### Definition
```python
_getitem__(key) -> list
```
### Usage
```python
myCollection["Carrot"]
```
Would return:
```python
>> [{'tier': 1, 'amountRequired': 100, 'unlocks': ['Carrot Minion Recipes', '+4 SkyBlock XP']}, { ... }, {'tier': 9, 'amountRequired': 100000, 'unlocks': ['+10,000 Farming Experience', '+4 SkyBlock XP']}]
```

