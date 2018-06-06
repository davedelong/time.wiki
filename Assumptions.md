Chronology makes a fair number of assumptions in its implementation, such as:

- The point of reference is located on a body with a reasonably regular orbit
- The body is not experiencing extreme time dilation
- The calendar used has a notion of years, months, days, hours, minutes, and seconds
- Months are always shorter than years, days are always shorter than months, etc
  - as a result of this, Chronology would not accurately work for a [Mercurian calendar](https://en.wikipedia.org/wiki/Mercury_%28planet%29)
- Every calendar unit (year, month, day, etc) has at least one instance of a smaller contained unit
  - Example: every year has at least one month, every month at least one day, every day at least one hour...