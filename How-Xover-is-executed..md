## Disclaimer
The code shown here is pseudocode in C. It is just written for better understanding the INN software internals.

## `(X)OVER` using Message-ID

`OVER <some-message-id-1832984392@some.usenet-host.tld>`

This is not supported by INN. INN will send `503 Overview by message-ID unsupported`.

See [here](https://github.com/a-mail-group/inn-2.6/blob/master/nnrpd/article.c#L937).
```C
    if (mid && !xover) {
        /* FIXME:  We still do not support OVER MSGID, sorry! */
        Reply("%d Overview by message-ID unsupported\r\n", NNTP_ERR_UNAVAILABLE);
        return;
    }
```

## `(X)OVER` using Message-ID

`OVER 10-700`

INN will essentially do:

```C
void   *handle;
ARTNUM artnum;
char   *data;
int    len;
TOKEN  token;

if ((handle = (void *)OVopensearch(GRPcur, rangeLow, rangeHigh)) == NULL)
    SEND_ERROR_AND_RETURN();

send("224 Overview information follows (multi-line)\r\n");

while (OVsearch(handle, &artnum, &data, &len, &token, NULL)) {
    // Send the data.
    send(data,strlen(data)-1);
}

send(".\r\n");
OVclosesearch(handle);
```

In addition to simply looping over the overview-database, INN will perform further
processing: it uses the `cace_add()`-function to stash the storage-token in the
message-id cache, to speed up a later retrieval of the articles using the message-id.

```C
void   *handle;
ARTNUM artnum;
char   *data, *r;
int    len;
TOKEN  token;

if ((handle = (void *)OVopensearch(GRPcur, rangeLow, rangeHigh)) == NULL)
    SEND_ERROR_AND_RETURN();

send("224 Overview information follows (multi-line)\r\n");

while (OVsearch(handle, &artnum, &data, &len, &token, NULL)) {
    /* Populate the Message-ID cache. */
    r = find_message_id(data);
    if(r) {
       cace_add(HashMessageId(r),token);
       free(r);
    }
    
    // Send the data.
    send(data,strlen(data)-1);
}

send(".\r\n");
OVclosesearch(handle);
```

