# Get Staff Icon

### Description
Fetch the staff's profile icon, this will return either a byte stream of the image to save locally, or a base64 equivalent, depending on the provided parameters

### API Call
`get_staff_icon`

### Parameters
#### `staff_id`
The id of the staff member, this has to be of type uint32
#### `base64`
Mention the base64 parameter with any non-empty value ( "", 0, null, [], etc... ) to get a base64 version of the image instead of the byte stream.

#### Example Payload
```json
{
  "action": "get_staff_icon",
  "base64": true,
  "staff_id": 13
}
```

#### Response
```json
{
    "status": "ok",
    "data": [
        {
            "staff_id": 13,
            "base64": "cWR3b2h...TI4MGg=",
        }
    ]
}
```

#### Errors

##### 404
A 404 is returned if the staff member doesn't actually have an image attached to their account

##### 400
A 400 is returned if the provided parameters are invalid, be it misisng staff member, a malformed payload or an invalid staff_id ( not uint32 )