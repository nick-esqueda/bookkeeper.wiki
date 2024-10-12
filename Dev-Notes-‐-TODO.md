# TODO NOW

book tags (summer, scary, etc)

- modify Book APIs/tests to include book tag info

  - need to modify the POST /book API to include bookTagIds that you want to have the book associated with.

  - on the UI, user can add multiple tags to a form field while creating a book.

  - will also be the same when editing the book.

- implement pagination for GET /tags

- implement search for GET /tags

- frontend

BUG: on cookbooks page, last item in page 0 is getting sent again as 1st item on page 1??

BUG: Add Book button not aligned now after collapseOnClick nav changes

mobile UI: clicking add book button should close the navbar menu

replace favicon

health check endpoint

store application logs


# BACKLOG

fix screen shifting when searching

- happens when search results go from >=2 rows down to 1 row

restructure UI components: pages should not load data (useEffect)

- should provide structure only.

- components that need that data should fetch it.

! trim inputs on UI - don't allow whitespace for a non-nullable field

! trim input on backend before persisting

styles: color scheme, background, etc

- navbar color: pink? gradient pink to green?

handle 404s on UI

handle 400s on UI

backend test: updated_at value gets updated by jpa

remove id from seed inesrt statements

can DTOs be records??

use interceptor to convert "" to null for filters

remove state.loading = false from reducer actions. already dispatching this in thunk actions.

? exclude books with null edition when sorting by edition?

book page updatedAt to utils file

react-bootstrap alerts for successful CRUD operations and errors

"recently read" badge on book card if readStatus updated to Read within past week

window.scrollTo() top when leaving the book search and category pages

"recent edits" page - see a history of what book changes were made

- ex. "Mar 5, 12:52 - Updated comments to '...'", "Apr 10, 2:00 - Deleted book '...'"

send totalBookCount and readBookCount in getCategories response (for EACH category in list)

- may require custom SQL

- remember to modify reducer after done

bookCategory "totalBookCount" etc. showing up in Book response (because sending BookCategory with it)

- exclude this from DTO somehow

use different collation/char set - book categories "name" column.

`2024-06-19T04:42:12.454Z  WARN 1 --- [lacey-bees-book-inventory-api] [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : DB: 'utf8mb3_bin' is a collation of the deprecated character set UTF8MB3. Please consider using UTF8MB4 with an appropriate collation instead. (SQL State: HY000 - Error Code: 3778)`

bug:
```
page1: 55, 25, 68,
page2:             68, 71, 35...
full:  55, 25, 52, 68, 71, 35
52 and 68 have the same title
```