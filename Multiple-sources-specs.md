## Description 
In detective.io contributing formulars, every entity field can be sourced to a single URL. 

![Imgur](http://i.imgur.com/7PwkUaV.png)

We would like to enhance this feature in order to be able to:

- add multiple sources on every field 
- add non-URL sources (like book reference for instance)


## Mockup(s)

## Intervention plan
1. Change `detective.topcis.common.models.FieldSource` data modeling
  - delete `url` model attribute 
  - add a `source` generic text attribute 

2. Reflect these changes on API
  - `detective.individual.IndividualResource.get_patch` method [is using][source_url_usage] previous `url` model attribute.
 
3. Reflect these changes on Front-End
  - change type of source input in [contributing template][topics_contribute]


[source_url_usage]: https://github.com/jplusplus/detective.io/blob/master/app/detective/individual.py#L466
[topics_contribute]: https://github.com/jplusplus/detective.io/blob/master/app/detective/templates/partials/topic.contribute.dj.html#L312