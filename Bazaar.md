# The Bazaar class
## Introducing
_**NOTE**: We will use this code as basic code. If you want to ty these examples, just copypaste this before you try the example._
```python
import skypy
skypyapi = skypy.skypy()
bazaarapi = skypyapi.bazaar()
```
The bazaar class let you see bazaar prices in real time.
# Functions
## fetchAllProducts
Gets all products and returns it as JSON.
### Example
```python
print(bazaarapi.fetchAllProducts()) # Returns all Products on the bazaar as a JSON string
```
## fetchProduct
Gets a Product and its specs and returns it as a JSON string.
### Usage
`bazaarapi.fetchProduct("PRODUCTNAME")`
### Example
```python
print(bazaarapi.fetchProduct("ENCHANTED_POTATO")) # Returns the infos from the Enchanted Potato item as a JSON string.
```