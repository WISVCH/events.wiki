**URL**
`/api/v1/events`

**Method**
`GET`

**URL Params**
`none`

**Data params**
`none`

**Success response**:
```json
{
  "status": "200",
  "timestamp": "2016-11-16T21:51:51.551",
  "message": "",
  "object": [
    {
      "key": "53021b8f-23f3-4860-b2d3-629c937d82cc",
      "title": "Event 1",
      "description": "Phasellus eget mauris fringilla, tincidunt enim eget, luctus massa. Suspendisse ultricies in neque at cursus. Duis viverra nunc in volutpat pellentesque. Ut eu finibus urna, a posuere nulla. Fusce vel nulla nibh. Curabitur gravida ante sed tellus posuere.",
      "location": "Lecture hall A",
      "imageURL": "http://placehold.it/300x300",
      "startEvent": {
        "dayOfMonth": 1,
        "dayOfWeek": "TUESDAY",
        "dayOfYear": 335,
        "monthValue": 12,
        "year": 2015,
        "month": "DECEMBER",
        "hour": 12,
        "minute": 45,
        "second": 0,
        "nano": 0,
        "chronology": {
          "id": "ISO",
          "calendarType": "iso8601"
        }
      },
      "endEvent": {
        "dayOfMonth": 1,
        "dayOfWeek": "FRIDAY",
        "dayOfYear": 335,
        "monthValue": 12,
        "year": 2017,
        "month": "DECEMBER",
        "hour": 13,
        "minute": 30,
        "second": 0,
        "nano": 0,
        "chronology": {
          "id": "ISO",
          "calendarType": "iso8601"
        }
      }
    }
  ]
}
```
**Error response**
`none`

**Notes**

