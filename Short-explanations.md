# 3 Ways How clients request articles

```
RFC-3977    6.2.   Retrieval of Articles and Article Sections

   The ARTICLE, BODY, HEAD, and STAT commands are very similar.  They
   differ only in the parts of the article that are presented to the
   client and in the successful response code. ....

6.2.1 ARTICLE
   Syntax
     ARTICLE message-id
     ARTICLE number
     ARTICLE
...
   Parameters
     number        Requested article number
     n             Returned article number
     message-id    Article message-id
```

**Case 1:** The client request an article specifying the **Message-ID**.

```
ARTICLE <some-message-id-1832984392@some.usenet-host.tld>
```

**Case 2:** The client requests an article specifying the **Article-Number** after selecting the containing **Newsgroup**.

```
GROUP some.news.group.flonk
ARTICLE 238
```

**Case 3:** The client requests an article without specifying anything.

```
GROUP some.news.group.flonk
NEXT
NEXT
NEXT
ARTICLE
```

