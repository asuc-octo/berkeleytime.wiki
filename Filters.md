*Important: this information is outdated.*

Calscope uses "filters" as an abstraction to group courses. Users can select filters and the courses will update in front of them in real time. Filters also display at the top of the frontend as "breadcrumbs" and can be searched using the "Search for a filter" tab.

***
# Backend

On the Django backend, filters are represented by the Filter model (in courses/models.py). Filter models have three properties in addition to their auto-assigned ID: `kind`, `value`, and `identification_key`.

The `kind` of the filter is a string representing the classification of filter that the filter is: e.g. department, L&S Requirement, Topic, etc. The current kinds of filters are: `ls_req`, `univ_req`, `favorite`, `department`.

The `value` of the filter is what will be shown to the user eventually on the frontend. For example, a filter may have a kind of "dept" and a value of "Computer Science".

It is sometimes easier to refer to filter models via their auto-assigned ID, and sometimes more convenient to reference them using a string. This string is called the `identification_key`, and each must be unique. Identification keys are useful on the frontend for referring to a specific filter without having to retrieve its ID from the database.

## Initializing filters

courses/models.py includes a function called `initialize_filters` which inserts all the filters into the database. Department filters are generated using a sorted set of `CatalogEntry` department values, and others are hard-coded into a tuple.

## How filters are used to filter courses

A view (/courses/filter/<filter_ids>/) called `filter` is defined in courses/views.py to retrieve a JSON object of courses from the server given a list of filter ids. This is done in a pretty tricky matter. Filter IDs are passed to the url in the form 1&2&3, and this string is split by &'s. `get_query_of_classes` (courses/views.py) is then called, and passed two parameters: the list of filter IDs, which are at this point string digits, and `user`, which is a `User` object if a user is logged in and `None` otherwise.

`get_query_of_classes` uses Django `Q` objects to define AND and OR relationships between filters and eventually returns a list of `CatalogEntry` objects. Then `render_course_list_to_dict` takes that list of objects and converts them to a JSON object, which is a dictionary in which the keys are strings representing the department name (e.g. 'Computer Science') and the values are two-tuples whose values in turn are strings representing the course number (e.g. '61A') and auto-assigned ID (e.g. 2371). This dictionary is converted to JSON and written to the HTTP response from /courses/filter/<filter_ids>/, where the frontend receives and interprets it.