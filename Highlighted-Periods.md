# Highlighted Periods

Mark specific dates or date ranges with custom background colors and icons.

## Use Cases

- 🎄 Holidays (Christmas, New Year, etc.)
- 🎂 Birthdays & Anniversaries
- 🧳 Vacations & Time Off
- 📊 Project timelines
- 📅 Important events
- 💼 Recurring meetings

## Basic Usage

### Single Day

```csharp
new HighlightedPeriod 
{ 
    DateStart = new DateTime(2026, 04, 14),
    BackgroundColor = "#FFD700",
    Label = "Birthday",
    Icon = "🎂"
}