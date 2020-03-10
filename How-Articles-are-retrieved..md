## Disclaimer
The code shown here is pseudocode in C. It is just written for better understanding the INN software internals.

## How INN retrieves an article using its message-id.

A client requests an article sending `ARTICLE <some-message-id-1832984392@some.usenet-host.tld>`.

INN will do (Simplistic version)
```C
// At request time.
/*                       Except, that this is not a literal. */
char *msg_id = "<some-message-id-1832984392@some.usenet-host.tld>";

TOKEN token;
ARTHANDLE *ARThandle;

if(!HISlookup(History, msg_id, NULL, NULL, NULL, &token)
    SEND_ERROR_AND_RETURN();

ARThandle = SMretrieve(token, RETR_ALL);
if(ARThandle == NULL)
    SEND_ERROR_AND_RETURN();

SEND_ARTICLE(ARThandle);
```
![Figure: Retrieving Article by MsgID](article-msgid.svg)

### Use of caches.
In addition to the history-database, INN implements a message-id cache.
If the article body is requested doing either `BODY` or `ARTICLE`, the cache-entry
is deleted at the time it is read. The cache is being populated during
an `OVER`/`XOVER` or `HDR`/`XHDR` command.

```C
// At request time.

/*                       Except, that this is not a literal. */
char *msg_id = "<some-message-id-1832984392@some.usenet-host.tld>";

/* This boolean is
 *        - true for ARTICLE and BODY,
 *        - false for HEAD and STAT.
 */
bool final = ...;

TOKEN token;
ARTHANDLE *ARThandle;

token = cache_get(HashMessageID(msg_id), final);
if(token.type == TOKEN_EMPTY)
    if(!HISlookup(History, msg_id, NULL, NULL, NULL, &token)
        SEND_ERROR_AND_RETURN();

ARThandle = SMretrieve(token, RETR_ALL);
if(ARThandle == NULL)
    SEND_ERROR_AND_RETURN();

SEND_ARTICLE(ARThandle);
```

## How INN retrieves an article using its number.

* A client first selects a newsgroup sending `GROUP some.news.group.flonk`.
* Then, the client selects an article sending `ARTICLE 238`.

INN will do
```C
// during "GROUP some.news.group.flonk"
char* GRPcur = "some.news.group.flonk";

// when selecting the article.
ARTNUM artnum = 238;

TOKEN token;
ARTHANDLE *ARThandle;

if(!OVgetartinfo(GRPcur, artnum, &token))
    SEND_ERROR_AND_RETURN();

ARThandle = SMretrieve(token, RETR_ALL);
if(ARThandle == NULL)
    SEND_ERROR_AND_RETURN();

SEND_ARTICLE(ARThandle);
```
![Figure: Retrieving Article by Number](article-artnum.svg)

