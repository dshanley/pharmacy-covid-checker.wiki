# Pharmacy Covid Checker

## Rite Aid support

### Front end
* Allow people to add their zip code to search stores
* * Looks up stores in their area
* * Shows current vaccine status by store
* * People can enter phone number and subscribe to stores to be notified on availability


### Backend
* Based on added zipcodes, get list of stores and cache
* Poll availability for stores
* When availability changes, notify subscribed users
* * notify on not-available to available and available to not-available
* * Send text messages on transition only one time (polling reoccurs, but only text on state transition)

