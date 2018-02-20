<details>
<summary>How do I get the current time?</summary>
<p>
Just like in real life, if you want to know what time it is, you need a clock.

Chronology provides a `Clock` object that has a notion of what "now" is. You can create as many clocks as you want, but by default you're _probably_ going to want `Clock.system`. The system clock will return values that match what's shown in your device's status/menu bar.

You can also create your own `Clocks`. If you build your code in a way that accepts a `Clock` in order to know what to do, it makes it extremely easy to test what happens in your code at different times of the day/month/year/etc. Just provide a different `Clock`.

In order to get current time from a `Clock`, you can use one of the various `this*()` methods:

```
let clock: Clock = ...
let today = clock.thisDay() // value has era, year, month, and day components
let thisYear = clock.thisYear() // value has era and year components
let now = clock.thisInstant() // value is an "Instant" and has no defined components
```
</p>
</details>

<details>
<summary>What is an "Instant"?</summary>
<p>
An `Instant` represents a single point in time that exists independently of any calendaring system. When understanding `Instants`, it's helpful to think about telephones. If you're in New York City and you call your friend in Tokyo, then you're both talking at the same `Instant`, even though for one of you it might be morning, and for the other it might be evening.
</p>
</details>

<details>
<summary>Why are there so many types in Chronology?</summary>
<p>
There are a _lot_ of types in Chronology. There are dozens of concrete `struct` types (`Era`, `Year`, `YearMonth`, `YearMonthDay`, `YearMonthDayHour`, ...) and accompanying protocols.

These exist because dates and times are fundamentally complicated. There are lots of ways that manipulating dates and times can go wrong. As a simple example, there's nothing stopping you from performing a calculation in Foundation that is "add 42 seconds to the year 2018". However, such a calculation doesn't make sense and doesn't match our expectations of how we expect time measurements to work.

Chronology solves this problem by using an extremely descriptive type system and the Swift compiler to help guide you down the path of correct calculations, without getting in your way. It's the goal of Chronology that, ideally, you rarely notice the underlying types at all. If you do come across situations where using it does not match your expectations, please [report it](/davedelong/Chronology/issues).
</p>
</details>