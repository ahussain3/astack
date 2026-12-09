# Marshal types at the interface

Keep the service core strongly typed. Parse, validate, and convert external values
at the interface boundary as soon as they enter the system.

For example, convert an HTTP request string to a validated `UserId` before calling
core logic. Do not pass untyped strings through the service when the domain requires
a `UserId`. Convert typed domain values back to transport shapes only when they
leave the boundary.
