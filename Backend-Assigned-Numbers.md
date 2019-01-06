Backends have a machine name, three `u8` integers, often represented in dotted form, like `123.45.6`, that identify and categorise the backend.

### Spec

- the first int is the class. Values 0-9 and 128-255 are reserved. 127 is for development.
   10 is for private "individual" use. 100 is for private "organisational" use. 101-126 is
   the "free use" public zone. 11-99 is the assignable zone:
   + 20 is for backends that interact directly (or almost) with a kernel for their operation;
   + 30 is for backends that poll filesystems;
   + 35 is for backends that leverage filesystem facilities without polling;
   + 40 is for backends that interface with non-kernel system services;
   + 42 is for backends that use non-system non-kernel local services;
   + 45 is for backends that use remote services;

 - the second int is the purpose. Values 0 and 255 are reserved. Outside of public and
   assignable zones, there are no further restrictions. In the zones: 1-9 is general purpose,
   10-19 is specialised by events, 20-29 is specialised by filesystem or medium, 30 is other.

 - the third int is the individual. Values 0 and 255 are reserved, no other restriction.

### Guide

#### For development

Use `127.1.1`. If that conflicts, increase the last number as needed.

#### For third-parties releasing backends publicly

Pick a number in the 101-126 "free use" range, or open an issue requesting assignment.

#### For third-parties releasing backends privately

Use class 100: organisation private range.

#### For people using custom backends only themselves

Use class 10: individual private range.

### Assigned numbers

| Machine name | Human name* |  Class  |  Purpose  |
|:-------------|:------------|:-------:|:---------:|
|    20.1.1    |  `inotify`  | Kernel  | General   |
|    20.1.2    |  `kqueue`   | Kernel  | General   |
|    20.1.3    | `windows readdirectorychanges` | Kernel | General |
|    30.1.1    |  `polling`  | Filesystem Polling | General |
|    42.1.1    | `notify daemon via unix`  | Local service | General |
|    45.1.1    | `notify daemon via tcp`  | Remote service | General |

\* Human name at time of assignment. May change at any time, do not rely on it beyond debugging.