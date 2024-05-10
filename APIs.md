# Temporal Adventures Travels API

## Endpoint

### GET /api/travels

This endpoint returns a list all the current travels available.

#### Response fields

- **title:** string - The title of the travel
- **description:** string - The description of the travel
- **place:** string - The place of the travel
- **date_of_destination:** string - The date of the historical event
- **price:** integer - The price of the travel
- **start_date:** string - The start date of the travel
- **end_date:** string - The end date of the travel

#### Example response

```json
[
  {
    "title": "Construction of the Pyramids of Giza",
    "description": "Do you want to travel to the time of the construction of the pyramids of Giza? This is your chance!",
    "place": "Meseta de Giza",
    "date_of_destination": "2000-01-01",
    "price": 5000,
    "start_date": "2024-12-01",
    "end_date": "2024-12-04"
  },
  {
    "title": "The Great Fire of London",
    "description": "Do you want to travel to the time of the Great Fire of London? This is your chance!",
    "place": "London",
    "date_of_destination": "1666-09-02",
    "price": 3000,
    "start_date": "2025-09-02",
    "end_date": "2025-09-05"
  }
]
```
