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
{
    "status": "ok",
    "data": {
        "15": {
            "shift_date": "2025-06-26",
            "salon": "1",
            "user_id": "15",
            "time_in": null,
            "time_out": null,
            "time_in_set": "10:00:00",
            "time_out_set": "20:00:00",
            "bookings": [
                {
                    "id": "7089",
                    "uuid": "05cfd1a5155022-3230-3637-3531-1b46c9",
                    "user_id": "1",
                    "staff": "15",
                    "client_id": "20695",
                    "status": "booked",
                    "notes": null,
                    "date": "2025-06-26",
                    "time": "19:30:00",
                    "date_added": "2021-11-02 17:30:07"
                }
            ]
        }
    }
}
```