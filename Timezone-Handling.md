RETS servers often support and deliver fields that contain DateTime fields.  How these are expected to work and be used in regards to timezones changes based on a number of conditions.

## RETS 1.5

When searching a DateTime field, the server expects that the timestamp you've provided represents the desired time in GMT/UTC.

When getting a DateTime field value back, the client should assume that the value given represents server local time.

Since RETS 1.5 doesn't support metadata which tells you the server's local timezone, the following rough process can be used to determine the server's timezone:

1. Pull and locate 1 record from the RETS server to use as a reference.
2. Within the reference listing, find 1) the timestamp field you're interested in searching, and 2) the value which represents the unique identifier for the listing (MLS#/ListingID) for example.  For this example, we'll assume the timestamp (field: ModificationTimestamp) is 2012-12-22T10:30:40 and the MLS# (field: ListingID) is 352918
3. Issue a basic search for just that listing.  For example:  `(ListingID=352918)`
4. Modify your query to include the condition for the timestamp field.  For example: `(ListingID=352918),(ModificationTimestamp=2012-12-22T10:30:40)` which likely won't return a result.  If it does, the server is providing timestamps in GMT.
5. Proceed by adding 8 hours to the timestamp and re-search.  If the listing is returned, the server is GMT-08:00 so you know that any timestamp you're given will need 8 hours added to it if you plan to search by it consistently.
6. Keep subtracting 1 hour and retry the request until the listing is returned.  Once the listing is found, compare the timestamps to find the offset.

## RETS 1.7.2

