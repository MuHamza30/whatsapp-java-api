
# Date Time

## Structure

`DateTime`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FallbackValue` | `String` | Required | - | String getFallbackValue() | setFallbackValue(String fallbackValue) |
| `DayOfWeek` | `int` | Required | - | int getDayOfWeek() | setDayOfWeek(int dayOfWeek) |
| `Year` | `int` | Required | - | int getYear() | setYear(int year) |
| `Month` | `int` | Required | - | int getMonth() | setMonth(int month) |
| `DayOfMonth` | `int` | Required | - | int getDayOfMonth() | setDayOfMonth(int dayOfMonth) |
| `Hour` | `int` | Required | - | int getHour() | setHour(int hour) |
| `Minute` | `int` | Required | - | int getMinute() | setMinute(int minute) |
| `Calendar` | `String` | Required | - | String getCalendar() | setCalendar(String calendar) |

## Example (as JSON)

```json
{
  "fallback_value": "February 25, 1977",
  "day_of_week": 5,
  "year": 1977,
  "month": 2,
  "day_of_month": 25,
  "hour": 15,
  "minute": 33,
  "calendar": "GREGORIAN"
}
```

