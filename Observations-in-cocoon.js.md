## Add Fields functionality

`$(document).on('click', '.add_fields', function(e) {`

* Believe this fires each time a "Add Field" is called - which might allow optimizations of layout
* `regexP_braced` & `regexp_underscord` are also called together
* `regexP_braced` & `regexp_underscord` also called multiple times (3)
  * first in var $this there is a call to `new_content.replace` (56 &57)
  * new_content == content (62 & 63)
  * post if (from above) (67 & 68)
  * while(count) (75 & 76)

First run of the `regexP_braced` & `regexp_underscord` is singular & second run is pluralized.

## Second step *skip*

These could easily be one method with two arguments
```
  var newcontent_braced = function(id) {
    return '[' + id + ']$1';
  }

  var newcontent_underscord = function(id) {
    return '_' + id + '_$1';
  }
```

## Flow Pattern 

`$(document).on('click', '.add_fields'`

Replace raw `.replace` should only be 2 instances called 

At the very list new_id(id) can be wrapped into the call 2nd argument call for replace