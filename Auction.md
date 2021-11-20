# The Auction class
## Introducing
_**NOTE:** We will use this code as basic code. If you want to ty these examples, just copypaste this before you try the example._
```python
import skypy
skypyapi = skypy.skypy("APIKEY") 
# Replace "APIKEY" with your api key. to get one of these, log into mc.hypixel.net and tye /api in chat.
auctionapi = skypyapi.auction()
```
This is the documentation for the auction class. The auction class is used tho get data like top bidders.
## Authentication
You will need to have an API Key for these class. To get one, log into the Minecraft-Server `mc.hypixel.net` and run the `/api` command in chat. Copy the key, and you are good to go. 

The Module will automaticly check the key.
# Functions
## getAuctionByPlayer
Gets the auction by an player uuid and returns theam as a JSON string.
### Usage
```python
auctionapi.getAuctionByPlayer("PLAYERUUID") # Replace the "PLAYERUUID" with the uuid of the player you want to check.
```
### Example
```python
print(auctionapi.getAuctionByPlayer("b876ec32-e396-476b-a115-8438d83c67d4")) # This will return the auctions from the player Technoblade
```
## getAuctionByPlayerName
Gets the auction by an player name and returns theam as a JSON string. Its if you dont want to search for the players uuid.
### Usage
```python
auctionapi.getAuctionByPlayerName("PLAYERNAME") # Replace the "PLAYERNAME" with the uuid of the player you want to check.
```
### Example
```python
print(auctionapi.getAuctionByPlayerName("Technoblade")) # This will return the auctions from the player Technoblade
```
## getAuction
Gets auction informations
### Usage
```python
auctionapi.getAuction("AUCTIONID") # Replace "AUCTIONID" with the ID of your auction
```

## getAuctions
Gets all auctions and returns them in a JSON string.
_This function don't needs an API key._
### Example
```python
print(auctionapi.getAuctions())
```
## getEndedAuctions
Gets all ended auctions.
_This function don't needs an API key._
### Example
```python
print(auctionapi.getEndedAuctions())
```