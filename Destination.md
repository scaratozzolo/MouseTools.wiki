The Destination class allows you to get data and information regarding a destination.

The two destinations this package deals with are Walt Disney World (80007798) and Disneyland (80008297).

To start, create a destination object:
```Python
import MouseTools
wdw = MouseTools.Destination(80007798)
# Or
wdw = MouseTools.Destination("80007798")

# There are also predefined variables you can use.
dlr = MouseTools.Destination(MouseTools.destinations.DLR_ID, sync_on_init=True)
# sync_on_init means sync the database with Disney on object instantiation. Default is True.
# This parameter is helpful when creating many objects back to back as syncing only once is necessary.
# Every class has this parameter.
```

Here are some of the Destination class methods:
```Python
wdw.get_possible_ids() # Returns a list of possible ids that can be passed into the Destination class

wdw.get_attraction_ids() # Returns a list of current attraction ids for the destination. These ids can be used to create Attraction objects
wdw.get_entertainment_ids()
wdw.get_park_ids()
wdw.get_entertainment_venue_ids()

# For wait times, you can get all wait times available for this destination.
wdw.get_wait_times() # This will return a list of dictionaries in the form of id:wait time.
wdw.get_wait_times_detailed() # This also returns a list of dictionaries but in the form of id:{wait_time, last_updated, name, status, entityType}.
# The id is the key and can be used to create an Attraction object of Entertainment object.
# You can get entity type specific wait times also:
wdw.get_attraction_wait_times()
wdw.get_attraction_wait_times_detailed()
wdw.get_entertainment_wait_times()
wdw.get_entertainment_wait_times_detailed()

# Data is gotten as JSON from Disney. You can access the raw data using:
wdw.get_raw_data() # Returns the data from the global-facility-service
wdw.get_raw_facilities_data() # Returns the data from the couchbase facilities channel.

```

For more information, run the following command from a terminal.
```Bash
python -m pydoc MouseTools.Destination
```

