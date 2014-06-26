## Description 
In Detective.io contributing forms, every entity field can be sourced to a single URL. 

![Imgur](http://i.imgur.com/7PwkUaV.png)

We would like to enhance this feature in order to be able to:

- add multiple sources on every field 
- add non-URL sources (like book reference for instance)

## Design & UX
In order to keep a good user experience we want this feature to be a breeze to use by avoiding user clicks & loading. 
We can inspire ourselves from the basic [TodoMVC sample][todo_sample] which propose a really simple interface to edit a list.  
We can also look at [Google Keep][gkeep] TODO list system which propose a really nice list item adding/deletion mechanism. 
You can check mockups & behavior on [this mockups][moqups_dio]


## Intervention plan
1. Change `detective.topcis.common.models.FieldSource` data modeling
  - delete `url` model attribute 
  - add a `source` generic text attribute 

2. Reflect these changes on API
  - `detective.individual.IndividualResource.get_patch` method [is using][source_url_usage] previous `url` model attribute.
 
3. Reflect these changes on Front-End
  - change type of source input in [contributing template][topics_contribute] ```<input type="url"/>``` should become ```<input type="text"/>```
  - edit usages of `url` sources' attributes in order to have a single way of accessing sources' values (without url).
  - change "Add source" and "Edit source" to "Add sources" and "Edit sources"
  - change placeholder to "link to source" (assuming users will put plain text when they want to)

4. Add url detection on front-end when displaying (not editing) sources
   > In order to display a link when necessary (i.e when a source item is an URL). 

[source_url_usage]: https://github.com/jplusplus/detective.io/blob/master/app/detective/individual.py#L466
[topics_contribute]: https://github.com/jplusplus/detective.io/blob/master/app/detective/templates/partials/topic.contribute.dj.html#L312

[todo_sample]: http://todomvc.com/architecture-examples/angularjs/#/
[moqups_dio]: https://moqups.com/pbellon/FHRENC3a
[gkeep]: https://keep.google.com/
### UX suggestion (NKB)

On click on "Add sources", the behavior remains as is now. On focus on the first field, a second, empty field appears right below the first one, and the form .add-source-form expands accordingly downwards. On focus on the second field, a third field appears, etc.