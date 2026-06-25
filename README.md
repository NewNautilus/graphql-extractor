[Graphql Extractor](https://apify.com/jupri/graphql-extractor?fpr=data)

# Welcome to GraphQL Extractor

![dont be sad readme is here](https://images.apifyusercontent.com/dnwgA8DF0Cb90q8FRY3JN3pV9GcfxX5z_IaY8PUb1YI/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL0p1cHJpR0gvcmVzb3VyY2VzL21haW4vY2F0cy9jYXRmcmFtZS5wbmc.webp)

## 🕸️ About GRAPHQL

![enter image description here](https://images.apifyusercontent.com/7p71l_eDXejh5SmH6m4YlembezoQt_2OFmhF2zim56s/w:1800/cb:1/aHR0cHM6Ly93d3cuZ3Jhdml0ZWUuaW8vaHViZnMvZ3JhcGhxbC5wbmc.webp)

**GraphQL**  is a data  [query](https://en.wikipedia.org/wiki/Query_language)  and  [manipulation](https://en.wikipedia.org/wiki/Data_manipulation_language)  language for  [APIs](https://en.wikipedia.org/wiki/API)  that allows a  [client](https://en.wikipedia.org/wiki/Client%E2%80%93server_model)  to specify what data it needs ("[declarative](https://en.wikipedia.org/wiki/Declarative_programming)  data fetching"). A GraphQL server can fetch data from separate sources for a single client query and present the results in a unified  [graph](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)).[[2]](https://en.wikipedia.org/wiki/GraphQL#cite_note-2)  It is not tied to any specific  [database](https://en.wikipedia.org/wiki/Database)  or storage engine.

## 🕸️ About This Actor

Trying to be Universal **GraphQL** Scraper Actor

Web scraping is so much easier now, thanks to **GraphQL**. It’s like you ask websites for data, and they just serve it up on a silver platter, no fuss. Honestly, it's made scraping feel less like a chore and more like a friendly chat with the internet. Now, here's hoping Amazon.com jumps on the **GraphQL** bandwagon soon—fingers crossed!

![enter image description here](https://images.apifyusercontent.com/5GjgR2wChxMJT9IZHzl1Xhh-DsnuwqqcNPKoMZpwqC8/w:1800/cb:1/aHR0cHM6Ly9pbWFnZS5zaHV0dGVyc3RvY2suY29tL2ltYWdlLXZlY3Rvci92ZWN0b3ItaWxsdXN0cmF0aW9uLXVuZGVyLWNvbnN0cnVjdGlvbi1zaWduLTI2MG53LTE2NjUwODQyNTAuanBn.webp)

## 🕸️ Examples (Use Cases)

### Example #1: `https://apify.hashnode.dev`

Scraping blogs from	 [https://apify.hashnode.dev](https://apify.hashnode.dev)

#### URL :

```
https://apify.hashnode.dev/api/graphql
```

#### Command :

```
query ($host: String!, $after: String, $first: Int!, $filter: PublicationPostConnectionFilter) {
  publication(host: $host) {
    id
    posts(after: $after, first: $first, filter: $filter) {
      edges {
        node {
          __typename id title subtitle slug publishedAt  url brief
        }
        __typename
      }
      pageInfo { hasNextPage endCursor __typename }
      totalDocuments
      __typename
    }
    __typename
  }
}
```

#### Variables :

```
{
    "host": "apify.hashnode.dev"
}
```

#### ACTOR INPUT :

```
{
    "limit": 200,

    "url": "https://apify.hashnode.dev/api/graphql",
    "variables": "{ \"host\": \"apify.hashnode.dev\", \"first\": 10 }",
    
    "query": "query ($host: String!, $after: String, $first: Int!, $filter: PublicationPostConnectionFilter) {\r\n publication(host: $host) {\r\n id\r\n posts(after: $after, first: $first, filter: $filter) {\r\n edges {\r\n node {\r\n __typename id title subtitle slug publishedAt url brief\r\n }\r\n __typename\r\n }\r\n pageInfo { hasNextPage endCursor __typename }\r\n totalDocuments\r\n __typename\r\n }\r\n __typename\r\n }\r\n}",

    "cursor.step"	: 25,
    "cursor.next"	: "after",
    "cursor.limit"	: "first",

    "parse.root"	: "publication.posts",
    "parse.list"	: "edges",
    "parse.item"	: "node",
    "parse.total"	: "totalDocuments",
    "parse.next"	: "pageInfo.endCursor"

}
```

## 🕸️ GraphQL Quick Guide

### Lesson #1: BASIC

```
SYNTAX: 
	{ commandName(parameter: ARGUMENT) { FIELD_LIST } }
```

***Example :***

```
{ 
	search(name:"pants" count:10) { id name __typename } 
}
```

***JSON Input :***

```
{
	"query": "{ search(name:\"pants\" count:10) { id name __typename } }"
}
```

### Lesson #2: VARIABLES

```
SYNTAX: 
	query ($VARIABLE: TYPE) { commandName(parameter: $VARIABLE) { FIELD_LIST } }
```

***Example :***

```
query ($text:String $limit:Int) { 
	search(name:$text count:$limit) { id name __typename } 
}
```

***JSON Input :***

```
{
	"query": "query ($text:String $limit:Int){ search(name:$text count:$limit){id name __typename} }",
	"variables": { "text": "pants", "limit": 10 }
}
```

### Lesson  #3: FRAGMENT

```
SYNTAX:
	query ($VARIABLE: TYPE) { commandName(parameter: $VARIABLE) { ... FRAGMENT_NAME } }
	fragment FRAGMENT_NAME on TYPE { FIELD_LIST }
```

***Example: Without Fragment***

```
query ($text:String $limit:Int) {
	search(name:$text count:$limit) { 
		id name sku description url specifications __typename 
		variations { id name sku description url __typename  }
		similarProducts { id name sku description url __typename }
	} 
}
```

***Example: With Fragment***

```
query ($text:String $limit:Int) { 
	search(name:$text count:$limit) { 
		... ProductInfo 
		specifications 
		variations { ... ProductInfo  }
		similarProducts { ... ProductInfo }
	} 
}

fragment ProductInfo on Product { id name sku description url __typename }
```