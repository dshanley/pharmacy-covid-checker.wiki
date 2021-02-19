# Pharmacy Covid Checker

## Rite Aid support

### Front end
* Allow people to add their zip code to search stores
* * Looks up stores in their area
* * Shows current vaccine status by store [TODO]
* * People can enter phone number and subscribe to stores to be notified on availability


### Backend
* Based on added zipcodes, get list of stores and cache
* Poll availability for stores
* When availability changes, notify subscribed users
* * notify on not-available to available and available to not-available state transition
* * Send text messages on transition only one time (polling reoccurs, but only text on state transition)
* * Set TTL on contact records, so they expire after [a week?] [TODO].

### TODO
* Allow people to unsubscribe 
* * via the web interface (not secure)
* * via text (secure)
* Add Walmart and other pharmacy support if possible

