```@using BlazorCalendar
@using BlazorCalendar.Models

<AnnualCalendar FirstDate="today" Months="months"  TasksList="TasksList.ToArray()" />

@code{
	private DateTime today = DateTime.Today;  
	private int months = 12;
	private List<Tasks> TasksList;

	protected override void OnInitialized()
	{
		TasksList = new()
		{
			new Tasks { ID = 1, DateStart = today.AddDays(8), DateEnd = today.AddDays(8), Code = "CP", Color = "#19C319", Caption = "Lorem ipsum dolor sit amet" },
			new Tasks { ID = 2, DateStart = today.AddDays(50), DateEnd = today.AddDays(52), Code = "DEV", Color = "#FFD800", Comment="on Teams template", Caption = "Fusce quis purus eu ante" },
			new Tasks { ID = 3, DateStart = today.AddDays(62), DateEnd = today.AddDays(62), Code = "DEV", Color = "#FFD800" },`
			new Tasks { ID = 4, DateStart = today.AddDays(62), DateEnd = today.AddDays(62), Code = "FORM", Color = "#FFC3FF", Caption = "Ut sit amet turpis eget" } ,
			new Tasks { ID = 5, DateStart = today.AddDays(73).AddHours(8), DateEnd = today.AddDays(73).AddHours(9), Code = "MEETING", Color = "#2DD7D7", Comment="Julien's test" }
		};
	}
}
```

## Parameters

**TasksList :** (List<BlazorCalendar.Models.Tasks>) nullable

```
public class Tasks
{
    public int ID { get; set; }
    public DateTime DateStart { get; set; }
    public DateTime DateEnd { get; set; }
    public string Code { get; set; }
    public string Caption { get; set; }
    public string Color { get; set; }
    public string ForeColor { get; set; }
    public string Comment { get; set; }
}
```

| Property | Description |
| --------------- | --------------- |
| **ID** | unique ID |
|**Code** |  user coding |
|**Caption**|  longer text |
|**Color**|  backgroundcolor in Hexa format |
|**ForeColor**|  font color in Hexa format |
|**Comment**|  comment that will appear in the tooltip |


***


**FirstDate :** (DateTime) First column

**Months :** (int) Number of column

**Style :** (string) User styles, applied on top of the component's own classes and styles.

**Class :** (string) User class names, separated by space.

**WeekDaysColor :** (string) default :"#FFF" background color of empty days

**SaturdayColor :** (string) default :"#DBE4F2" Saturday background color

**SundayColor :** (string) default :"#DBE4F2" Sundybackground color