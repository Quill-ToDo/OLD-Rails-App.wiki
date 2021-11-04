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

## Testing
We use Capybara for testing and the Selenium webdriver for tests using Javascript. To specify that a test uses JS, include `js: true` as seen in the example:

```Ruby
it "should list the article titles on the index", js: true do
  @articles.each do |article|
    page.should have_link(article.title)
  end
end
```

To specify that a collection of tests use Js: 
Create a describe block that contains the examples that need JavaScript. Add a before-all block like this:

```Ruby
before(:all) do
  Capybara.current_driver = :selenium
end
```
Put your examples after the before block.
Add an after-all block like this:

```Ruby
after(:all) do
  Capybara.use_default_driver
end
```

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

