# Get Staff Availability

### Description
Get a list of all the available shifts for a day, optionally a staff_id can be mentioned for faster responses.

### API Call
`get_staff_availablility`

### Parameters
#### `staff_id` ( Optional )
The id of the staff member, this has to be of type uint32
#### `date`
The date of the search, this must be of type string with the date format of Y-m-d ( 2024-03-23 )

#### Example Payload
```json
{
  "action": "get_staff_availability",
  "date": "2025-06-26",
  "staff_id": 13
}
```

#### Response
```json

```