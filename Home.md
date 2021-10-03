# skypy
## Framework to connect to the Hypixel Skyblock API

***

Have you ever wanted to connect to the Skyblock api via Python, but you weren't sure how? Well, this minimalistic framework helps you to connect to the Skyblock API. 

### The first code / Getting started
~~Install the package via PyPi:~~

```bash 
pip install skypy
```

Then use this code:
```python
import skypy
skypyapi = skypy.skypy()
```
to create a basic skypy object.

Now, the first Project.
**Add** this to the bottom of the code above

```python
bazaarapi = skypyapi.bazaar()
print(bazaarapi.fetchAllProducts())
```
to get a list of all Bazaar items.
