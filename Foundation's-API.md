Foundation has an extremely powerful date and time API that manifests via `Calendar`, `Date`, and `DateComponents` (in addition to the various formatters). This API is backed by the ICU library, which implements the actual logic.

On the surface, the simple API seems incredibly appealing: three classes implies there's not much to understand. Unfortunately, the minimal API leads to a large amount of ambiguity and incorrect usage.

## Calendar values are not instantaneous

In this author's opinion, the largest error in the Foundation API is the use of `Date` to describe calendar values. Based on its implementation (a `TimeInterval` offset from a known epoch), we realize that `Date` is technically an instantaneous point on the universe's temporal dimension.

Unfortunately, *no calendar actually wants a value like that*. No calendar value, even down to the nanosecond level, wants such high precision. This means that a `Date` is *too* precise. Being an instantaneous point in time means that it cannot accurately represent larger values, like a second, hour, day, month, or year.

In short, calendar values are *never* points in time. Calendar values are *ranges* that contain these instantaneous points. However, Foundation does not have a way to describe and manipulate calendar values in this way, even though this is how we think of them.

## `Date` is poorly named

A common refrain among experienced calendar coders is that "`Date` is an instantaneous point in time". As previously stated, it is a point on the temporal axis. However, because it is called a "date", we often get confused and think it represents a calendar value (such as a day, month, year, or even a nanosecond). This leads to inexperienced developers doing terrible things like manually adding and subtracting timezone offsets in order to "convert" a date from one timezone to another.

`Date` should be called something like `Moment` or `Instant` (Chronology opts for the latter). By avoiding calendar nomenclature ("date"), we avoid the confusion that an `Instant` has anything to do with whatever systems humans have invented to artificially segment the flow of time.

## `DateComponents` is ambiguous

`DateComponents` is basically a bucket to store an `Int` value correlated to a known calendar unit. However, its functionality is overloaded and leads to ambiguity.

    let fiveMonths = DateComponents(month: 5)
    let may = DateComponents(month: 5)

`DateComponents` is used to express both the idea of the calendrical components of a value and _also_ an *interval* between two values. Because of this, you can take the components of a date (example: May 18th, 2018) and _add_ them to another value (an interval of 2018 years, 5 months, and 18 days).

This sort of ambiguity is undesirable.

## Foundation allows nonsensical mutations

Foundation's API makes it trivial to perform incorrect operations on calendar values. There is no API, for example, to create a value that represents "May 2018". I can create a `DateComponents` of `(year: 2018, month: 5)`, but we've already seen how that is technically ambiguous.

However, with this value, I can do things like add three seconds to it. If `DateComponents` is an interval, then this is OK: an interval of 2018 years, 5 months, and 3 seconds is a legitimate interval. But if this value represents the components of a calendar value, then adding 3 seconds to it is nonsensical: "May 2018 and 3 seconds" doesn't mean anything and will lead to ambiguous behavior, since Foundation will happily allow it to happen.

## Foundation treats synthetic units as equivalent to formal units

All calendars in use by humans define values comprised of 8 fundamental units:

1. The era (CE and BCE in the Gregorian calendar, for example)
2. The year of the era (2018, for example)
3. The month of the year ("May")
4. The day of the month ("18")
5. The hour of the day ("13")
6. The minute of the hour ("42")
7. The second of the minute ("17")
8. The sub-second precision (...)

There are, of course, other ways to express the position of a calendar value (such as the ordinal day of the year, or the number of days since a definitive epoch, etc). But this division in to 8 units is the generally accepted "standard" for measuring dates and time.

Notice, however, that "week" and "quarter" are nowhere in this list. This is because weeks and quarters are "synthetic" units: they're useful values, but are not directly required in order to locate a value. They are an abstraction built on top of these values.

Unfortunately, Foundation places the `weekOfMonth`, `weekOfYear`, `weekday`, `quarter`, and `yearForWeekOfYear` units at the same priority as the 8 fundamental units, by declaring them all as cases of the same enum (`Calendar.Component`). This leads to ambiguity as to what is actually required in order to properly manipulate calendar values, and especially the classic "year vs year-for-week-of-year" problem that developers fall in to when attempting to format dates.