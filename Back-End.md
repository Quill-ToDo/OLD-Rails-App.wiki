# Back-End
## Model Design
### User
*Generated through Devise*
| Column | Type | 
|-|-|
| email | ? |
| created_at | datetime |
| updated_at | datetime |


Use Devise for authentication, should do a before action to make sure user is authenticated from application controller
* [Wiki](https://rubydoc.info/github/heartcombo/devise/)
* [Github](https://github.com/heartcombo/devise#getting-started)

> Need to change root to: to the home after we make the task model. Also, note that by default after log in/registration it redirects to root, but [this can be overridden.](https://github.com/heartcombo/devise#getting-started)

### Task

| Column | Type | Required? | Implemented? |
|-|-|-|-|
| title | string | ⭐ | ✔ |
| description | text | | ✔ |
| start | datetime | | ✔ |
| due | datetime | ⭐ | ✔ |
| user | primary_key | ⭐ | |
| subtasks | primary_key | | |
| tags | primary_key | | |
| repeat | boolean | | |
| repeat_pattern | string | | |

All tasks have a title, due date, and user, with other optional values.

* Three task views: index to hold partials, list view, calendar view
* Partials are indicated by a “_” in front of the file name, render like shown in the picture
* Don’t worry about model associations for now, should be easy to add later

### Tag
TODO

## Outside Resources
### Autocomplete
https://github.com/twitter/typeahead.js/

### Calendar
Calendar Integration with Google Calendar
https://github.com/icalendar/icalendar to parse calendar ics file and extract events
https://landonmarder.com/posts/2014/06/04/google-cal-rails/ Adding an event into Google Calendar
APIs to add calendar functionality:
* Kendo UI
* Calendarize
* iCalendar
* jQuery UI
* Webix