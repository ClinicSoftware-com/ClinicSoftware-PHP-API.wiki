# Appointment Reschedule

### Description
Reschedule an appointment's date, time or staff.

### API Call
`appointment_reschedule`

### Parameters
#### `appointment_id` ( Optional )
The id of the booking, this has to be of type uint32
#### `appointment_date_time`
The date and time of the reschedule, this must be of type string with the date format of Y-m-d H:i:s ( 2024-03-23 19:45:00 )
#### `appointment_staff_id`
The id of the staff, this has to be of type uint32

#### Example Payload
```json
{
  "action": "appointment_reschedule",
  "appointment_id": 7089,
  "appointment_date_time": "2025-06-26 13:45:00",
  "appointment_staff_id": 15
}
```

#### Response
```json
{
    "status": "ok",
    "data": {
        "date": "2022-09-07",
        "time": "13:45:00",
        "staff": "15"
    }
}
```