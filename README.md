#  Event Organizer (WPF)

![Preview](./assets/screenshot.jpg)

A desktop application for Windows built with C# and WPF following the MVVM architecture pattern to organize, track, and manage local events.

---

## How to Run

Ensure you have the [.NET SDK](https://dotnet.microsoft.com/download) installed on Windows.

```bash
dotnet run
```

## Features
- Tab Filtering: Easily filter events by Upcoming (date >= today), History (attended events), or view All.
- Live Search & Category Filter: Filter events by title, description, or assigned categories
- Custom Sorting: Dynamic sorting by event date or title (alphabetical) in ascending or descending order.
- Interactive Form & Validation: Built-in validation (INotifyDataErrorInfo) for adding new events cleanly with auto-reset capabilities.
- JSON Data Persistence: Automatically saves and loads your event collection locally via JsonEventRepository.
- Event Status & Details: Toggle event attendance status (IsAttended) and inspect event details in a dedicated dialog window.
