## Disclaimer
The code shown here is pseudocode in C. It is just written for better understanding the INN software internals.

## How INN retrieves an article using its message-id.

A client requests an article sending `ARTICLE <some-message-id-1832984392@some.usenet-host.tld>`.

INN will do
```C
// Ahead of time
struct history *History = ...;

// At request time.
char *msg_id = "<some-message-id-1832984392@some.usenet-host.tld>"; // except, that it's not a literal.

TOKEN token;
ARTHANDLE *ARThandle;

if(!HISlookup(History, msg_id, NULL, NULL, NULL, TOKEN &token)
    SEND_ERROR_AND_RETURN();

ARThandle = SMretrieve(token, RETR_ALL);
if(ARThandle == NULL)
    SEND_ERROR_AND_RETURN();

SEND_ARTICLE(ARThandle);
```

