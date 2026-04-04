
**API-Reference.md**
```markdown
# API Reference

## CalendarBase Properties

All calendar views inherit from `CalendarBase` and support these common parameters:

### Styling

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Class` | string | - | Additional CSS classes |
| `Style` | string | - | Additional inline styles |
| `HeaderStyle` | string | - | Header-specific styles |
| `WeekDaysColor` | string | `#FFF` | Weekday background color |
| `SaturdayColor` | string | `#ECF4FD` | Saturday background color |
| `SundayColor` | string | `#DBE7F8` | Sunday background color |
| `DisabledDayColor` | string | `#f4f6f7` | Disabled day background color |
| `FontColor` | string | `#6d7377` | Text color |

### Functionality

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Draggable` | bool | false | Enable drag & drop for tasks |
| `HighlightedPeriods` | HighlightedPeriod[] | null | Array of highlighted periods |

## AnnualView Properties

### Specific to AnnualView

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `FirstDate` | DateTime | Today | Start date for calendar display |
| `Months` | int | 11 | Number of months to display |
| `TasksList` | Tasks[] | null | Array of tasks to display |
| `PriorityDisplay` | PriorityLabel | Code | Display task code or caption |
| `HighlightToday` | bool | false | Highlight current day with border |

### Events

| Event | Parameter | Description |
|-------|-----------|-------------|
| `TaskClick` | ClickTaskParameter | Fired when clicking a task |
| `EmptyDayClick` | ClickEmptyDayParameter | Fired when clicking an empty day |
| `DragStart` | DragDropParameter | Fired when starting drag |
| `DropTask` | DragDropParameter | Fired when dropping a task |
| `HeaderClick` | DateTime | Fired when clicking month header |

## HighlightedPeriod Class

```csharp
public sealed class HighlightedPeriod
{
    public DateTime DateStart { get; set; }
    public DateTime? DateEnd { get; set; }
    public string BackgroundColor { get; set; }
    public string? FontColor { get; set; }
    public string? Label { get; set; }
    public string Icon { get; set; } = "📌";
    public RecurrenceType RecurrenceType { get; set; } = RecurrenceType.None;
    public DateTime? RecurrenceEndDate { get; set; }
    
    public bool ContainsDate(DateTime day);
    public bool IsSingleDay { get; }
}