Both intercoms and cameras have an [**Extended**](https://github.com/user-attachments/assets/90a78136-70f0-40d7-b63b-7425fbe5c8e0) tab, where all additional device attributes are placed inside the JSON object.

## Intercom
### forceFlatExtension
One apartment with the specified SIP number will be assigned to the intercom. This option is used when a single-subscriber intercom must be associated with several apartments, allowing you to specify which apartment should receive the call when the button is pressed. **Use only with single-subscriber devices!**

Call to the concierge:
```json
{
    "forceFlatExtension": "9999"
}
```

Call to the flat with ID 1234:
```json
{
    "forceFlatExtension": "1000001234"
}
```

## Camera
