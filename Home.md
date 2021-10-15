# Introducing
Have you ever wanted to connect to the Skyblock api via Python, but you weren't sure how? This minimalistic and well-documentated framework helps you to connect to the Skyblock API. 

# Getting started

## Installation
Install the package via [PyPi](https://pypi.org):

```bash 
pip install skypy-api
```
### Verifying your download
SHA-256 Hash: `5ab7731b59a66e26c7496fdd2a5edee875c3550046d608da174e17f2cd80fc3f`
## Your first code
Then use this code:
```python
import skypy
skypyapi = skypy.skypy("APIKEY") # You don't need to have an api key, but then, you can't use some modules...
```

to create a basic skypy object.

Now, the first Project.
**Add** this to the bottom of the code above

```python
bazaarapi = skypyapi.bazaar()
print(bazaarapi.fetchAllProducts())
```
to get a list of all Bazaar items.

# Basic Functions
functions that don't have a class

## Function: getNews
_(requires Authentication)_

To get all Skyblock news, use this function.(This are the ingame news that you can find at your island NPC)
### Example
```python
print(skypyapi.getNews())
```

