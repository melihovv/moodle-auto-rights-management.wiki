# Definitions
A role is an identifier of the user's status in some context. For example:  
Teacher, Student and Forum moderator are examples of roles.

A capability is a description of some particular Moodle feature. Capabilities  
are associated with roles. For example, mod/forum:replypost is a capability.

A permission is some value that is assigned for a capability for a particular  
role. For example, allow or prevent.

A context is a "space" in the Moodle, such as courses, activity modules, blocks  
etc.

# List of contexts
| CONTEXT NAME      | CONTEXT AREA       | CONTEXTLEVEL |
|-------------------|--------------------|--------------|
| CONTEXT_SYSTEM    | the whole site     | 10           |
| CONTEXT_USER      | another user       | 30           |
| CONTEXT_COURSECAT | a course category  | 40           |
| CONTEXT_COURSE    | a course           | 50           |
| CONTEXT_MODULE    | an activity module | 70           |
| CONTEXT_BLOCK     | a block            | 80           |

# Capabilities

Capabilities can have the following permissions.

| Permission name | Value |
|-----------------|-------|
| CAP_INHERIT     |     0 |  
| CAP_ALLOW       |     1 |
| CAP_PREVENT     |    -1 |
| CAP_PROHIBIT    | -1000 |

If no permission is defined, then the capability permission is inherited from a  
context that is more general than the current context. If we define different  
permission values for the same capability in different contexts, we say that we  
are overriding the capability in the more specific context.

## Capability conflicts

If we set a PROHIBIT on a capability, it means that the capability cannot be  
overridden and will ALWAYS have a permission of prevent (deny). Prohibit always  
wins. For example, Jeff has a naughty student role that prohibits him from  
postings in any forums (for the whole site), but he's also assigned a  
facilitator role in "Science forum" in the course Science and Math 101. Since  
prohibit always wins, Jeff is unable to post in "Science forum".

1.9(?)  
Allow and prevent will cancel each other out if set for the same capability at  
the same context level. If this happens, we refer to the previous context  
level to determine the permission for the capability.

## Permission evaluation algorithm

1. find all roles with given capability used in definition or override
2. evaluate permissions in given context for each role separately (going  
from bottom to top in context tree, first found wins unless there is a   
CAP_PROHIBIT on any level above)
3. user has capability if he/she has at least one role which evaluated to  
CAP_ALLOW and at the same time no role which was evaluated to CAP_PROHIBIT

![image](https://user-images.githubusercontent.com/8608721/32138706-3050ebc6-bc40-11e7-94c9-94c508e5a06b.png)

# Access API
```php
function get_context_instance($contextlevel, $instance = 0, $strictness = IGNORE_MISSING);
function get_context_instance_by_id($id, $strictness = IGNORE_MISSING);
function has_capability($capability, context $context, $user = null, $doanything = true);
```

## Example
```php
$context = context_module::instance($cm->id);
has_capability('mod/folder:managefiles', $context);
```