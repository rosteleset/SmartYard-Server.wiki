Both intercoms and cameras have an [**Extended**](https://github.com/user-attachments/assets/90a78136-70f0-40d7-b63b-7425fbe5c8e0) tab, where all additional device attributes are placed inside the JSON object.

## Intercom
### forceFlatExtension
One apartment with the specified SIP number will be assigned to the intercom. This option is used when a single-subscriber intercom must be associated with several apartments, allowing you to specify which apartment should receive the call when the button is pressed.

> [!WARNING]
> Use only with single-subscriber devices!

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
### snapshotUrl
Use the specified URL to fetch a snapshot. This can be useful for cameras that are not supported by **SmartYard**, dummy devices, or other [non-standard](https://sputnik.systems/) devices.

Example:
```json
{
    "snapshotUrl": "https://cdn0.tnwcdn.com/wp-content/blogs.dir/1/files/2021/11/Memesyndi.jpg"
}
```

### FALPRS (FRS) parameters
Camera attributes also contain parameters used by [FALPRS](https://github.com/rosteleset/falprs) (FRS). For detailed information about these parameters, see the [documentation](https://rosteleset.github.io/falprs/#/Host%20--%3E%20FRS/frs_addStream) under **Schema → config**.

Parameters are placed in the JSON as-is, for example:
```json
{
    "nonFalprsAttribute": "foo",
    "blur": 100,
    "capture-timeout": "5s",
    "otherNonFalprsAttribute": "bar"
}
```